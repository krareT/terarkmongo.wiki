[[中文|常见问题]]

## How can I run Mongo on TerarkDB ?
You should compile MongoRocks with dynamic link to librocksdb.so, and load `terark`'s commercial dynamic library for rocksdb by `LD_PRELOAD`. 

See [Try-TerarkDB-With-Minimal-Effort](https://github.com/Terark/terarkdb/wiki/Try-TerarkDB-With-Minimal-Effort) for more details.

## Does Mongo on TerarkDB supports all features of the official MongoDB ?
Yes, it supports all the features.

Mongo on TerarkDB uses [MongoRocks](https://github.com/mongodb-partners/mongo-rocks/wiki) as the adapter layer.

You don't need to change any code of your application, Mongo on TerarkDB only replaces the storage engine layer of official MongoDB.