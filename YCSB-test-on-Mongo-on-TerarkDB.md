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
测试数据可以选择任何行记录的数据作为数据源，这里我们测试推荐使用 [wikipedia](#) 开源的打包数据

### 4. 获取并编译 Terark 修改版的 YCSB
```bash
git clone git@github.com:Terark/YCSB.git
git checkout dev
cd YCSB
mvn clean package
```
修改版的 YCSB 中我们定制了一个 FileWorkload 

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
```

其余选项参考[这里](https://github.com/brianfrankcooper/YCSB/wiki/Core-Properties)

### 6. 加载数据
```bash
./bin/ycsb load mongodb \
        -P workloadc \
        -p mongodb.url=mongodb://root:root@127.0.0.1:27017/database \
        -threads 16 \
        -p mongodb.upsert=true
    > mongo_movies_load_thread_16.txt
```
`-threads 16` 指定线程数为 16

`mongodb.url` 参考 [YCSB/MongoDB Configuration Parameters](https://github.com/Terark/YCSB/tree/master/mongodb#mongodb-configuration-parameters)

### 8. 进行测试
```bash
./bin/ycsb run mongodb \
        -P workloadc \
        -p mongodb.url=mongodb://root:root@127.0.0.1:27017/database \
        -threads 16 \
        -p mongodb.upsert=true
    > mongo_workloadc_read_thread_16.txt
```
