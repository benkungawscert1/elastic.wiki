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

```