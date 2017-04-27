### 1. 编译安装并运行 [Mongo on TerarkDB](https://github.com/Terark/mongo-on-terarkdb.git)
由源代码[[编译安装|Compile-From-Source]]，或者使用预先编译好的[[二进制文件安装|Binary-Installation-(Dynamic-Linked)]]并运行。

### 2. 创建测试所需的数据库以及表
- 启动 Mongod:
```bash
cd /path/to/mongod
mkdir -p localTempDir

# for librocksdb.so and libterark-zip-rocksdb-r.so ...
export LD_LIBRARY_PATH=/path/to/rocksdb:/path/to/terark-zip-rocksdb/lib:$LD_LIBRARY_PATH

env LD_PRELOAD=libterark-zip-rocksdb-r.so         \
    TerarkZipTable_localTempDir=$PWD/localTempDir \
    TerarkZipTable_indexNestLevel=2               \
    TerarkZipTable_indexCacheRatio=0.005          \
    TerarkZipTable_smallTaskMemory=1G             \
    TerarkZipTable_softZipWorkingMemLimit=16G     \
    TerarkZipTable_hardZipWorkingMemLimit=32G     \
    ./mongod                                      \
    --storageEngine=rocksdb                       \
    --oplogSize=1                                 \
    --nojournal                                   \
    --rocksdbCacheSizeGB=4                        \
    #end param

```

- 创建测试用户及测试数据库
```javascript
cd /path/to/mongo
./mongo
use database
db.createUser({user: "root", pwd: "root", roles: [ ]})
db.auth("root", "root")
db.createCollection("usertable")
```

### 3. 下载、处理测试所需数据
我们测试使用的是 [Amazon movie data](https://snap.stanford.edu/data/web-Movies.html)，下载存为 movies.txt

使用以下命令处理下载下来的 movies.txt，将列名中的 / 去掉：
```bash
sed 's,^\(\w*\)/,\1,' movies.txt > movies_ycsb.txt
```

### 4. 获取并编译 Terark 修改版的 YCSB
```bash
git clone git@github.com:Terark/YCSB.git
cd YCSB
mvn clean package
```

### 5. 配置测试以及连接信息
编辑 workloads/workloadc 配置测试信息
```
recordcount=7911684
#operationcount=1000

# total operation count
operationcount=64000000
#operationcount=32000000
#operationcount=16000000
#operationcount=8000000
#operationcount=4000000
workload=com.yahoo.ycsb.workloads.CoreWorkload

readallfields=true
sourcefromself=false
#batchreadsize=96

# portions of read/update/scan/insert operations
readproportion=1
updateproportion=0
scanproportion=0
insertproportion=0

# from `uniform` to `zipfian`
requestdistribution=zipfian

# add the following lines:
movie=true
movie_path=/path/to/movies_ycsb.txt
sourcefromself=false
fieldcount=8
```

### 6. 加载数据
```bash
./bin/ycsb load mongodb \
        -P workloads/workloadc \
        -p mongodb.url=mongodb://root:root@127.0.0.1:27017/database \
        -threads 16 \
    > mongo_movies_load_thread_16.txt
```
`-threads 16` 指定线程数为 16

`mongodb.url` 参考 [YCSB/MongoDB Configuration Parameters](https://github.com/Terark/YCSB/tree/master/mongodb#mongodb-configuration-parameters)

### 8. 进行测试
```bash
./bin/ycsb run mongodb \
        -P workloads/workloadc \
        -p mongodb.url=mongodb://root:root@127.0.0.1:27017/database \
        -threads 16 \
    > mongo_workloadc_read_thread_16.txt
```
