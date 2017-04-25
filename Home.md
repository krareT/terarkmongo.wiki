# Mongo on TerarkDB

[中文](#中文)

**Warning: Without a license, `libterark-zip-rocksdb` is running on trial mode, it will expire after one month, DO NOT use it in production. For production use, please contact us to get a commercial license.**

## Introduction
Mongo on TerarkDB uses TerarkDB as its storage engine to empower existing MongoDB applications and take their performance to the next level.

[About TerarkDB](https://github.com/Terark/terarkdb/wiki)


## Try Mongo on TerarkDB
- [[Binary Installation]]
  - You can download our compiled packages, install it on your own machine.
- [[Compile From Source]]

<br/>
<br/>
<br/>

## 中文

**注意: 在未授权的情况下， `libterark-zip-rocksdb` 会在一个月后过期, 请不要在生产环境使用. 如果您期望在生产环境下使用，请联系我们获取商业授权。**


## 产品介绍

- MongoRocks 是 MongoDB 的一个存储引擎适配层，将 RocksDB 对接到 MongoDB，使用该引擎的 MongoDB 占用空间更小、性能更高。——为了不失简洁，我们也简称 MongoRocks 就是搭配了 MongoRocks 的 MongoDB。
- TerarkDB 是基于 Terark 可检索压缩专利技术的 RocksDB 发行版，完全兼容 RocksDB，为 MongoRocks 提供更高效的压缩率和随机读性能。

## 优势

TerarkDB 完全兼容 RocksDB，所以 Mongo on TerarkDB 在功能上完全等同于 MongoRocks 官方版。

作为 MongoDB 存储引擎，RocksDB 对比 WiredTiger，在某些场景下已表现出巨大的优势，TerarkDB 则进一步扩大了这个优势。

- TerarkDB 的存储压缩率 **远高于** 官方 RocksDB
  - 即使单比较磁盘文件，TerarkDB 的压缩率也远高于官方 RocksDB
  - 进一步比较内存占用，TerarkDB 的对比优势更加明显：可检索压缩解决了双缓存问题（传统块压缩无法解决）
  - 相比传统存储引擎，使用相同的内存，TerarkDB 可以装入所有数据，而其它存储引擎只能装入一小部分数据
- TerarkDB 的随机读性能 **远高于** 官方 RocksDB
  - TerarkDB 的可检索压缩专利技术，直接在压缩的数据上执行搜索，无需预先解压（传统块压缩需要先解压数据块）
  - 引擎层面随机读性能相比官方 RocksDB 提升 200 倍以上，MongoDB 层有固定的性能损耗，最终提升一般在 10 倍以上

## 注意事项

### MongoRocks
MongoRocks 基于 MongoDB v3.5.5

### TerarkDB

- TerarkDB 的压缩速度低于官方 RocksDB（因为压缩过程中计算量更大）
- TerarkDB 的顺序读相比略低于官方 RocksDB
  - TerarkDB 的顺序读比 TerarkDB 自身的随机读无明显优势
  - RocksDB/WiredTiger 等传统存储引擎的顺序读比它们自身的随机读要快几百倍，甚至几千倍以上

### 不推荐以下工作负载

- 综合写操作占比过大（例如 30% 以上）
- OLAP（需要大量顺序扫表）
