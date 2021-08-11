Elasticsearch logları **/var/log/elasticsearch** altına kaydedilir. Bu loglar isteğe göre indexlenip kibanada index olarak veya grafik benzeri şekillerde gösterilebilir. Loglar filebeat içinde tanımlanan dosyalardan okunur ve filebeat tarafından logstash'e gönderilir. Logstash tarafından filtrelenip elasticsearche gönderilir.

Örneğin elastic'te yapılan arama sorgularının loglarını filebeat ve logstash kullanarak elastic'e kaydettiğimizi düşünelim. Bu sorgular **/var/log/elasticsearch/elasticsearch_index_search_slowlog.log** dosyasına kaydedilir(**search sorgularının nasıl kaydedildiğini incelemek için [tıklayınız.](https://stackoverflow.com/a/45726884))**. Öncelikle **filebeat.yml** dosyasında istenen log dosyasının konumu aşağıdaki gibi kaydedilmelidir: 
<br>
![Screenshot_2 (1)](https://user-images.githubusercontent.com/45045243/129000972-cb83ad6c-23b1-4c49-b5ca-d02d65d6f269.png)


Ardından **/etc/logstash/conf.d/** klasörü altında aşağıdaki içerikle **filebeat.conf** isimli config dosyası oluşturulur:

````ruby
input {
  beats {
    port => 5044
  }
}
filter {
}
output {
  elasticsearch {
    hosts => "http://localhost:9200"
    index => "all_log"
    user => elastic
    password => elastic_sifresi
  }
}
````

Input kısmındaki **beats** ile filebeatten gelen veriler alınır. Filter kısmında herhangi bir filtreleme yapılmadığı için log dosyasındaki tüm veriler ve ek olarak server ip vs bilgileri indexlenir. **message** field alanında log dosyasındaki tam metin kaydedilir. Örneğin bu metnin içinden sadece elasticle aranan kelimeyi çekmek istersek **regex** ayrıştırması yapmalıyız. Bu metni **regex** olarak ayrıştırmak için **grok** kullanılır.

# Grok Filtreleme
Log dosyasındaki karmaşık metni ayrıştırıp istenen parçalara ayırma veya belli parçaları çekmek için **grok** vasıtasıyla **regex** filtreleme yapılır. Örneğin aşağıdaki filtreleme ile **message** field alanından query sorgusunu **sorgu** isimlendirmesiyle çekiyoruz ve prune ile sadece **sorgu** ve **timestamp** alanlarının indexlenmesini sağlıyoruz.
````ruby
filter {
  grok {
    match => { "message" => '(?<sorgu>(?<=query":")(.*?)(?=","o))'}
  }
  prune {
    whitelist_names => [ "@timestamp","sorgu" ]
  }
}
````

Oluşturulan regex yapısını test etmek için **grok debugger** kullanılabilir. Örnekli anlatım için [tıklayınız.](https://www.youtube.com/watch?v=YIKm6WUgFTY&ab_channel=JordanSissel)
