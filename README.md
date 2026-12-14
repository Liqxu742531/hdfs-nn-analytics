# HDFS NameNode 元数据分析（NNAnalytics）

基于 NameNode 元数据（fsimage）的 HDFS 集群分析系统，用于回答"集群里到底存了什么、谁在用、
哪些是垃圾数据"这类 fsimage 无法直接回答的问题。代码源自 PayPal 开源的 NNAnalytics 架构，
在其基础上完成了多版本 Hadoop 适配与查询性能优化。

## 功能概览

- **小文件分析**：按目录 / 用户维度统计小文件数量与占比，定位小文件重灾区
- **存储画像**：目录空间占用排行、文件大小分布、副本数分布
- **用户与组维度**：按 owner / group 聚合文件数与空间
- **查询能力**：基于 JSqlParser 的 SQL 式元数据查询，支持自定义过滤条件
- **多版本适配**：同一套代码通过 `src/main/${hadoopVersion}` 源集切换，兼容 Hadoop 2.7 ~ 3.3

## 技术栈

| 类别 | 选型 |
| --- | --- |
| 语言 / 运行时 | Java 8 |
| 构建 | Gradle（含 Wrapper，可直接 `./gradlew`） |
| Hadoop | 2.7.x / 3.x（编译期按 `hadoopVersion` 选择源集） |
| Web | Spark Java（内嵌 Jetty） |
| 认证 | Pac4j（含 Kerberos / LDAP 扩展） |
| 查询解析 | JSqlParser |
| 缓存 | AirConcurrentMap（超大堆外/堆内并发 Map） |

## 目录结构

```
NNAnalytics-master/     # 主开发版本（当前维护分支）
NNAnalytics-1.6.8/      # 1.6.8 基线版本，用于对比与回归验证
```

> 两个版本目录下各有一层同名子目录，为原始压缩包的打包结构，未做改动以保持与本地一致。

## 构建与运行

```bash
# 进入任一版本目录
cd NNAnalytics-master/NNAnalytics-master

# 指定 Hadoop 版本编译（默认 2.7.0）
./gradlew build -PhadoopVersion=3.3.0

# 启动服务（默认读取 config/ 下的配置）
./gradlew run
```

启动后访问 `http://<host>:8080` 进入 Web 控制台，首次使用需在配置中指定 NameNode 地址。

## 性能优化说明

原始实现对 fsimage 的解析为单线程逐条遍历，元数据量大时（亿级 inode）耗时以小时计。
本项目将 fsimage 解析与指标聚合改为多线程分片并发处理，并针对热点路径做了数据结构替换，
整体分析耗时下降约一个数量级（约 10 倍）。

## 说明

- 仓库未包含构建产物与 RPM 分发包（`nn-analytics-*.noarch.rpm`，约 69MB），需要时请自行打包。
- `config/` 中的示例配置仅保留结构，实际部署请填入自己的集群地址。
