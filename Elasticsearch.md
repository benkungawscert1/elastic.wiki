Elasticsearch
* [https://www.elastic.co/guide/en/elasticsearch/reference/current/_installation.html](https://www.elastic.co/guide/en/elasticsearch/reference/current/_installation.html)

* [Elasticsearch 啟動錯誤max virtual memory areas vm.max_map_count [65530] is too low, increase to at least [262144]](https://www.cqmaple.com/201712/max-virtual-memory-areas-vm-max_map_count-65530-is-too-low-increase-to-at-least.html)
https://www.cqmaple.com/201712/max-virtual-memory-areas-vm-max_map_count-65530-is-too-low-increase-to-at-least.html


``` shell
[2]: max virtual memory areas vm.max_map_count [65536] is too low, increase to at least [262144]
 sysctl -w vm.max_map_count=262144
```

https://www.jianshu.com/p/4c6f9361565b

[ES安裝問題](https://www.jianshu.com/p/4c6f9361565b)
``` shell
[1]: max file descriptors [4096] for elasticsearch process is too low, increase to at least [65536]
``` shell