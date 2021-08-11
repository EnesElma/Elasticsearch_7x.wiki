# Logstash Kurulum
Öncelikle java kurulumu yapılır. <br>
>  `sudo yum install java-1.8.0-openjdk`

Sonra **JAVA_PATH** ayarlamak için javanın kurulu olduğu yer bulunur. **Skip enter**
>  `update-alternatives --config java` <br>

Yukardaki kodun çıktısı aşağıdaki gibidir. **Dosya yolu ve versiyonu farklılık gösterebilir**).
````ruby
Selection Command
-----------------------------------------------
*+ 1           java-1.8.0-openjdk.x86_64 (/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.275.b01-0.el7_9.x86_64/jre/bin/java)
````

Ardından **.bash_profile** dosyası açılır.
>  `nano .bash_profile`

Açılan dosya içine javanın kurulu olduğu dosya yolu aşağıdaki gibi eklenir. :warning:  Sondaki **/bin/java** eklenmez. :warning: 
>  `export JAVA_HOME=/usr/lib/jvm/java-1.8.0-openjdk-1.8.0.275.b01-0.el7_9.x86_64/jre`

Sonra da dosya aşağıdaki kodla yenilenir.
>  `source .bash_profile`

Javanın **JAVA_PATH**'e eklendiğini kontrol etmek için:
>  `echo $JAVA_HOME`

Sonra da Lohstash paketi indirilir ve kurulur.
>  `wget https://artifacts.elastic.co/downloads/logstash/logstash-7.10.2-x86_64.rpm` <br>
>  `sudo rpm --install logstash-7.10.2-x86_64.rpm`
<br>

## Logstash Konfigürasyonu
Filebeat'ten gelen logları toplamak için **/etc/logstash/conf.d/** içerisine **filebeat.conf** adında bir config dosyası oluşturulup içerisine aşağıdaki ayarlar girilir. Filter kısmına, gelen logların log türlerine göre column isimleri, data typleri, timestamp formatları gibi değişiklikler yapmayı sağlayan filterlar yazılabilir. Aşağıdaki konfigürasyonda veri iletimi **filebeat --> logstash --> elasticsearch** şeklinde düşünüldüğü için input kısmında **beats** eklenmiştir. İsteğe göre değiştirilebilir, örneğin **logstash --> elastic** veya **filebeat --> elastic** şeklinde ayarlamalar da yapılabilir.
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
    index => "%{[@metadata][beat]}-%{+YYYY.MM.dd}"
  }
}
````

Konfigürasyon bittikten sonra başlatıyoruz:
>  `sudo systemctl daemon-reload` <br>
>  `sudo systemctl enable logstash.service` <br>
>  `sudo systemctl start logstash.service` <br>

<br>
<br>

# Filebeat Kurulum
Filebeat aşağıdaki gibi indirilir ve kurulur:
> `wget https://artifacts.elastic.co/downloads/beats/filebeat/filebeat-7.10.2-x86_64.rpm` <br>
> `sudo rpm --install filebeat-7.10.2-x86_64.rpm`

<br>

## Filebeat Konfigürasyonu
**Filebeat.yml** dosyası içerisinde göndermek istenilen log dosyalarının konumları verilebilir. **/var/log/elasticsearch/** içindeki istenen log dosyaları gönderilebilir. Örneğin search sorgularını gönderelim **(search sorgularının nasıl kaydedildiğini incelemek için [tıklayınız.](https://stackoverflow.com/a/45726884)):**
>  `nano /etc/filebeat/filebeat.yml` <br>

**Filebeat inputs** başlığı altındaki **enebled: false** değerini **true** yapıyoruz. Sonra da **- /var/log/*.log** olan değeri **- /var/log/elasticsearch/elasticsearch_index_search_slowlog.log** olarak değiştiriyoruz.

Filebeat aynı anda birden fazla output sağlayamadığı için **Elasticsearch output** kısmındaki default olarak açık gelen bölümleri yorum satırı haline getiriyoruz.

Ardından **logstash output** bölümünde **hosts** ve **output.logstash** kısmını yorum satırı olmaktan çıkarıyoruz ve dosyayı kaydediyoruz.

Konfigürasyon tamamladıktan sonra aşağıdaki komut ile test edilir. 
>  `sudo filebeat test config -c /etc/filebeat/filebeat.yml`

**Config OK** mesajı alınırsa servis başlatılabilir.
>  `sudo systemctl daemon-reload` <br>
>  `sudo systemctl enable filebeat.service` <br>
>  `sudo systemctl start filebeat.service` <br>

<br>

## Olası Hata
Logstash başlatılırken sistem dili veya server lokasyonuyla alakalı olası hata gerçekleşebilir. Konfigürasyon dosyası doğruysa ve Logstash çalışmıyorsa **journalctl -xe** komutu ile neden çalışmadığı kontrol edilir.

````ruby
 java.lang.IllegalStateException: Logstash stopped processing because of an error: (NameError) missing class name (`org.apache.http.ımpl.client.StandardHttpRequestRetryHandler')
````
Eğer hata çıktısı yukardaki gibiyse **/etc/logstash/jvm.option** dosyası açılır ve **Locale** yazan kısım  **#** işaretleri kaldırılarak aşağıdaki gibi düzenlenir:
````ruby
## Locale
# Set the locale language
-Duser.language=en

# Set the locale country
-Duser.country=US
````
