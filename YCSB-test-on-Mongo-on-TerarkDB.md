[[中文 |使用 YCSB 测试 Mongo on TerarkDB ]]

### 1. Download Mongo on TerarkDB
Now we provide a static compiled MongoDB, named Mongo on TerarkDB, please download it first:

[mongod-Linux-x86_64-g++-4.8.tar.bz2](http://terark-downloads.oss-cn-qingdao.aliyuncs.com/mongo_rocksdb/r3.2.13/mongod-Linux-x86_64-g%2B%2B-4.8.tar.bz2)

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
delimiter：Fields seperator in each line of the dataset file, e.g. `\t`, `,`

```

mongodb.url: [YCSB/MongoDB Configuration Parameters](https://github.com/Terark/YCSB/tree/master/mongodb#mongodb-configuration-parameters)


#### 5.2. Data Loading Test

Config file(`wikipedia_load.conf `)：

```
# wikipedia_load.conf
# How many records/lines in the dataset file
recordcount=38508222

workload=com.yahoo.ycsb.workloads.FileWorkload


# MongoDB Server address
mongodb.url=mongodb://root:root@127.0.0.1:27017/database
mongodb.upsert=true

# Dataset file path
datafile=/path/to/wikipedia.txt
# Fields in dataset file
fieldnames=fieldname1,fieldname2,fieldname3,fieldname4,fieldname5,fieldname6,...
# Fields seperator in each line
delimiter=\t
```


Start script：

```bash
./bin/ycsb load mongodb \
        -P wikipedia_load.conf \
        -threads 16 \         
    > wikipedia_load_thread_16.txt
```

The output file will generate a basic stats information after test, in the meanwhile you can monitor realtime speed and other info from console.

#### 5.2. Random Read Test

Config file(`wikipedia_read.conf `)：

```
# wikipedia_read.conf
# How many records/lines in the dataset file
recordcount=38508222
# Total operations, as many as you want
operationcount=64000000
workload=com.yahoo.ycsb.workloads.FileWorkload

# Use uniform distribution for key pickup
requestdistribution=uniform

mongodb.url=mongodb://root:root@127.0.0.1:27017/database
mongodb.upsert=true

# Batch read limit
batchread=10
```

Start script

```bash
./bin/ycsb run mongodb \
        -P wikipedia_read.conf \
        -threads 16 \ # 16 read threads
    > wikipedia_read_thread_16.txt
```


#### 5.4. Read-Write Mixed Test

Config file(`wikipedia_readwrite.conf `)：

```
# wikipedia_readwrite.conf
# How many records/lines in the dataset file
recordcount=38508222
# Total opertions
operationcount=64000000
workload=com.yahoo.ycsb.workloads.FileWorkload

requestdistribution=uniform

mongodb.url=mongodb://root:root@127.0.0.1:27017/database
mongodb.upsert=true

# Write rate ratio，0.05 means 5%
writerate=0.05
batchread=10
```

Start Script：

```bash
./bin/ycsb run mongodb \
        -P wikipedia_readwrite.conf \
        -threads 16 \
    > wikipedia_readwrite_thread_16.txt
```

Explain of read-write test：
1. The test program will generate KEYs before each operation
2. After reading, the data will be inserted into another temp table(`usertable_for_write`) for write
3. You should delete the temp table before each read-write mixed test