# Compile from Source
## Clone dependent repositories
- Must use our fork of RocksDB
```
# install compression libraries (zlib, bzip2, snappy):
sudo apt-get install zlib1g-dev libbz2-dev libsnappy-dev
git clone https://github.com/Terark/mongo-on-terarkdb.git
cd mongo-on-terarkdb
git submodule init
git submodule update --recursive
```

## Compile RocksDB
- Better shared_lib, if static_lib, need -fPIC
```
cd mongo-on-terarkdb/rocksdb
make shared_lib
```
## Download Dependencies
Download [dependencies package](https://github.com/Terark/terarkdb/wiki/Try-TerarkDB-With-Minimal-Effort#32-download-dependencies) and unzip it, then run 
```
export TERARK_HOME=path/to/terark-package/terark_zip_table
```
to export TERARK_HOME to enviroment variables in order to add terark library when compile. 

## Compile MongoDB with mongo-rocks
```
cd mongo-on-terark
mkdir -p /path/to/mongo/src/mongo/db/modules/
ln -sf $PWD/mongo-rocks mongo/src/mongo/db/modules/rocks

export ROCKSDB_INC=$PWD/rocksdb/include
export ROCKSDB_LIB=$PWD/rocksdb

cd mongo

scons \
"LINKFLAGS=-Wl,-rpath-link=$TERARK_HOME/lib" \
"CPPPATH=$ROCKSDB_INC" \
"LIBPATH=$ROCKSDB_LIB" \
--disable-warnings-as-errors mongod -j8 -Q VERBOSE=1
```

## Params
```
./mongod --help
```
