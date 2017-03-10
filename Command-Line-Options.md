## Command line options

| Command                         | Description                                                          |
| -------                         | ------                                                               |
| terarkEnable                    | Enable terarkdb otherwise use RocksDB official version. default=true |
| rocksdbTargetFileSizeMultiplier | Rocksdb target file size multiplier. default=5                       |
| rocksdbNumLevels                | Rocksdb max level number. default=7                                  |
| rocksdbTargetFileSizeBase       | Rocksdb target file size base. default=536870912 (512M)              |
| terarkChecksumLevel             | Case 0, check sum nothing. case 1, check sum meta data and index, check on file load. case 2, check sum all data, not check on file load, check on record read. case 3, check sum all data with one checksum value, not checksum each record, if checksum doesn't match, load will fail. default=1  |
| terarkZipMinLevel               | When value < 0, only last level uses terarkZip. This is equivalent to when terarkZipMinLevel == num_levels-1. In other scenarios , use terarkZip when curlevel >= terarkZipMinLevel. This includes two special cases: (1) when value == 0, all levels use terarkZip; (2) when value >= num levels, all levels use fallback TableFactory. It shown that terarkZipMinLevel = 0 is the best choice. If mixed with rocksdb's native SST, those SSTs may use too much memory & SSD, which degrades the performance. default=0           |
| terarkLocalTempDir              | TerarkZipTable needs to create temp files during compression. default=/tmp |
| terarkSoftMemLimit              | Zip working memory soft limit. default=17179869184(16G)                |
| terarkHardMemLimit              | Zip working memory hard limit. default=34359738368(32G)                |
