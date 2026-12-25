# TCE / TAD（OAM 应用模型）

> TCE 3.x 的 TAD（极光 Next）用 OAM 模型管理应用。本文沉淀：OAM 对象模型、Component CR、Config 组件与 ConfigMap 挂载，以及单节点应用滚动更新 Pending 的实战排障。

## OAM 对象模型 <2026-12-25>

**场景**：排查 TCE 应用部署时，经常看到 Application、Component、Trait、Deployment、ConfigMap 几层对象，需要先理清谁生成谁。

**OAM（Open Application Model）** 把「应用要什么」和「平台怎么实现」拆开，核心是三层：

| OAM 概念 | 作用 | TCE 里的对象 | 查看命令 |
|---|---|---|---|
| Application | 应用总览，声明有哪些组件、依赖和 Trait | `Application` CR | `kubectl -n <ns> get app <name> -o yaml` |
| Component | 一个可部署工作负载单元 | `Component` CR | `kubectl -n <ns> get component <name> -o yaml` |
| Trait | 附着在组件上的运维能力 | `ServiceTrait` / `IngressTrait` / `SchedulingTrait` | 看 Application 的 `spec.components[].traits` |

**CR / CRD 补充**：CR = Custom Resource，自定义资源实例；CRD = Custom Resource Definition，定义这类资源的 schema。`Component` 就是 TCE 在 K8s 里扩展出来的一类 CR。

### 整体链路

```mermaid
flowchart TD
    A["TAD / 极光应用配置"] --> B["Application CR"]
    B --> C["Component CR: Deployment 型"]
    B --> D["Component CR: Config 型"]
    B --> E["Component CR: MiddlewareWorkload 型"]
    B --> F["Component CR: ServiceInit 型"]
    B --> T["Trait: ServiceTrait / IngressTrait / SchedulingTrait"]
    C --> G["Deployment -> ReplicaSet -> Pod"]
    D --> H["ConfigMap"]
    H -->|"volumeMounts.subPath"| G
    E --> I["MariaDB 绑定 / 连接信息"]
    I --> D
    F --> I
    T --> G
```

### Component CR 是什么

`Component` 的 `spec.workload` 是一份目标工作负载模板。平台控制器按它去创建/同步真正的 Kubernetes 原生对象：

- `workload.kind: Deployment` → 生成 Deployment
- `workload.kind: Config` → 生成 ConfigMap
- `workload.kind: MiddlewareWorkload` → 中间件绑定
- `workload.kind: ServiceInit` → 一次性初始化任务

因此 **Deployment 的 `spec.strategy` 来自 `Component.spec.workload.spec.strategy`**，Pod 模板、副本数、镜像也都在 `Component.spec.workload` 里。直接 `kubectl patch deployment` 只是改运行态，TAD 重新 apply/渲染 Component 时可能被覆盖；长期修复要改生成 Component 的 TAD 配置或平台模板。

### 一个实际应用的四类组件

以 TCS 控制台前端类应用为例，一个 Application 通常包含：

| Component | workload.kind | 作用 |
|---|---|---|
| 主服务（如 `ocloud-frontend-tcs-console-server`） | Deployment | 跑前端/控制台服务，暴露 3888 端口 |
| `tcs-console-server-config` | Config | 渲染 ConfigMap，提供 `config.js`、`sdk.json` |
| `fe-console-server-mariadb` | MiddlewareWorkload | 声明数据库绑定，引用已有 MariaDB 实例 |
| `fe-console-server-mariadb-init` | ServiceInit | 使用初始化镜像对 MariaDB 建库/初始化 |

Application 里的 `dataInputs` 表示数据依赖：

```yaml
- componentName: tcs-console-server-config
  dataInputs:
  - valueFrom:
      outputFrom:
        component: fe-console-server-mariadb
- componentName: ocloud-frontend-tcs-console-server
  dataInputs:
  - valueFrom:
      outputFrom:
        component: tcs-console-server-config
```

即：MariaDB → Config 组件 → 主服务。

### Trait 速查

| Trait | 生成什么 | 关键字段 |
|---|---|---|
| ServiceTrait | Service | `ports[].port`、`targetPort`、`type: ClusterIP` |
| IngressTrait | Ingress | `provides`（对外声明的 host/path）、`rules`（实际转发规则）、Nginx annotations |
| SchedulingTrait | Pod 调度约束 | `nodeAffinity`、`podAntiAffinity`、`tolerations` |

