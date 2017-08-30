[[English | YCSB test on Mongo on TerarkDB]]

### 1. Download Mongo on TerarkDB
Now we provide a static compiled MongoDB, named Mongo on TerarkDB, please download it first:

[mongod-Linux-x86_64-g++-4.8.tar.bz2](http://terark-downloads.oss-cn-qingdao.aliyuncs.com/mongo_rocksdb/r3.2.13/mongod-Linux-x86_64-g++-4.8.tar.bz2)

After download, you shall able to start it directly.

### 2. Create test database and tables

- Start Mongod Server:

```bash
cd /path/to/mongod
./mongod -f config # `config` is default configuration, you can change it as you want.
```

`config` file description：

```
net:
  bindIp: "0.0.0.0"
  port: 27017
storage:
  dbPath: "data" # working data dir, should create before start
  engine: "rocksdb"
  rocksdb:
    maxWriteMBPerSec: 200 # File writing speed limit
    terarkdb:
      enabled: true
      localTempDir: "data/terark-tmp" # should create before start
      cleanTempDir: true
      softZipWorkingMemLimit: 17179869184  # 16G，set to 1/8 of physical memory
      hardZipWorkingMemLimit: 34359738368  # 32G，set to 1/4 of physical memory
      smallTaskMemory: 1073741824  # 1G，set to 1/64 of physical memory
```


- Create database user and DB

```bash
cd /path/to/mongo
./mongo
use database
db.createUser({user: "root", pwd: "root", roles: [ ]})
db.auth("root", "root")
db.createCollection("usertable")
```

### 3. Prepare test data
You can use your own dataset, the only requirement is each line of your datafile should be a single record.

We also provide a whole `wikipedia` dataset (about 103GB), we've compressed it to 17GB via `xz`, if you want to it  please contact us for download link.


### 4. Download and compile YCSB

YCSB is a database benchmark tool created by Yahoo, we modified it for our needs:


```bash
git clone git@github.com:Terark/YCSB.git
git checkout dev
cd YCSB
mvn -pl com.yahoo.ycsb:mongodb-binding -am clean package
```

After this, the YCSB will be compiled and ready to use.

### 5. Testing
The whole test progress can be introduced as three different but related steps:

- Data Loading（Write only）
- Random Read（Read only）
- Read and Write mixed

#### 5.1. Prepare testing config file
For each step, we need a different config fie, so we created three config files here:

`wikipedia_load.conf`, `wikipedia_read.conf`,`wikipedia_readwrite.conf`

The complete config options could be found [here](https://github.com/brianfrankcooper/YCSB/wiki/Core-Properties)

Some of them are:

```
datafile：Dataset file
fieldnames：Each line in the dataset file is a record, `fieldnames` indicates each field in a line, seperated by `,`
writerate：Write read ratio
batchread：当其等于 1 时，使用 read；大于 1 时，使用 batchRead
delimiter：Fields seperator in each line of the dataset file, e.g. `\t`, `,`
mongodb.url: [YCSB/MongoDB Configuration Parameters](https://github.com/Terark/YCSB/tree/master/mongodb#mongodb-configuration-parameters)

```


#### 5.2. Data Loading

Config file(`wikipedia_load.conf `)：

```
# wikipedia_load.conf
# 需要插入的数据条数，一般是数据源的行数
recordcount=38508222

workload=com.yahoo.ycsb.workloads.FileWorkload


# 配置 MongoDB 服务器地址，最好和测试程序在同一个机器
mongodb.url=mongodb://root:root@127.0.0.1:27017/database
mongodb.upsert=true

# 准备插入的数据源
datafile=/path/to/wikipedia.txt
# 数据源文件中，单行数据代表的各个字段名称
fieldnames=fieldname1,fieldname2,fieldname3,fieldname4,fieldname5,fieldname6,...
# 单行数据中多个字端的字段分隔符
delimiter=\t
```


启动脚本：

```bash
./bin/ycsb load mongodb \     # load 表示数据加载
        -P wikipedia_load.conf \ # 指定配置文件
        -threads 16 \         # 使用16个线程
    > wikipedia_load_thread_16.txt  # 结果输出文件
```

输出文件在测试完成后会输出统一的统计信息，在测试过程中控制台会显示实时写入速度，和预估的写入剩余时间。

#### 5.2. 随机读测试
配置文件示例(`wikipedia_read.conf `)：

```
# wikipedia_read.conf

# 总操作数，自由定义
operationcount=64000000
workload=com.yahoo.ycsb.workloads.FileWorkload

# 使用 uniform 分布进行读测试
requestdistribution=uniform

mongodb.url=mongodb://root:root@127.0.0.1:27017/database
mongodb.upsert=true

# 批量度设置，一次读取多少数据
batchread=10
```

启动测试脚本：

```bash
./bin/ycsb run mongodb \
        -P wikipedia_read.conf \
        -threads 16 \ # 16 个读线程
    > wikipedia_read_thread_16.txt
```


#### 5.4. 读写混合测试

配置文件示例(`wikipedia_readwrite.conf `)：

```
# wikipedia_readwrite.conf

# 总操作数，自由定义
operationcount=64000000
workload=com.yahoo.ycsb.workloads.FileWorkload

# 使用 uniform 分布进行读测试
requestdistribution=uniform

mongodb.url=mongodb://root:root@127.0.0.1:27017/database
mongodb.upsert=true

# 写占的比例，0.05 表示 5%
writerate=0.05
# 批量度设置，一次读取多少数据
batchread=10
```

启动测试脚本：

```bash
./bin/ycsb run mongodb \
        -P wikipedia_readwrite.conf \
        -threads 16 \ # 16 个读线程
    > wikipedia_readwrite_thread_16.txt
```

读写混合测试说明：
1. 程序会在每次请求前生成 KEY 进行随机读取
2. 读取到的数据，会按照预定的比例写回到另一个临时表中(`usertable_for_write`)
3. 每次开始测试之前，需要先清空临时表 `usertable_for_write `