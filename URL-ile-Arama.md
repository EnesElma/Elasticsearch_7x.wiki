Normalde Kibana veya terminalde Curl ile işletilen sorgular direkt url şeklinde de çalıştırılabilir. Elasticsearch içindeki rest api ile yapılabilir.
<br>

Örneğin **filmler** isimli bir indexte, içinde "star" geçen Document'ler istenirse url kısmına aşağıdaki gibi yazılmalıdır:
>  `http://ip_no:9200/filmler/_search?q=star`

Veya içinde "star" geçen ama "2010" öncesi filmler:
>  `http://ip_no:9200/filmler/_search?q=year:>2010+title:star`
