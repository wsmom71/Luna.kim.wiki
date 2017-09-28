# elasticsearch 
## download 
**`$ wget https://download.elastic.co/elasticsearch/release/org/elasticsearch/distribution/tar/elasticsearch/2.3.2/elasticsearch-2.3.2.tar.gz`**

## tar uncompress
`**$ tar xvf elasticsearch-2.3.2.tar.gz**`

## start
`**./elasticsearch --cluster.name my_cluster_name --node.name my_node_name**`

## config 
`**$vi ~config/elasticsearch.yml**`

# logstash
## download
`**$ wget https://download.elastic.co/logstash/logstash/logstash-2.1.1.tar.gz**`

## tar uncompress
`**$ tar xvf logstash-2.1.1.tar.gz**`

## config 
$ mkdir conf 
$ cd conf
$ vi logstash.conf

/* logstash.conf */
input {            
    stdin {}
}
 
output {            
    elasticsearch {        
        hosts => ["localhost:9200"]        
    }    
    stdout {                        
        codec => rubydebug            
    }
}

## config test
`**$  ./logstash -f ../conf/logstash.conf --configtest**`


# jdbc plugin install 

$ bin/plugin list jdbc$ bin/plugin install logstash-input-jdbc
$ wget http://xbib.org/repository/org/xbib/elasticsearch/importer/elasticsearch-jdbc/2.1.1.2/elasticsearch-jdbc-2.1.1.2-dist.zip 
$ sudo apt-get install unzip
$ cp elasticsearch-jdbc-2.1.1.2/lib/mysql-connector-java-5.1.33.jar lib


