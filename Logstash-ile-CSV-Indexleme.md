CSV dosyamız aşağıdaki gibi olsun ve **home** dizinindeki kullanıcı klasörümüzde **data.csv** şeklinde kayıtlı olsun (**/home/elmaenes123/data.csv**):
````ruby
id,timestamp,paymentType,name,gender,ip_address,purpose,country,age
1,2019-08-29T01:53:12Z,Amex,Giovanna Van der Linde,Female,185.216.194.245,Industrial,Philippines,55
2,2019-11-16T14:55:13Z,Mastercard,Rod Edelmann,Male,131.61.251.254,Clothing,China,32
3,2019-10-07T03:52:52Z,Amex,Michaella Gerrietz,Female,208.21.209.84,Computers,Thailand,32
4,2019-07-05T22:58:10Z,Mastercard,Thornie Harbor,Male,196.160.55.198,Toys,Poland,51
5,2019-06-26T08:53:59Z,Visa,Sydney Garlett,Male,64.237.78.240,Computers,South Korea,25
````

CSV dosyasını logstash ile elasticsearch'e uyumlu hale gelecek şekilde filtreleyip output ile indexliyeceğiz. Bunun için **/etc/logstash/conf.d** klasörü altına **csv-indexing.conf** adında kendi konfig dosyamızı aşağıdaki gibi oluşturuyoruz (**/etc/logstash/conf.d/csv-indexing.conf**):


````ruby
input {
  file {
    path => "/home/elmaenes123/data.csv"
    start_position => "beginning"
    sincedb_path => "/dev/null"
  }
}
filter {
  csv {
      separator => ","
      skip_header => "true"
      columns => ["id","timestamp","paymentType","name","gender","ip_address","purpose","country","age"]
  }
}
output {
   elasticsearch {
     hosts => "http://localhost:9200"
     index => "demo-csv"
     user => elastic
     password => elasticsearch_sifresi
   }
   stdout {}
}
````

:warning: Input kısmındaki dosya yolu(**path**) ve output kısmındaki **user ve password** değerlerine dikkat edilmelidir. :warning: 
<br>
<br>


### Input
*  **path**, input dosyasının tam yolunu gösterir.

*  **Start_position**, Logstash'a dosyayı en baştan okuması talimatını verdiğimiz yerdir. Bu ayar yalnızca ilk kez okunan dosyalar için
      geçerlidir. Varsayılan olarak, program, kendisine düzenli aralıklarla veri eklenecek bir dosyayı işlemeyi beklediğinden, en sondan okumayı
      tercih eder.Bu şekilde, CSV dosyasının sonuna her eklendiğinde yalnızca yeni verileri içe aktarabilir. Dosya daha önce görüldüyse, ne
      yapılacağına karar vermek için sonraki parametre kullanılacaktır.

*  **sincedb_path**, bir input dosyasında parse edilen son satırı izleyen bir veritabanı dosyasına işaret eder. Input dosyası bir dahaki sefere
      parse edildiğinde, işlem sincedb dosyasında kaydedilen konumdan devam eder. 
<br>
<br>

### Filter
*  **separator** virgül "," karakterini geçtiğimiz yer. Bu şekilde, Logstash, alanları ayırmak için virgüllerin bir sınırlayıcı olarak kullanıldığını bilecektir.

*  **skip_header** ile sütun adlarını içeren ilk satırın atlanması sağlanır.

*  **columns** içe aktarılacak sütunların adlarını belirttiğimiz yer.
<br>
<br>

### Output
*  **elasticsearch** ayarları içindir, host, index ismi(**herzaman küçük harf**), username ve password ayarlanan yapıldığı kısımdır.

*  **stdout** içe aktarma eyleminin terminaldeki durum çıktısını ve günlük bilgilerinin görüntülemesini sağlayacaktır.
<br>

Yukardaki konfigürasyon dosyası tamamlanınca aşağıdaki kod kullanılarak logstashten index aktarımı yapılabilir.
>  `sudo /usr/share/logstash/bin/logstash -f /etc/logstash/conf.d/csv-indexing.conf`
<br>
<br>

Daha detaylı bilgi için [tıklayınız.](https://coralogix.com/log-analytics-blog/logstash-csv-import-parse-your-data-hands-on-examples/)

<br>
<br>

# Mutate ve Prune
Yukardaki config dosyasıyla elasticsearche veriler kaydedildiğinde **ip, path, version, host vs** şeklinde kaydetmek istemeyeceğiniz field alanlarıda elasticsearche kaydedilebilir. Bunun için filter içinde **Mutate** ve **Prune** gibi yapılar kullanılır. 

*  **Mutate** ile datalar mutasyona uğratılır, yani convert(dönüştürme), remove_field(field silme) gibi işlemler yapılır:
````ruby
filter {
    ...
    mutate {
      convert => {
        age => "intiger"
      }
      remove_field => ["message","path","host"]      
    }
}
````

*  **Prune** ile sadece istenen field alanları seçilebilir. Örneğin sadece **name** ve **age** değerleri alınıp diğer herşey dışarda bırakılırsa aşağıdaki gibi kullanılır:
````ruby
filter {
    ...
      prune {
        whitelist_names => [ "name", "age" ]
      }
}
````
Prune ve mutate'in birçok farklı özelliği vardır.
