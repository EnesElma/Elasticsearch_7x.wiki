# Kimlik Doğrulama (Authentication)
### X-Pack Aktifleştirme
Kibana ve Elasticsearch'e şifre koymak için iki serviste durdurulur:
>  `sudo systemctl stop elasticsearch.service` <br>
>  `sudo systemctl stop kibana.service`

Kimlik doğrulama işlemi için Elasticsearch'te X-Pack aktifleştirilmelidir. Aktifleştirmek için <ins>/etc/elasticsearch/elasticsearch.yml</ins> dosyası içine **xpack.security.enabled: true** satırı eklenmelidir. Bunun için aşağıdaki kod çalıştırılabilir: 
>  `sudo echo "xpack.security.enabled: true" >> /etc/elasticsearch/elasticsearch.yml`

Üstteki kod eklendikten sonra Elasticsearch çalıştırılır(Kibana henüz çalıştırılmaz!):
>  `sudo systemctl start elasticsearch.service`

### Şifre Belirleme
Şifreleri belirlemek için <ins>/usr/share/elasticsearch/bin/</ins> içindeki **elasticsearch-setup-passwords** script dosyası bulunup çalıştırılmalıdır:
>  `cd /usr/share/elasticsearch/` 

Aşağıdaki kodda elle şifre girilecekse sondaki **auto** yerine **interactive** yazılır:
>  `./bin/elasticsearch-setup-passwords auto`

Ardından otomatik verilen şifre ve kullanıcı adları bir yere kaydedilir.

Son olarak <ins>/etc/kibana/kibana.yml</ins> dosyası içindeki **elasticsearch.username** ve
**elasticsearch.password** alanlarının önündeki **#** işareti kaldırılıp oluşturulan şifreler eklenir. <br> 
>  `sudo sed -i 's/#elasticsearch.username: "kibana_system"/elasticsearch.username: ""/g' /etc/kibana/kibana.yml` <br>
>  `sudo sed -i 's/#elasticsearch.password: "pass"/elasticsearch.password: ""/g' /etc/kibana/kibana.yml`
<br>

>  `sudo nano /etc/kibana/kibana.yml`


Şifrelerin karışmamasına dikkat edilmeli, "elasticsearch.username" ve "elasticsearch.password" kısmına yanlışlıkla kibana şifresi eklenmemelidir. <br>
Ve kibana başlatılır:
>  `sudo systemctl start kibana.service`
<br>
<br>

### Şifre Değiştirme
Şifre unutma veya Elastic Stack version yükseltme gibi durumlarda yeni şifre belirlemek yukardaki yöntem kullanıldığında aşağıdaki hata alınır:
>  The password for the 'elastic' user has already been changed on this cluster <br>
Your elasticsearch node is running against a different keystore <br>
This tool used the keystore at /home/suryakumar/elasticsearch/config/elasticsearch.keystore

Bu hata önceden oluşturulan şifrelerin hala **keystore** içinde tutulmasından kaynaklanıyor. Şifreleri değiştirmenin farklı yolları var. 
>  :warning: Eğer kaybolmasından çekindiğiniz datalarınız varsa [bu yazıdaki](https://discuss.elastic.co/t/x-pack-authentication-issue/121632/7) **Option 1** seçeneğini kullanınız. :warning: 

* Eğer önemli datalarınız yoksa ve sıfırdan kurulum yapacaksanız öncelikle ELK ürünleri silinir. **Bu yöntemle tüm Elasticsearch indexleri, kullanıcıları, rolleri ve şifreleri silinir.**
>  `sudo yum remove elasticsearch` <br>
>  `sudo yum remove kibana` <br>
>  `sudo yum remove logstash` <br>

*  Uygulamalar kaldırıldıktan sonra arkada kalan dosya ve klasörler **find** komutu ile bulunur ve **rm -rf** komutu ile silinir.

>  `sudo find / -name "*elasticsearch*"` <br>
>  `sudo rm -rf /etc/elasticsearch /var/lib/elasticsearch /usr/share/elasticsearch /usr/lib/firewalld/services/elasticsearch.xml`

>  `sudo find / -name "*kibana*"` <br>
>  `sudo rm -rf /etc/kibana /usr/share/kibana /var/lib/kibana /usr/lib/firewalld/services/kibana.xml /etc/systemd/system/multi-user.target.wants/kibana.service`
<br>

>  `sudo find / -name "*logstash*"` <br>
>  `sudo rm -rf /usr/share/logstash /etc/logstash /etc/default/logstash`

>  `sudo find / -name "*filebeat*"` <br>
>  `sudo rm -rf /usr/share/filebeat /etc/filebeat /var/lib/filebeat /var/log/filebeat`

* Elasticsearch ve Kibana istenen versionlar yeniden kurulur. Kurulum için: [Elasticsearch](Elasticsearch/Elasticsearch Kurulum), [Kibana](Elasticsearch/Kibana ve Logstash Kurulum) 
<br>

Son olarak yukardaki ana başlıklardan [X-Pack Aktifleştirme](http://gitlab.merpazar.com.tr/merpa/c2c_emusiad/wikis/Elasticsearch/Security%20Ayarlar%C4%B1#x-pack-aktifle%C5%9Ftirme) ve [Şifre Değiştirme](http://gitlab.merpazar.com.tr/merpa/c2c_emusiad/wikis/Elasticsearch/Security%20Ayarlar%C4%B1#%C5%9Fifre-belirleme) 
 tekrardan uygulanır.
<br>
<br>

Daha fazla bilgi için [tıklayınız](https://discuss.elastic.co/t/x-pack-authentication-issue/121632/7).









