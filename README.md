# 区块链与数字货币图数据库实验：基于 TuGraph 的比特币交易网络分析

## 实验目的
1. 掌握 TuGraph 图数据库的部署与基本使用流程。
2. 将 Elliptic++ 比特币交易数据导入并建模为图结构，完成节点与边的导入。
3. 使用 Cypher 语句查询多跳资金流向分析，理解图数据库在反洗钱场景中的应用。

## 1. 实验基础知识

### 1.1 图数据库 TuGraph 
图数据库以属性图为模型，擅长表示实体与复杂关系，由节点（Vertex）、边（Edge）和属性组成。相比关系型数据库，图数据库在多跳关系查询与路径分析上更直观、高效。

**TuGraph** 是一款高性能图数据库，支持可视化管理、Cypher 查询与大规模图数据处理，适合用于区块链交易网络的资金流向分析与可视化研究。

### 1.2 实验数据集
本次实验使用 **Elliptic++ 比特币交易数据集**，包含两个 CSV 文件：
- `elliptic_txs_classes.csv`：交易节点数据，字段包括 `txId`（交易编号）、`class`（交易类别，1=合法，2=非法，其他=未知）。
- `elliptic_txs_edgelist.csv`：交易边数据，字段包括 `txId1`（源交易）、`txId2`（目标交易），表示资金从 `txId1` 流向 `txId2`。

## 2. 实验环境与系统部署

本实验采用 Docker 部署 TuGraph 本地环境，操作系统为 Windows11 ：
1. 安装 Docker Desktop，启动 Docker，确保 Docker Engine 正常运行。

2. 在终端执行以下命令，拉取镜像：
```bash
docker pull tugraph/tugraph-runtime-ubuntu18.04
```
![alt text](<figures/屏幕截图 2026-05-27 190110.png>)

3. 启动 TuGraph 容器，示例将本地 `D:\tugraph` 挂载到容器 `/mnt`:
```bash
docker run -d -v D:\tugraph:/mnt -p 7070:7070 -p 17687:7687 tugraph/tugraph-runtime-ubuntu18.04 lgraph_server -d run --enable_plugin true
```
![alt text](<figures/屏幕截图 2026-05-27 192941.png>)

这里使用17687端口是由于7687在本机的排除名单上
![alt text](<figures/屏幕截图 2026-05-27 191412.png>)

4. 浏览器访问 `http://localhost:7070`，使用管理员账号 admin 登录 TuGraph Web 管理界面。默认账户：admin / 默认密码：73@TuGraph
![alt text](<figures/屏幕截图 2026-05-27 193033.png>)

第一次登录会提示需要修改密码。可修改密码为 173@TuGraph

改密码后重新登录，可看到控制台。
![alt text](<figures/屏幕截图 2026-05-27 194107.png>)

## 3. 图建模与数据导入

### 3.1 Schema
根据数据集建立如下图模式：
- 顶点标签：`Transaction`，属性：`txId`（INT64，主键）、`tx_class`（INT64）。
- 边标签：`Edge`，起点和终点均为 `Transaction`，表示资金流向。
![alt text](<figures/屏幕截图 2026-05-27 210721.png>)
![alt text](<figures/屏幕截图 2026-05-27 211429.png>)

### 3.2 数据映射与导入
1. 在 TuGraph 的 导入-数据导入 模块，点击选择文件按钮上传 `elliptic_txs_classes.csv`，选择目标为点 `Transaction`，映射 `txId -> txId`，`class -> tx_class`，执行导入。
2. 上传 `elliptic_txs_edgelist.csv`，选择目标为边 `Edge`，映射起点 `txId1`、终点 `txId2`，执行导入以构建交易网络。
![alt text](<figures/屏幕截图 2026-05-27 211740.png>)
![alt text](<figures/屏幕截图 2026-05-27 211838.png>)
![alt text](<figures/屏幕截图 2026-05-27 211847.png>)
## 4. Cypher 图查询实验操作

数据导入完成后，可在 TuGraph Web 控制台使用 Cypher 执行下列操作以验证与分析数据：

### 4.1 节点新增与修改测试
新增一条测试节点（非法交易）：
```cypher
CREATE (n:Transaction {txId: 7890, tx_class: 2})
```
![alt text](<figures/屏幕截图 2026-05-27 212302.png>)
将该测试节点改为合法交易：
```cypher
MATCH (n:Transaction {txId: 7890}) SET n.tx_class = 1
```
![alt text](<figures/屏幕截图 2026-05-27 212422.png>)

### 4.2 基础查询
随机查看前 10 条资金流向路径：
```cypher
MATCH p = (a:Transaction)-[:Edge]->(b:Transaction)
RETURN p
LIMIT 10;
```
![alt text](<figures/屏幕截图 2026-05-27 212627.png>)


### 4.3 复杂查询：两跳资金追踪（反洗钱场景）
查询起点为非法交易（`tx_class = 2`）的两跳资金传递路径：
```cypher
MATCH p = (a:Transaction)-[:Edge]->(b:Transaction)-[:Edge]->(c:Transaction)
WHERE a.tx_class = 2
RETURN p
LIMIT 10;
```
![alt text](<figures/屏幕截图 2026-05-27 212819.png>)
该查询可以帮助分析被标记为非法的交易资金经过哪些中间交易后进一步流向何处。

### 4.4 数据清理（删除测试数据）
删除先前新增的测试节点以恢复原始数据集状态：
```cypher
MATCH (n:Transaction {txId: 7890}) DELETE n
```
![alt text](<figures/屏幕截图 2026-05-27 212924.png>)

## 5. 实验总结与建议

本次实验完成了基于 Docker 的 TuGraph 环境部署、图模型设计建模、数据映射与导入，以及使用 Cypher 进行单跳与多跳资金流追踪分析。

通过本次实验，熟悉了 TuGraph 的基本操作流程与数据导入机制，理解如何将链上交易转换为图结构，以便高效进行路径查询与关系分析。掌握了基于图的多跳追踪方法，可用于简单的反洗钱分析场景。
