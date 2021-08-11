# Kibana
## Çevrimdışı Kurulum
>  `sudo rpm --import https://artifacts.elastic.co/GPG-KEY-elasticsearch` <br>

Aşağıdaki kodlarla sırasıyla Kibana dosyası indirilir, bütünlük kontrolü yapılır ve kurulum sağlanır:
>  `wget https://artifacts.elastic.co/downloads/kibana/kibana-7.10.2-x86_64.rpm` <br>
>  `shasum -a 512 kibana-7.10.2-x86_64.rpm` <br>
>  `sudo rpm --install kibana-7.10.2-x86_64.rpm`
<br>
<br>

## Dışarıdan Erişim Ayarları
### Tüm ip'lerden erişim için:
<ins>/etc/kibana/kibana.yml</ins> dosyası içinde ki **#server.host** önündeki **#** işareti kaldırılır ve değeri **0.0.0.0** olarak ayarlanır.
Bunun için aşağıdaki kod çalıştırılabilir:
>  `sudo sed -i 's/#server.host: "localhost"/server.host: "0.0.0.0"/g' /etc/kibana/kibana.yml`

Son olarak dışardan erişim için sunucuya Kibana'nın **5601** tcp portu eklenmelidir.
<br>
<br>
<br>
<br>


## Servisi Başlatma
Kibana'yı sistem başlatıldığında otomatik olarak başlayacak şekilde yapılandırmak için aşağıdaki komutlar çalıştırılır:
>  `sudo /bin/systemctl daemon-reload` <br>
>  `sudo /bin/systemctl enable kibana.service`

Kibana aşağıdaki şekilde başlatılabilir ve durdurulabilir:
>  `sudo systemctl start kibana.service` <br>
>  `sudo systemctl stop kibana.service`
<br>
<br>

## Çalışma Durumu Ve Problem Tespiti
Aşağıdaki kodlarla çalışma durumu ve problemler tespit edilebilir:
>  `systemctl status kibana.service` <br>
>  `curl localhost:5601` <br>
>  `journalctl -xe`
<br>
<br>






