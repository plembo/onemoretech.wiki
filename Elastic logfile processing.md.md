#Elastic logfile processing

[Elastic](https://www.elastic.co) has three products that in combination can capture ([Logstash](https://www.elastic.co/products/logstash)), store ([Elasticsearch](https://www.elastic.co/products/elasticsearch)) and graphically analyze ([Kibana](https://www.elastic.co/products/kibana)) log data.

In addition to source and binary packages, Elastic maintains both apt and yum package repositories to aid in installation of each of these products.

####Elasticsearch

Install the yum repository key:

```bash
rpm --import https://packages.elastic.co/GPG-KEY-elasticsearch
```

/etc/yum.repos.d/elasticsearch.repo:

```bash
[elasticsearch-2.x]
name=Elasticsearch repository for 2.x packages
baseurl=https://packages.elastic.co/elasticsearch/2.x/centos
gpgcheck=1
gpgkey=https://packages.elastic.co/GPG-KEY-elasticsearch
enabled=1
```
####Kibana

/etc/yum.repos.d/kibana.repo:

```bash
[kibana-4.5]
name=Kibana repository for 4.5.x packages
baseurl=http://packages.elastic.co/kibana/4.5/centos
gpgcheck=1
gpgkey=http://packages.elastic.co/GPG-KEY-elasticsearch
enabled=1
```
####Logstash

/etc/yum.repos.d/logstash.repo:

```bash
[logstash-2.3]
name=Logstash repository for 2.3.x packages
baseurl=https://packages.elastic.co/logstash/2.3/centos
gpgcheck=1
gpgkey=https://packages.elastic.co/GPG-KEY-elasticsearch
enabled=1
```


Copyright 2004-2016 Philip Lembo
