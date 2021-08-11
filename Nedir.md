## Logstash
Elasticsearch'e dosya gönderilirken **ekleme, çıkarma, değiştirme vb.** işlemlerden geçirmek için Logstash kullanılır. Aşağıdaki gibi çalışır:
![Screenshot_1 (1)](https://user-images.githubusercontent.com/45045243/128999948-8759d7be-8d69-4123-a8e1-5c725d12f116.png)
<br>

Datalar **input** kısmandan alınır, **filter** ile isteğe göre dönüşüm ve değişim sağlanır, ardından **output** ile istenen konuma gönderilir.
*  **Input etiketi**, dosya adı, konum, başlangıç konumu vb. ayrıntıları içerir.

*  **Filter etiketi**, dosya türü, seperator(ayırıcı), field ayrıntıları, transformasyon vb. içerir.

*  **Output etiketi**, dosyanın yazılacağı host ayrıntılarını, index adını **(küçük harf olmalıdır)**, belge türünü vb. içerir.
<br>
<br>

## Beat
Yüzlerce veya binlerce makineden Logstash veya Elasticsearch'e veri gönderebilen hafif, tek amaçlı veri göndericileri."Winlogbeat", "Filebeat" , "Metricbeat" gibi Beat data taşıyıcılar sayesinde veri yada log alınıp logstash'e veya doğrudan elasticsearch'e aktarılır. Kibana ile bu data web arayüzünden incelenir. Bu yüzden beatler yapının çok önemli bir parçasıdır.
![1_Ei-hrjkzkVPWMdPngFJSBw](https://user-images.githubusercontent.com/45045243/128999974-6a64b9c3-798f-4de4-8159-5ddd3f5bbcac.png)

*  **Filebeat:** günlük dosyalarını toplar ve gönderir.
*  **Metricbeat:** sistemlerinizden ve hizmetlerinizden ölçümleri toplar.
*  **Packetbeat:** ağ verilerini toplar ve analiz eder.
*  **Winlogbeat:** Windows olay günlüklerini toplar.
*  **Auditbeat:** Linux denetim çerçevesi verilerini toplar ve dosya bütünlüğünü izler.
*  **Heartbeat:** hizmetleri, etkin araştırmayla kullanılabilirlik açısından izler.
