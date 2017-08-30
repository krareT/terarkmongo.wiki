### 1. 下载 Mongo on TerarkDB
目前我们提供了一个静态编译版本的 Mongo on TerarkDB 供用户进行测试，请通过下方的链接进行下载。

[下载 mongod-Linux-x86_64-g++-4.8.tar.bz2](http://terark-downloads.oss-cn-qingdao.aliyuncs.com/mongo_rocksdb/r3.2.13/mongod-Linux-x86_64-g++-4.8.tar.bz2)

完成下载后，您可以直接安装运行即可。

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
测试数据可以选择任何行记录的数据作为数据源，这里我们测试推荐使用 [wikipedia](#) 开源的打包数据

### 4. 获取并编译 Terark 修改版的 YCSB
```bash
git clone git@github.com:Terark/YCSB.git
git checkout dev
cd YCSB
mvn clean package
```

修改版的 YCSB 中我们定制了一个 FileWorkload，从源数据文件按行读取并加载到数据中进行压力测试，以尽可能的模拟实际应用中对于数据库的使用。FileWorkload 中可以设置不同的读写比例（writerate）来实现读写混合测试，因测试中一般会使用较大的数据文件，故为了便于测试，读写混合操作为在随机读操作下按读写比例（writerate）将读出的数据写入到另一个临时表中。因此当读写比例不为零时，所测得的 ops 为纯随机读 ops 加上读写 ops 与读写比例的乘积。随机读测试中为了能尽量测试出引擎层的性能，避免在 mongodb 协议层花费太多资源，添加使用 batchRead 接口，当  batchread 设置为大于 1 的整数时，随机读使用 batchRead，此时测出的 ops 为 batchRead 的 ops。

### 5. 配置测试以及连接信息
测试的配置文件如下:

```
#workloadc

recordcount=38508222

# total operation count
operationcount=64000000
workload=com.yahoo.ycsb.workloads.FileWorkload

# portions of read/update/scan/insert operations
readproportion=1
updateproportion=0
scanproportion=0
insertproportion=0

requestdistribution=uniform

mongodb.url=mongodb://root:root@127.0.0.1:27017/database
mongodb.upsert=true

# add the following lines:
datafile=/path/to/wikipedia.txt
fieldnames=fieldname1,fieldname2,fieldname3,fieldname4,fieldname5,fieldname6,...
writerate=0.3
batchread=10
delimiter=\t
```


参数说明：
```
workload：指定我们定制的 workload：FileWorkload
datafile：源数据的路径
fieldnames：每行数据中使用指定分隔符分割的数据项，每一个使用“,”分割，数量需要和源数据中数据项相同
writerate：读写比例
batchread：当其等于 1 时，使用 read；大于 1 时，使用 batchRead
delimiter：源数据中分割各数据项的分割符，如：“\t”，“\0”
mongodb.upsert=true：在混合测试中会把随机读出的数据插入到一个临时表中，而可能会导致主键冲突，故将 upsert 设为 true
```

其余选项参考[这里](https://github.com/brianfrankcooper/YCSB/wiki/Core-Properties)

### 6. 加载数据
```bash
./bin/ycsb load mongodb \
        -P workloadc \
        -threads 16 \
    > mongo_movies_load_thread_16.txt
```
`-threads 16` 指定线程数为 16

`mongodb.url` 参考 [YCSB/MongoDB Configuration Parameters](https://github.com/Terark/YCSB/tree/master/mongodb#mongodb-configuration-parameters)

### 8. 进行测试
```bash
./bin/ycsb run mongodb \
        -P workloadc \
        -threads 16 \
    > mongo_workloadc_read_thread_16.txt
```