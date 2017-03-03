```
# install compression libraries (zlib, bzip2, snappy):
sudo apt-get install zlib1g-dev libbz2-dev libsnappy-dev

git clone https://github.com/mongodb/mongo.git
git clone https://github.com/Terark/rocksdb.git
git clone https://github.com/Terark/mongo-rocks.git
//TODO get terark-zip-rocksdb

cd rocksdb
make shared_lib
cd ../
mkdir -p mongo/src/mongo/db/modules/
ln -sf $PWD/mongo-rocks mongo/src/mongo/db/modules/rocks


export ROCKSDB_INC=$PWD/rocksdb/include
export ROCKSDB_LIB=$PWD/rocksdb
export TERARK_HOME=$PWD/terark-zip-rocksdb

cd mongo

scons \
"CPPPATH=$ROCKSDB_INC $TERARK_HOME/include" \
"LIBPATH=$ROCKSDB_LIB $TERARK_HOME/lib" \
--disable-warnings-as-errors mongod -j8

```