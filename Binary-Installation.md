## 1. Introduction
Mongo on TerarkDB is a MongoDB distribution that uses TerarkDB as its storage engine via MongoRocks.

You need to follow the steps below to use Mongo on TerarkDB.

- Download our TerarkDB Dynamic Library
- Setup several environments
- Start MongoDB and have fun

## 2. Download and Install Mongo on RocksDB
We have changed a little of Mongo on RocksDB, you can compile it yourself or you can download our compiled packages: [Mongo on RocksDB](http://terark.com/download/mongo_rocksdb/latest)

After downloading, you can install it exactly same as you install official MongoDB.

## 3. Download TerarkDB
Mongo on RocksDB works as the same as official MongoDB if you don't enable TerarkDB.

But if you want to experience TerarkDB's great improvements, you need to download [TerarkDB's Dynamic Library](http://www.terark.com/download/terarkdb/latest) and put it into your library load path:

    export LD_LIBRARY_PATH={terarkdb_lib_dir}

Before start MongoDB you should enable TerarkDB by this environment variable:

    sudo env TerarkZipTable_localTempDir=$PWD/terark-tempdir


## 4. More Commands
Besides the installation, we provide more [[command line options | Command Line Options]]