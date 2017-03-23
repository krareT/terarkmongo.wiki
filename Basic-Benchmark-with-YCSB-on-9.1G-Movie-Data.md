- [中文](#Chinese)
- [English](#English)

### [Table of Contents](id:English)


### [目录](id:Chinese)
- 1.前言
- 2.测试方式
  - 2.1.硬件配置
- 3.写性能
- 4.读性能
  - 4.1.数据远小于内存（内存64GB）
  - 4.2.数据略小于内存（内存8GB）
  - 4.3.数据略大于内存（内存4GB）
  - 4.4.数据远大于内存（内存2GB）

### 1.前言
我们将 TerarkDB 集成到了 MongoDB 社区版中，后续我们会逐步发布性能测试报告。
- [TerarkDB](https://github.com/Terark/terark-zip-table) 是我们替换了 RocksDB 的 SST (Static Sorted Table) 后的产品
- [Mongo-Rocks](https://github.com/mongodb-partners/mongo-rocks) 是 Facebook 官方适配 RocksDB 作为 MongoDB 存储引擎的产品
- [Mongo-Terocks](https://github.com/Terark/mongo-rocks) 指使用 TerarkDB 的 Mongo-Rocks
- [MongoDB](https://github.com/mongodb/mongo) 版本为[该时间master最新版](https://github.com/mongodb/mongo/tree/df3ca24457ea3842ec8524d6b196027dbdbc52f5)

### 2.测试方式
- 测试工具
  - YCSB([https://github.com/Terark/YCSB-mongo](https://github.com/Terark/YCSB-mongo))
- 测试数据
  - 由于YCSB的数据都是纯随机字符串生成的，离用户的真实场景相差较大，我们采用了[Amazon movie data (~8 million reviews)](https://snap.stanford.edu/data/web-Movies.html)数据进行测试
- 测试数据集尺寸
  - 约为9.1GB
  - 约800万条数据
  - 平均每条数据大约1KB
- 测试使用的引擎
  - MongoDB 默认存储引擎 WiredTiger
  - Facebook 的 [Mongo-Rocks](https://github.com/mongodb-partners/mongo-rocks)
  - Terark 的 [Mongo-Terocks](https://github.com/Terark/mongo-rocks)
- 读性能测试均是**均匀分布**与**齐普夫(Zipf)分布**测试
- 这里测量了读95/99分位延迟数据

#### 2.1.硬件配置
- Intel(R) Core(TM) i7-6700K CPU @ 4.00GHz
- Kingston 16G @ 2133 MHz x4 (64G Total)
- SanDisk SD8SBAT256G1122 (256G SSD)
- Ubuntu 16.04.2 LTS

### 3.写性能
- 以下为**写入速度**与**95/99分位延迟数据**：
![insert_ops.png](images/ycsb-on-mongo/insert_ops.png)
![insert_latency.png](images/ycsb-on-mongo/insert_latency.png)


### 4.读性能
我们在开始读性能测试之前，首先批量的将所有数据写入数据库，然后重启服务器后开始测试。需要注意的是，除了数据远小于内存，其它的的读测试均是**均匀分布**与**齐普夫分布**测试。

- 内存受限情况，我们使用 cgroups 达成
- 其中 RocksDB 开启 allow_mmap_reads 选项，BlockSize 为 4k
- WiredTiger 使用默认配置选项
- TerarkDB 使用默认配置选项
- RocksDB 与 TerarkDB 测试客户端均在本机启动
- WiredTiger 使用文件IO接口读取文件，cgroups 无法限制系统缓存，所以使用内核参数限制内存，此时测试客户端运行在内网其它服务器

#### 4.1.数据远小于内存（内存64GB）
- 以下为**数据压缩后大小**与**内存占用**：
- 由于压缩后数据库的尺寸(Storage Size)与读测试的内存限制无关，后面不再重复 Storage Size 图表
![storage_size.png](images/ycsb-on-mongo/storage_size.png)
![memory_usage.png](images/ycsb-on-mongo/memory_usage.png)
- 后续所有测试都使用同一份数据
- YCSB客户端全程占用 240% 以上CPU
![read_qps_unlimied.png](images/ycsb-on-mongo/read_qps_unlimied.png)
![read_latency_unlimied.png](images/ycsb-on-mongo/read_latency_unlimied.png)

#### 4.2.数据略小于内存（内存8GB）
- 此种情况下内存比数据略大，设置数据库专用缓存(缓存解压后的数据) 4G 
   - （Wiredtiger 和 RocksDB 官方均推荐配置该缓存占物理内存一半）
- TerarkDB 需要的内存只有 2.84G，远小于8G，不影响性能
- 读95/99分位延迟数据为均匀分布测试结果
![read_qps_8g.png](images/ycsb-on-mongo/read_qps_8g.png)
![read_latency_8g.png](images/ycsb-on-mongo/read_latency_8g.png)

#### 4.3.数据略大于内存（内存4GB）
- 此种情况下内存比数据略大，设置缓存2G
- TerarkDB 需要的内存只有 2.84G，远小于4G，不影响性能
- 读95/99分位延迟数据为均匀分布测试结果
![read_qps_4g.png](images/ycsb-on-mongo/read_qps_4g.png)
![read_latency_4g.png](images/ycsb-on-mongo/read_latency_4g.png)

#### 4.4.数据大于内存（内存2GB）
- 此种情况下所有存储引擎都达不到需要的内存
- 瓶颈在于文件IO，所有引擎的速度严重下降
- 读95/99分位延迟数据为均匀分布测试结果
![read_qps_2g.png](images/ycsb-on-mongo/read_qps_2g.png)
![read_latency_2g.png](images/ycsb-on-mongo/read_latency_2g.png)
