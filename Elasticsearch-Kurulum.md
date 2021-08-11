>  :warning: Elasticsearch ürünlerinde hata almamak için tüm ürünlerin versionları aynı olmalıdır. Örneğin elasticsearch 7.10.2 ve kibana 7.10.2 :warning: 
# Çevrimdışı Kurulum
Komutlarda hata almamak için öncelikle sudo yetkilendirmesi alınır.
>  `sudo su`

Kurulum dosyalarını indirmek için **Wget** ve dosyalarda okuma yazma için **nano editör** yüklenir:  
>  `sudo yum install wget nano`

Tüm Elasticsearch RPM paketleri Elasticsearch imzalama anahtarı ile imzalanmaktadır. Bu sayede kurulum paketlerinin bütünlüğü kontrol edilebilir. Bu sebeple ilk olarak söz konusu imzalama anahtarı aşağıdaki komutla kurulur:
>  `sudo rpm --import https://artifacts.elastic.co/GPG-KEY-elasticsearch`

Elasticsearch rpm ve checksum dosyaları yerele indirilir:
>  `wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-7.10.2-x86_64.rpm` <br>
>  `wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-7.10.2-x86_64.rpm.sha512`

Dosyalar indirildikten sonra checksum kullanılarak bütünlük kontrolü yapılır: <br>
shasum komutunun çalışması için önce indirilir.
>  `sudo yum install perl-Digest-SHA` <br>
>  `shasum -a 512 -c elasticsearch-7.10.2-x86_64.rpm.sha512`

Kontrolün başarılı olması ardından kurulum yapılır:
>  `sudo rpm --install elasticsearch-7.10.2-x86_64.rpm`
<br>
<br>

# Dışarıdan Erişim Ayarları
## Tüm ip'lerden erişim için:
*/etc/elasticsearch/elasticsearch.yml* dosyası içinde ki **#network.host** önündeki **#** işareti kaldırılır ve değeri **0.0.0.0** olarak ayarlanır.
Bunun için aşağıdaki kod çalıştırılabilir:
>  `sudo sed -i "s/#network.host: 192.168.0.1/network.host: 0.0.0.0/g" /etc/elasticsearch/elasticsearch.yml` 

Elasticsearch **single-node** ile uzak sunucuya bağlanabilir, */etc/elasticsearch/elasticsearch.yml* dosyası içine **discovery.type: single-node** eklenmelidir.
Bunun için aşağıdaki kod çalıştırılabilir:
>  `echo "discovery.type: single-node" >> /etc/elasticsearch/elasticsearch.yml`

Son olarak dışardan erişim için sunucuya Elasticsearch'ün **9200** tcp portu eklenmelidir. 
## Sadece yerelden erişim için:
Sadece yerelden erişim istenirse ip adresi yerine localhost ya da 127.0.0.1 değeri verilir
>  `sudo sed -i "s/#network.host: 192.168.0.1/network.host: localhost/g" /etc/elasticsearch/elasticsearch.yml`
<br>
<br>
<br>
<br>

# Servisi Başlatma
Elasticsearch'ü sistem başlatıldığında otomatik olarak başlayacak şekilde yapılandırmak için aşağıdaki komutlar çalıştılır:
>  `sudo /bin/systemctl daemon-reload` <br>
>  `sudo /bin/systemctl enable elasticsearch.service`

Elasticsearch aşağıdaki şekilde başlatılabilir ve durdurulabilir:
>  `sudo systemctl start elasticsearch.service` <br>
>  `sudo systemctl stop elasticsearch.service`
<br>
<br>

# Çalışma Durumu Ve Problem Tespiti
Aşağıdaki kodlarla çalışma durumu ve problemler tespit edilebilir:
>  `systemctl status elasticsearch.service` <br>
>  `curl -X GET "localhost:9200"` <br>
>  `journalctl -xe`






