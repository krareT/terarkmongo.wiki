# Mongo on TerarkDB FAQ
1. How can I run Mongo on TerarkDB?<br/>
You should compile MongoRocks with dynamic link to librocksdb.so, and load `terark`'s commercial dynamic library for rocksdb by `LD_PRELOAD`. See [Try-TerarkDB-With-Minimal-Effort](https://github.com/Terark/terarkdb/wiki/Try-TerarkDB-With-Minimal-Effort) for more details.