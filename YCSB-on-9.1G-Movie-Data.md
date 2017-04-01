<script type="text/javascript">
alert("test")
</script>

<div id="english-label"></div>
<a href="#chinese-label">中文版</a>

## English
### Table of Contents
- 1.Introduction
- 2.Test Method
  - 2.1.Hardware
- 3.Write Performance
- 4.Read Performance
  - 4.1.Data Much Smaller than Memory（Memory 64GB）
  - 4.2.Data Smaller than Memory（Memory 8GB）
  - 4.3.Data Lager than Memory（Memory 4GB）
  - 4.4.Data Much Larger than Memory（Memory 2GB）

### 1.Introduction
We've embedded TerarkDB into MongoDB's community distribution as storage engine，and will keep publishing benchmark reports in the future.
- [TerarkDB](https://github.com/Terark/terark-zip-table) is a storage engine that uses RocksDB with our own `SST (Static Sorted Table)`
- [Mongo-Rocks](https://github.com/mongodb-partners/mongo-rocks) is a MongoDB adapter that can uses RocksDB as a storage engine under MongoDB.
- [Mongo-Terocks](https://github.com/Terark/mongo-rocks) is a modified `Mongo-Rocks` that uses `TerarkDB`.
- [MongoDB](https://github.com/mongodb/mongo)'s version is [r3.5.4](https://github.com/mongodb/mongo/tree/r3.5.4)

### 2.Test Method
- Test Tool
  - YCSB([https://github.com/Terark/YCSB-mongo](https://github.com/Terark/YCSB-mongo))
- Test Dataset
  - Since YCSB's data is generated from random strings, too far away from real world scenarios, so we use [Amazon movie data (~8 million reviews)](https://snap.stanford.edu/data/web-Movies.html) as our test dataset.
- Test Dataset Detail
  - About 9.1GB
  - About 8 millions records
  - About 1KB each record
- Storage Engines
  - MongoDB's default storage engine WiredTiger
  - Facebook's [Mongo-Rocks](https://github.com/mongodb-partners/mongo-rocks)
  - Terark's [Mongo-Terocks](https://github.com/Terark/mongo-rocks)
- Read testing is under `Uniform Distribution` and `Zipf Distribution`
- We've tested 95/99 percentile latency of reading

#### 2.1.Hardware
- Intel(R) Core(TM) i7-6700K CPU @ 4.00GHz
- Kingston 16G @ 2133 MHz x4 (64G Total)
- SanDisk SD8SBAT256G1122 (256G SSD)
- Ubuntu 16.04.2 LTS

### 3.Write Performance
- The graphs below are **Write Speed** and **95/99 Percentile Latency**：
![insert_ops.png](images/ycsb-on-mongo/insert_ops.png)
![insert_latency.png](images/ycsb-on-mongo/insert_latency.png)


### 4.Read Performance
Before we start read performance testing, we write all data into database, then restart test server and begin our test.

Note that, all of the tests are under `Uniform Distribution` and `Zipf Distribution` except the one with `2GB` memory.

- The memory limitation is archived by virtual machine.
- RocksDB enabled `allow_mmap_reads` option，`BlockSize` is 4k.
- WiredTiger and TerarkDB  uses default configurations.

#### 4.1.Data Much Smaller than Memory（Memory 64GB）
- These graphs are **Compressed Data Size** and **Memory Usage**：
- Since the compression ratio is not related to the memory of the reading test, we won't report it in the rest of this article.
![storage_size.png](images/ycsb-on-mongo/storage_size.png)
![memory_usage.png](images/ycsb-on-mongo/memory_usage.png)
- All the tests behind will use the same dataset.
- YCSB client uses 240% CPU in the whole process.
![read_qps_unlimied.png](images/ycsb-on-mongo/read_qps_unlimied.png)
![read_latency_unlimied.png](images/ycsb-on-mongo/read_latency_unlimied.png)

#### 4.2.Data Smaller than Memory（Memory 8GB）
- Under this scenario, data is a little smaller than memory, we set database cache 4G(to cache de-compressed data).
   - （Wiredtiger and RocksDB both recommend use half of the physical memory as cache）.
- TerarkDB only needs 2.84G memory，much smaller than 8G, read performance is not effected.
- 95/99 percentile latency of reading is under `Uniform Distribution`
![read_qps_8g.png](images/ycsb-on-mongo/read_qps_8g.png)
![read_latency_8g.png](images/ycsb-on-mongo/read_latency_8g.png)

#### 4.3.Data Lager than Memory（Memory 4GB）
- Data is a little larger than memory, we set the database cache to 2G
- TerarkDB only needs 2.84G memory，much smaller than 4G, so TerarkDB is not effected.
- 95/99 percentile latency of reading is under `Uniform Distribution`
![read_qps_4g.png](images/ycsb-on-mongo/read_qps_4g.png)
![read_latency_4g.png](images/ycsb-on-mongo/read_latency_4g.png)

#### 4.4.Data Much Lager than Memory（Memory 2GB）
- All engines don't have enough memory and will be effected
- Bottomneck is file system IO, all engines' performance drop down rapidly
- 95/99 percentile latency of reading is under `Uniform Distribution`
![read_qps_2g.png](images/ycsb-on-mongo/read_qps_2g.png)
![read_latency_2g.png](images/ycsb-on-mongo/read_latency_2g.png)

<br/>
<br/>
<br/>

<div id="chinese-label">&nbsp;<div>

<a href="#english-label">English</a>

## 中文版
### 目录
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
- [MongoDB](https://github.com/mongodb/mongo) 版本为 [r3.5.4](https://github.com/mongodb/mongo/tree/r3.5.4)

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

- 内存受限情况，我们使用虚拟机达成
- 其中 RocksDB 开启 allow_mmap_reads 选项，BlockSize 为 4k
- WiredTiger 与 TerarkDB 使用默认配置选项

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