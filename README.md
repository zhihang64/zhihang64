# Hi, I'm Zhihang Zhou (周志航) 👋

数据科学与大数据技术大三学生（2028 届）｜主攻 **Java 后端开发** 与 **大数据 / 数据工程**，关注高并发后端架构、AI 工程化基础设施与离线数仓建模。

- 🔧 **当前聚焦**：Java 21 / Spring Boot 生态、高并发限流与熔断治理、DAG 任务编排引擎、Hadoop/Hive/HBase 离线数仓
- 📐 **工程习惯**：偏好清晰的分层架构与可复现的压测数据，重视单元测试、SQL `EXPLAIN` 调优与完整的工程文档
- 📝 **技术博客**：[8.148.12.39](https://8.148.12.39/)
- 📫 **联系邮箱**：[q2748795556@163.com](mailto:q2748795556@163.com)

---

## 🛠️ 技术栈

**后端开发**

![Java](https://img.shields.io/badge/Java-21-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x%20%2F%204.x-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![WebClient](https://img.shields.io/badge/Reactor%20Netty-WebClient%20SSE-6DB33F?style=flat-square)
![MyBatis-Plus](https://img.shields.io/badge/MyBatis--Plus-3.5-E53935?style=flat-square)
![MySQL](https://img.shields.io/badge/MySQL-8.x-4479A1?style=flat-square&logo=mysql&logoColor=white)

**高并发与中间件**

![Redis](https://img.shields.io/badge/Redis-Lua%20%E9%99%90%E6%B5%81%20%2F%20%E7%BC%93%E5%AD%98-DC382D?style=flat-square&logo=redis&logoColor=white)
![Kafka](https://img.shields.io/badge/Apache%20Kafka-%E5%BC%82%E6%AD%A5%E5%89%8A%E5%B3%B0-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?style=flat-square&logo=docker&logoColor=white)
![Prometheus](https://img.shields.io/badge/Micrometer-Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)

**大数据与工程化**

![Hadoop](https://img.shields.io/badge/Hadoop-HDFS%20%2F%20YARN-66CCFF?style=flat-square&logo=apachehadoop&logoColor=black)
![Hive](https://img.shields.io/badge/Apache%20Hive-3.1-FDEE21?style=flat-square&logo=apachehive&logoColor=black)
![HBase](https://img.shields.io/badge/Apache%20HBase-2.5-C62828?style=flat-square)
![Python](https://img.shields.io/badge/Python-3.13-3776AB?style=flat-square&logo=python&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-Anolis%20%2F%20CentOS-FCC624?style=flat-square&logo=linux&logoColor=black)

---

## 🚀 核心项目

### 1. [Mini AI Gateway](https://github.com/zhihang64/mini-ai-gateway) · 轻量级 AI & MCP 统一治理网关
> `Java 21` · `Spring Boot 3` · `WebClient SSE` · `Redis + Lua` · `Kafka` · `MySQL 8` · `Docker`

参考 Higress / LiteLLM / Langfuse 设计的轻量级生产原型，聚焦高并发网关治理与 Agent 工具安全代理：
- **流式代理与高可用**：基于 Reactor Netty `WebClient` 实现 OpenAI 兼容 SSE 零缓冲流式透传，支持多模型分层路由、定长环形滑动窗口熔断器与首包前自动 Fallback 降级。
- **原子限流与防击穿**：Redis + Lua 实现租户级 ZSET 滑动窗口 QPS 限流与日 Token 预算扣减；租户隔离缓存 + 进程内 SingleFlight 合并并发请求。
- **MCP 安全与护栏**：JSON-RPC 2.0 工具代理，内置白名单鉴权、DNS 级 SSRF 防护、单会话防 Agent 死循环熔断，以及 Prompt 注入检测与 PII 跨分片可逆脱敏。
- **异步观测与实测指标**：Kafka 异步批量落盘 Trace/TTFT/Token（67 项自动化测试全绿）；40 并发本地压测 Kafka 异步 `339.97 TPS`（较同步写库 P99 尾延迟下降 14%），缓存命中 `797.58 TPS`，100 万行日志表联合索引优化 `283ms → 0.365ms`（775x）。

### 2. [Workflow Engine](https://github.com/zhihang64/workflow-engine) · 可配置的 DAG 任务编排引擎
> `Java 21` · `Spring Boot 4` · `MyBatis-Plus` · `MySQL` · `Hexagonal Architecture`

基于拓扑排序的通用任务调度内核，将业务流程抽象为可配置 DAG，AI 调用作为可插拔节点接入：
- **六边形架构**：核心域与执行器、持久化适配器严格解耦，支持节点类型插件化扩展而不改动调度内核。
- **可靠执行**：DAG 环检测与拓扑序调度、显式执行状态机校验、完整过程持久化（76 项自动化测试全绿，配套 9 份完整架构与设计文档）。

### 3. Agri-Hive-DW · 农产品离线数仓与自动化运维平台
> `Hadoop` · `Hive 3` · `HBase 2.5` · `XXL-JOB` · `Spring Boot 3` · `Vue 3`

部署于 4 节点完全分布式集群的端到端离线数仓与实时 BI 查询系统：
- **四层建模与 DQC 守恒**：ODS → DWD（ORC 压缩率 ~84%）→ DWS → ADS 全链路建模，分类治理脏数据并实现跨六层 0.00 元零误差对账。
- **毫秒级服务化**：Java `BufferedMutator` 幂等批写 HBase，基于最左前缀 RowKey 设计实现 ~30ms 级维度点查，配套 XXL-JOB 调度与实时监控看板。

### 4. 其他开源与工具
- [**StudyDash**](https://github.com/zhihang64/studydash)：多平台（学习通 / 头歌 / 中国大学 MOOC）课程进度与作业 DDL 聚合看板。

---

## 📫 交流与合作

欢迎就 **Java 后端开发、大数据工程、AI 网关/编排架构** 或 **实习机会** 交流：

- Email：`q2748795556@163.com`
- Blog：[https://8.148.12.39/](https://8.148.12.39/)
