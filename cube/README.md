# CubeSandbox 中文学习站

以 **CubeSandbox v0.9.0** 为基准，把 [官方中文文档](https://cubesandbox.com/zh/guide/introduction) 从「入门」到「可观测性与性能」的 **约 75 个核心页面**重新组织成 **15 章**，并另配 **5 个版本更新日志页**，用表格与架构图讲清 MicroVM 沙箱、Cubestor 存储、部署、生命周期原语、网络与存储、以及运维观测。

## 打开方式

直接双击 `index.html` 即可（纯静态、零依赖、无需联网）。

如果希望用本地服务器预览：

```bash
cd cube
python3 -m http.server 8000
# 浏览器打开 http://localhost:8000
```

## 页面结构

| 阶段 | 章节 | 页面 | 核心内容 |
|---|---|---|---|
| 入门 | 01 | `intro.html` | 产品定位、MicroVM 架构、Cubestor、E2B 兼容、快速开始 |
| 部署 | 02 | `deploy-basic.html` | PVM、裸金属、源码构建、多机、混合部署（生产推荐） |
| 部署 | 03 | `k8s.html` | per-node StatefulSet、Helm、nodeRollout 灰度升级、FAQ |
| 部署 | 04 | `deploy-cloud.html` | 离线部署、QEMU 开发环境、迁移与下载（Terraform 已废弃） |
| 核心概念 | 05 | `concepts.html` | 生命周期状态机、异步 Webhook、QoS、内存回收、模板概念 |
| 核心概念 | 06 | `snapshots.html` | Snapshot / Clone / Fork / Rollback、TTL、Cubestor 跨机恢复 |
| 核心概念 | 07 | `templates.html` | OCI 模板、BYOI、预热、钩子、动态规格、环境变量、MCP |
| 开发接入 | 08 | `tutorials.html` | 示例项目、Python / Go / Node.js SDK 与 0.9.0 新能力 |
| 开发接入 | 09 | `network.html` | 出网策略、global_deny_out、L7 规则、沙箱互访 |
| 开发接入 | 10 | `security.html` | CubeEgress、API 鉴权、限流、网络加固 |
| 开发接入 | 11 | `storage.html` | 存储版图、Volume 插件、运行中热挂载、S3 预签名直读 |
| 运维观测 | 12 | `operations.html` | WebUI、CLI、机型、故障迁移、控制面 / 数据面 HA |
| 运维观测 | 13 | `observability.html` | OTel 端到端追踪、Collector、Grafana、13 条告警 |
| 运维观测 | 14 | `metrics.html` | 请求 / 资源 / 网络 / 组件 / Webhook 指标与 PromQL |
| 运维观测 | 15 | `troubleshooting.html` | 排障方法论、日志位置、快照/容量/升级故障 |

首页 `index.html` 提供五阶段学习路径、五域知识地图、核心架构总览、概念关系网、术语速查与自测。

### 更新日志（不计入 15 章）

| 页面 | 版本 | 核心内容 |
|---|---|---|
| `changelog-0.9.0.html` | v0.9.0（2026-12-11） | Cubestor、跨节点故障恢复、创建时动态规格、Volume 热挂载 / S3 直读、CLM 移除、K8s 重构、OTel、废弃项 |
| `changelog-0.8.0.html` | v0.8.0（2026-11-12） | JuiceFS COW、调度插件、沙箱指标日志、自动重启、FS-only 快照、端口互访、E2B SDK 2.51.0+ |
| `changelog-0.7.0.html` | v0.7.0（2026-08-28） | S3 跨节点暂停恢复、组件多版本、网络重构、CubeOps 独立 |
| `changelog-0.6.0.html` | v0.6.0（2026-07-24） | K8s 预览、Volume 框架、模板别名、节点隔离、CubeOps 独立成服 |
| `changelog-0.5.0.html` | v0.5.0（2026-07-03） | AutoPause / AutoResume、ARM64、腾讯云 Terraform、网络 token 加固 |

版本页通过导航最右侧的「更新日志」分组进入；页内上下页按「较新版本 / 较早版本」串联，不打断 01–15 章的学习顺序。

## 推荐学习路线

- **15 分钟速览**：首页 → 第 01 章 → 每章开头的架构图。
- **半天动手**：01 → 02 → 05 → 06 → 07 → 08，完成「部署 → 建模板 → 建沙箱 → 快照 → SDK 调用」闭环。
- **一周精通**：01 → 15 顺序精读，每章完成记忆卡片与自测。

## 技术说明

- 纯 HTML + CSS + 原生 JS，无构建步骤、无 CDN、无外部字体。
- 共享 `styles.css`（组件与响应式）与 `navigation.js`（分组导航、上下页、阅读进度、更新日志页序）。
- 主导航最右侧新增「更新日志」分组，按版本进入独立页面；每个版本页包含版本定位、核心特性、增强、修复、升级边界与自测，不占用页面顶部空间。
- 已适配 320px / 390px / 768px / 1440px 宽度，无页面级横向滚动；宽表格在 `.table-wrap` 内横向滚动。
- 支持打印样式（自动隐藏导航与页脚）。

## 内容来源与声明

- 内容以 CubeSandbox **v0.9.0**（2026-12-11 发布）及官方中文文档为基准整理；v1.0.0 GA 计划于 2027 年 1 月上旬。
- 已同步的关键变化：Cubestor 存储引擎、跨节点故障恢复、创建时动态规格、Volume 热挂载 / NFS / S3 预签名、CLM 移除与 Cubelet 本地空闲检测、16 类异步 Webhook、模板钩子与构建缓存、K8s per-node StatefulSet / nodeRollout、OTel 端到端追踪、内存回收与快照优化；CubeS3lvol 与 Terraform 部署器标记废弃。
- 性能数字（如 41ms 冷启动、92.4ms / P95 121.9ms、512/s 吞吐）来自 v0.7.x 期官方 CubeBench 裸金属实测，仅用于建立量级直觉；v0.9.0 生产选型请以官方性能基准页和实际环境实测为准。
- E2B 兼容性以官方验证矩阵为准：Python SDK 2.15.0–2.62.0 全部通过，1.0.0–1.5.6 不兼容；MCP 网关、Volume 预签名、rollback 等能力必须使用 `cubesandbox` SDK。
- 部分边界（如 Cubestor 仍为 Preview、第三方实测发现的内存 resize 后 pause/fork 限制）已在对应章节标注；具体以官方文档与发布说明为准。

## 目录结构

```
cube/
├── index.html              # 首页：学习路径 + 知识地图 + 架构总览
├── navigation.js           # 分组导航 / 上下页 / 阅读进度 / 更新日志页序
├── changelog-0.5.0.html ... changelog-0.9.0.html   # 5 个版本更新日志页
├── styles.css              # 全站样式与图表组件
├── DESIGN.md               # 设计与写作规范
├── _template.html         # 页面模板（不参与导航）
├── intro.html ... troubleshooting.html   # 15 个章节页
└── README.md
```

## 维护方式

新增章节时：

1. 复制 `_template.html` 为新页面，保留 header / nav / page-pager / footer 骨架。
2. 在 `navigation.js` 的 `PAGES` 与 `GROUPS` 中登记新页面和分组。
3. 在各页面顶部分组导航中补充对应链接（当前为静态 HTML，需同步修改）。
4. 运行仓库外的链接检查脚本或手动检查页内锚点。

版本更新时：

1. 复制任意 `changelog-*.html` 新建版本页，替换版本号、日期、来源链接与各节内容。
2. 在 `navigation.js` 的 `CHANGELOG_PAGES` 与 `GROUPS`（「更新日志」组）中登记新页面，并同步所有页面导航里的「更新日志」下拉项。
3. 更新 `index.html` 与 `README.md` 的当前版本声明；旧版本页继续保留，作为历史对照。
4. 用无头浏览器检查 320px / 1440px 宽度下导航不溢出、版本页上下页与锚点正常。

## 自测

每章末尾都有「记忆卡片 + 自测题」。建议合上文档先复述，再展开答案；答不出来的回到对应章节的架构图与命令表。