[SchedulingTrait 的实际坑见下方单节点死锁](#实战单节点-required-podantiaffinity--rollingupdate-死锁)。

---

## Config 组件与 ConfigMap 挂载 <2026-12-25>

**场景**：`tcs-console-server-config` 生成配置，主组件怎么拿到这些配置？

### 数据流

```mermaid
flowchart LR
    A["Component tcs-console-server-config<br/>kind: Config"] --> B["ConfigMap<br/>tcs-console-server-config"]
    B --> C["config.js"]
    B --> D["sdk.json"]
    C --> E["容器文件<br/>/data/release/console/config/config.js"]
    D --> F["容器文件<br/>/tce/conf/config/tce.config.center/sdk.json"]
    E --> G["主组件进程启动/运行时读取"]
    F --> G
```

### Config 组件关键字段

```yaml
apiVersion: infra.tce.io/v1
kind: Component
metadata:
  name: tcs-console-server-config
spec:
  workload:
    apiVersion: infra.tce.io/v1
    kind: Config
    metadata:
      annotations:
        infra.tce.io/template-delimiter: '[[,]]'
      name: tcs-console-server-config
    spec:
      dependencies:
      - dependencyName: mariadb
        policy: hard
        serviceID: fe-console-server-mariadb
      template:
        data:
          config.js: |-
            ...
          sdk.json: |-
            ...
```

- `workload.kind: Config`：渲染 ConfigMap，不是直接跑 Pod。
- `metadata.name`：ConfigMap 名称，主组件通过这个名称引用。
- `infra.tce.io/template-delimiter: '[[,]]'`：Config 模板引擎使用 `[[ ... ]]` 作为服务占位符，避免和 Helm 的双大括号占位符、JS 模板字符串冲突。
- `dependencies[].policy: hard`：硬依赖，依赖不满足无法生成配置。
- `[[ .Service.xxx.url ]]`：TAD 解析依赖服务后注入真实地址。
- `[[ .Service.mariadb | toJson ]]`：把服务信息转 JSON 写入 `sdk.json`。
- Helm 的 `.Values...` 全局值占位符：在后续渲染阶段替换。

### 主组件如何挂载

```yaml
volumes:
- name: config
  configMap:
    name: tcs-console-server-config
    items:
    - key: config.js
      path: config.js
      mode: 511
    - key: sdk.json
      path: sdk.json
      mode: 511

containers:
- name: ocloud-frontend-tcs-console-server
  volumeMounts:
  - mountPath: /data/release/console/config/config.js
    name: config
    subPath: config.js
  - mountPath: /tce/conf/config/tce.config.center/sdk.json
    name: config
    subPath: sdk.json
```

**“挂载”怎么理解**：

- ConfigMap 里的 key 被 kubelet 以普通文件形式放进容器文件系统；
- 主组件进程不需要访问 K8s API、也不需要知道 ConfigMap 对象，直接 `require` / `readFile` 对应路径即可；
- `subPath` 表示只挂载 ConfigMap 里的单个 key，不是整个目录；
- 普通目录挂载的 ConfigMap 更新最终会同步到 Pod，但 `subPath` 挂载不会自动更新，通常需要重启 Pod；
- `mode: 511`（十进制）= `0777`（八进制）。

### 容易踩的坑：`singleNode` 只是配置字段

Config 组件的 `config.js` 里常见：

```js
singleNode: '{{ .Values.tad.global.singleNode | default false }}'
```

这只是把单节点标志传给前端配置，**当前模板并没有用它去调整 SchedulingTrait 的反亲和或 Deployment 的更新策略**。所以即使 TAD 配置里写了 `tad.global.singleNode: true`，如果模板仍生成 required `podAntiAffinity` + `RollingUpdate`，单节点依然会卡住。

---

## 实战：单节点 required podAntiAffinity × RollingUpdate 死锁 <2026-12-25>

**场景**：单节点 TCE 环境（master 同时承担业务）中，TAD 应用期望镜像已更新，但极光页面一直“诊断中”，`cruiser-tad status` 为 Pending，主组件显示 `Ready: 1/1` 但 `Health: Pending`，其余组件/Trait/Dependency 正常。

### 现象拆解

- 节点上旧 Pod 还在 Running，所以 UI 显示 Ready 1/1；
- 新版本 Pod 没起来，所以 TAD 判定 Health Pending；
- 最终结果是“以为部署成功，实际新版本没生效”。

### 根因 1：调度死锁

Application 的 `SchedulingTrait` 里有：

```yaml
podAntiAffinity:
  requiredDuringSchedulingIgnoredDuringExecution:
  - labelSelector:
      matchExpressions:
      - key: infra.tce.io/oam-app
        operator: In
        values:
        - ocloud-frontend-tcs-console-server
    topologyKey: kubernetes.io/hostname
```

同时 Deployment 是：

```yaml
replicas: 1
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxSurge: 25%
    maxUnavailable: 25%
```

1 副本时：

- `maxSurge: 25%` 向上取整 = 1
- `maxUnavailable: 25%` 向下取整 = 0

所以滚动更新会**先创建新 Pod，再删旧 Pod**。但：

- 环境只有 1 个节点，且 `nodeAffinity` 要求 master；
- `required` podAntiAffinity 按 `kubernetes.io/hostname` 禁止同节点同时存在两个匹配 Pod；
- 新 Pod 无处可去 → Pending；旧 Pod 不动 → 永远不完成更新。

```mermaid
flowchart TD
    A["镜像更新，Deployment 触发 RollingUpdate"] --> B["先创建新 Pod<br/>maxSurge=1 / maxUnavailable=0"]
    B --> C{"新 Pod 能调度吗？"}
    C -->|"required podAntiAffinity<br/>要求避开同 hostname 的旧 Pod"| D["单节点 master<br/>没有其他节点可去"]
    D --> E["新 Pod Pending"]
    F["旧 Pod 继续 Running"] --> G["Ready: 1/1<br/>但 Health: Pending"]
    E --> G
```

### 根因 2：节点被 nodeops taint 挡住

节点上还有一个 TCE 节点运维污点：

```text
nodeops.infra.tcs.io/operating:NoSchedule
```

来自一个卡死的 NodeOperation（节点修复任务）处于 Running。这个修复 Job 只 tolerate master taint、不 tolerate 自己打上的 `operating` taint，形成自锁，导致新 Pod 即使没有反亲和也无法调度到该节点。删除该 NodeOperation 后 taint 自动消失。

### 排查命令

```bash
# 看应用的 Component 配置（重点看 scheduling / strategy）
kubectl -n tce get component <component> -o yaml | grep -A15 -E 'podAntiAffinity|strategy'

# 看 Deployment 运行态策略
kubectl -n tce get deploy <deploy> -o jsonpath='{.spec.strategy}{"\n"}'

# 看 Pod 状态、所在节点、事件
kubectl -n tce get pod -o wide
kubectl -n tce describe pod <pod> | tail -30

# 看节点 taint
kubectl get nodes -o custom-columns=NAME:.metadata.name,TAINTS:.spec.taints

# 查 TCE NodeOperation 对象状态
kubectl get nodeoperation -A
```

**诊断关键**：不要只看 `Ready: 1/1`，还要看 TAD status/Health、Deployment 的 `Progressing` 条件，以及是否存在 old ReplicaSet 一直持有旧 Pod。

### 现场临时处置

1. 删除卡死的 NodeOperation，清除 `nodeops.infra.tcs.io/operating` taint；
2. 删除旧 Pod，并把旧 ReplicaSet scale 到 0（否则旧 RS 会立刻重建替代 Pod）；
3. 将 Deployment `spec.strategy` patch 成 `Recreate`；
4. 新 Pod 成功 Running，TAD status 变为 Succeeded / Healthy。

> `Recreate` 只是运行态兜底，不是 TAD 配置里的持久修复；下次 TAD 重新 apply 可能覆盖回 `RollingUpdate`。

### 长期修复

**方案 A：改 TAD 应用配置里的调度策略（首选）**

在 `tad.components.<component>.scheduling.affinity` 显式配置 preferred 反亲和，覆盖模板默认的 required：

```yaml
scheduling:
  affinity:
    podAntiAffinity:
      preferredDuringSchedulingIgnoredDuringExecution:
      - weight: 100
        podAffinityTerm:
          labelSelector:
            matchLabels:
              infra.tce.io/oam-app: ocloud-frontend-tcs-console-server
              infra.tce.io/oam-comp: ocloud-frontend-tcs-console-server
          topologyKey: kubernetes.io/hostname
```

**方案 B：平台模板适配单节点**

在 TAD 平台默认组件模板里，当 `singleNode: true` 时：

- 去掉 required `podAntiAffinity`，改成 preferred；或
- 保留反亲和，但把更新策略改成 `Recreate` / `maxUnavailable: 1`。

**方案 C：改组件 strategy（需验证）**

在 `tad.components.<component>` 下加 `strategy` 字段是否被 TAD schema 识别/透传尚未验证；改完必须看渲染后的 Component CR 有没有真的带上：

```bash
kubectl -n tce get component <component> -o yaml | grep -A8 strategy
kubectl -n tce get deploy <deploy> -o jsonpath='{.spec.strategy}{"\n"}'
```

如果 Component 里出现 `type: Recreate` 才说明配置生效；否则仍需方案 A/B。

### 经验教训

- 单节点环境是 required podAntiAffinity + RollingUpdate 的高发雷区；`Ready 1/1` 不等于新版本已滚动成功。
- 先看 Deployment 的 `Progressing` 条件 / ReplicaSet 状态，再判断是不是老 Pod 一直占位。
- 节点运维 taint（`nodeops.infra.tcs.io/operating`）和业务调度问题可能叠加，排障时分别确认。
- 平台层 CR（Component/Application）是持久来源，`kubectl patch` 原生 Deployment 只是临时修复。
- `tad.global.singleNode` 当前只影响 `config.js`，不会自动改变调度策略；需要显式配置模板/反亲和。

---

## 应用清单字段速查 <2026-12-25>

| 层级 | 字段 | 作用 |
|---|---|---|
| Application | `metadata.labels.infra.tce.io/app-version` | 应用版本标签 |
| Application | `spec.components[].componentName` | 引用 Component |
| Application | `spec.components[].dataInputs` | 组件数据依赖/顺序 |
| Application | `spec.components[].traits` | 附加 Service/Ingress/Scheduling 能力 |
| ServiceTrait | `spec.ports[].port/targetPort` | Service 暴露端口与 Pod 端口 |
| IngressTrait | `metadata.annotations` | Nginx 白名单、X-Forwarded-Host 校验、CORS、OPTIONS |
| IngressTrait | `spec.provides` / `spec.rules` | 对外声明 host/path 与实际转发规则 |
| SchedulingTrait | `affinity.nodeAffinity` | 必须调度到 master 节点 |
| SchedulingTrait | `affinity.podAntiAffinity` | 同节点反亲和（本次问题核心） |
| SchedulingTrait | `tolerations` | 容忍 master 污点 |
| Component(Deployment) | `spec.workload.spec.replicas` | 副本数 |
| Component(Deployment) | `spec.workload.spec.selector` | Deployment 匹配 Pod 标签 |
| Component(Deployment) | `spec.workload.spec.strategy` | 滚动更新/重建策略来源 |
| Component(Deployment) | `template.spec.containers[].command` | 启动命令 |
| Component(Deployment) | `livenessProbe.tcpSocket.port` | 存活探针 |
| Component(Deployment) | `resources.requests/limits` | 资源请求与限制 |
| Component(Deployment) | `volumeMounts` / `volumes` | 配置、时区挂载 |
| Component(Config) | `workload.kind: Config` | 渲染 ConfigMap |
| Component(Config) | `spec.dependencies` | 服务依赖声明与地址注入 |
| Component(Config) | `template.data` | `config.js` / `sdk.json` 模板内容 |
| Component(MiddlewareWorkload) | `binding.parameters` / `class` / `instanceRef` | 绑定 MariaDB 实例与数据库 |
| Component(ServiceInit) | `data.remote.ociImage` / `initTarget` | 初始化镜像与目标服务绑定 |

---

## 关联阅读

- [Kubernetes · Deployment](/topics/cloud-native/k8s/deployment/) —— 滚动更新、ReplicaSet、StatefulSet 死锁
- [Kubernetes · Node](/topics/cloud-native/k8s/node/) —— Taint/Toleration、TCE 调度排障
- [Kubernetes · Pod](/topics/cloud-native/k8s/pod/) —— Pod 调度与成组调度

---

*记录时间: 2026-12-25*
