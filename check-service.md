``` shell
[root@promgen14 ~]# curl http://127.0.0.1:9200/?pretty
{
  "name" : "eHPCBLC",
  "cluster_name" : "elasticsearch",
  "cluster_uuid" : "qKqZ8Io-RS-CImDzhBW_rA",
  "version" : {
    "number" : "6.2.3",
    "build_hash" : "c59ff00",
    "build_date" : "2018-03-13T10:06:29.741383Z",
    "build_snapshot" : false,
    "lucene_version" : "7.2.1",
    "minimum_wire_compatibility_version" : "5.6.0",
    "minimum_index_compatibility_version" : "5.0.0"
  },
  "tagline" : "You Know, for Search"
}
[root@promgen14 ~]# curl http://10.16.1.101:9200/?pretty
{
  "name" : "eHPCBLC",
  "cluster_name" : "elasticsearch",
  "cluster_uuid" : "qKqZ8Io-RS-CImDzhBW_rA",
  "version" : {
    "number" : "6.2.3",
    "build_hash" : "c59ff00",
    "build_date" : "2018-03-13T10:06:29.741383Z",
    "build_snapshot" : false,
    "lucene_version" : "7.2.1",
    "minimum_wire_compatibility_version" : "5.6.0",
    "minimum_index_compatibility_version" : "5.0.0"
  },
  "tagline" : "You Know, for Search"
}


[root@promgen14 config]# curl http://10.16.1.101:9200/_cat/indices?v
health status index                       uuid                   pri rep docs.count docs.deleted store.size pri.store.size
yellow open   metricbeat-6.2.3-2018.04.14 -EsVtR2KQEy_Yt2Xz_U5yA   1   1      17309            0     10.5mb         10.5mb


root@localhost:/opt/safe3-elk/kibana# curl -u safe3r2:safe3r2pw  http://192.168.250.10:9200/_cat/indices?v
health status index                 uuid                   pri rep docs.count docs.deleted store.size pri.store.size
yellow open   metricbeat-2018.04.13 aWl-wu-hRPyJ5mfsjIKLng   5   1      43200            0     20.4mb         20.4mb
yellow open   metricbeat-2018.04.12 PdjoZQmLRceFdzvn_i1IKQ   5   1      71604            0     17.5mb         17.5mb
yellow open   safe3r2-2018.04.13    jjqwD-n4TaibWKRqX3I82w   1   1        673            0      135kb          135kb
yellow open   metricbeat-2018.04.11 DU06Gu7vTb2zxhDWRXb51w   5   1      25201            0      6.2mb          6.2mb
yellow open   safe3r2-2018.04.12    SRva2SxeQjWtPqQgScm8CQ   1   1       3541            0    404.2kb        404.2kb
yellow open   .ui                   h7ZGO0W1TIeD0eu8lovbCg   1   1         59           11    245.4kb        245.4kb

```