# Compile from Source
## Clone dependent repositories
- Must use our fork of RocksDB
```bash
# install compression libraries (zlib, bzip2, snappy):
sudo apt-get install zlib1g-dev libbz2-dev libsnappy-dev
git clone https://github.com/Terark/mongo-on-terarkdb.git
cd mongo-on-terarkdb
git submodule init
git submodule update --recursive
```

## Compile RocksDB
- Better shared_lib, if static_lib, need -fPIC
```bash
cd mongo-on-terarkdb/rocksdb
make shared_lib DEBUG_LEVEL=0
```
## Download Dependencies
Download [dependencies package](https://github.com/Terark/terarkdb/wiki/Try-TerarkDB-With-Minimal-Effort#32-download-dependencies) and unzip it to `/path/to/terark-zip-rocksdb`

## Compile MongoDB with mongo-rocks
```bash
cd mongo-on-terark
mkdir -p /path/to/mongo/src/mongo/db/modules/
ln -sf $PWD/mongo-rocks mongo/src/mongo/db/modules/rocks

ROCKSDB_INC=$PWD/rocksdb/include
ROCKSDB_LIB=$PWD/rocksdb

cd mongo

scons \
  "CPPPATH=$ROCKSDB_INC" \
  "LIBPATH=$ROCKSDB_LIB" \
  --disable-warnings-as-errors mongod -j8 -Q VERBOSE=1

export LD_LIBRARY_PATH=/path/to/rocksdb:$LD_LIBRARY_PATH # for librocksdb.so
export LD_LIBRARY_PATH=/path/to/terark-zip-rocksdb/lib:$LD_LIBRARY_PATH

env LD_PRELOAD=libterark-zip-rocksdb-r.so \
	./mongod --storageEngine rocksdb

```

## Compile MongoDB client
In directory `/path/to/mongo`, run
```bash
scons \
  "CPPPATH=$ROCKSDB_INC" \
  "LIBPATH=$ROCKSDB_LIB" \
  --disable-warnings-as-errors mongo -j8 -Q VERBOSE=1
```
to build MongoDB client

## Check whether TerarkDB works
In another terminal, run
```bash
cd /path/to/mongo
./mongo
```
to execute MongoDB client. Then run
```
db.serverStatus().rocksdb["table-name"]
```
to check out whether TerarkDB works. If returns
```
TerarkZipTable
```
it means TerarkDB works.
In additional, you can run
```
db.serverStatus().rocksdb["table-options"]
```
to check the TerarkZipTable options
