Elasticsearch'te yapılan sorguların bir **score** değeri vardır. Sorgu ve document ne kadar çok uyuşursa skor değeri o kadar yüksek olur. **Boost** ile bu **score** değeri elle kontrol edilebilir.
<br>

[Compound](http://gitlab.merpazar.com.tr/merpa/c2c_emusiad/wikis/Elasticsearch-Doc#compound-query) sorgularda aynı anda birden fazla sorgu ile farklı index alanlarında(field) arama yapılabilir. Bu noktada **boost** ile istenen field alanlarının **score değeri çarpanı** arttırılarak sorgu sonuçlarında daha öne çıkması sağlanabilir. Default değer 1'dir.
<br>

Örnek kullanım:
````ruby
GET elektronik/_search
{
  "query": {
    "bool": {
      "should": [
        {"match": {
          "name": {
            "query": "lenovo ssd",
            "boost": 1.5}
        }},
        {"match": {
          "category": "bilgisayar"
        }}
      ]
    }
  }
}
````
Yukardaki sorguda name alanı için verilen **boost:1.5** değeri ile name alanın aramada ki değeri category alanına oranla 1.5 kat arttırılmıştır. 