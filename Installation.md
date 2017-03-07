## Downloads test version
- [mongod.bz2](http://nark.cc/download/mongod.bz2)

## Command line options

| command | common |
| ------- | ------ |
| terarkEnable | Enable terarkdb otherwise use RocksDB official version. default=true |
| rocksdbCacheSizeGB | maximum amount of memory to allocate for cache; defaults to 30%% of physical RAM |
| rocksdbCompression | block compression algorithm for collection data \[none\|snappy\|zlib\|lz4\|lz4hc\]. default=snappy |
| rocksdbMaxWriteMBPerSec | Maximum speed that RocksDB will write to storage. Reducing this can help reduce read latency spikes during compactions. However, reducing this below a certain point might slow down writes. Defaults to 1GB/sec. default=1024 |
| rocksdbCounters | If true, we will turn on RocksDB's advanced counters. default=1 |
| rocksdbSingleDeleteIndex | This is still experimental. Use this only if you know what you're doing. default=0 |
| rocksdbTargetFileSizeMultiplier | Rocksdb target file size multiplier. default=5 |
| rocksdbNumLevels | Rocksdb max level number. default=7 |
| rocksdbTargetFileSizeBase | Rocksdb target file size base. default=536870912 (512M) |
| terarkChecksumLevel | Case 0, check sum nothing. case 1, check sum meta data and index, check on file load. case 2, check sum all data, not check on file load, check on record read. case 3, check sum all data with one checksum value, not checksum each record, if checksum doesn't match, load will fail. default=1 |
| terarkZipMinLevel | When value < 0, only last level uses terarkZip. This is equivalent to when terarkZipMinLevel == num_levels-1. In other scenarios , use terarkZip when curlevel >= terarkZipMinLevel. This includes two special cases: (1) when value == 0, all levels use terarkZip; (2) when value >= num levels, all levels use fallback TableFactory. It shown that terarkZipMinLevel = 0 is the best choice. If mixed with rocksdb's native SST, those SSTs may use too much memory & SSD, which degrades the performance. default=0 |
| terarkLocalTempDir | TerarkZipTable needs to create temp files during compression. default=/tmp |
| terarkSoftMemLimit | Zip working memory soft limit. default=17179869184(16G) |
| terarkHardMemLimit | Zip working memory hard limit. default=34359738368(32G) |

===

## Clone dependent repositories
- Must use our fork of RocksDB
```
# install compression libraries (zlib, bzip2, snappy):
sudo apt-get install zlib1g-dev libbz2-dev libsnappy-dev

git clone https://github.com/mongodb/mongo.git
git clone https://github.com/Terark/rocksdb.git
git clone https://github.com/Terark/mongo-rocks.git
```

## Compile RocksDB
- Better shared_lib, if static_lib, need -fPIC
```
cd rocksdb
make shared_lib
cd ..
```

## Compile MongoDB with mongo-rocks
```
mkdir -p mongo/src/mongo/db/modules/
ln -sf $PWD/mongo-rocks mongo/src/mongo/db/modules/rocks


export ROCKSDB_INC=$PWD/rocksdb/include
export ROCKSDB_LIB=$PWD/rocksdb
export TERARK_HOME=$PWD/terark-zip-rocksdb

cd mongo

scons \
"LINKFLAGS=-Wl,-rpath-link=$TERARK_HOME/lib" \
"CPPPATH=$ROCKSDB_INC $TERARK_HOME/include" \
"LIBPATH=$ROCKSDB_LIB $TERARK_HOME/lib" \
--disable-warnings-as-errors mongod -j8 -Q VERBOSE=1
```

## Prams
```
./mongod --help
```