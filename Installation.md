


## Downloads precompiled trial version
- [terark-zip-rocksdb-trial-Linux-x86\_64-g++-5.4-bmi2-1.tgz](http://nark.cc/download/terark-zip-rocksdb-trial-Linux-x86_64-g++-5.4-bmi2-1.tgz)
  <BR>bmi2-1 means this software can only run on intel-haswell or newer CPU
- [terark-zip-rocksdb-trial-Linux-x86\_64-g++-5.4-bmi2-0.tgz](http://nark.cc/download/terark-zip-rocksdb-trial-Linux-x86_64-g++-5.4-bmi2-0.tgz)
  <BR>bmi2-0 means this software can run on older CPU(but the CPU must support popcnt)
- [more downloads](http://nark.cc/download)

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

## 参数表
- 查看详细配置
```
./mongod --help
```