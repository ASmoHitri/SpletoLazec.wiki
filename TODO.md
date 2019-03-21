* DB dockerfile/image (Maja)  OK  
* Python knjižnice za delo z bazami (psycopg2)  
* frontier (Kako naredimo najbolj optimlano, implemtacija):
  + za frontier posebna tabela --> id iz page naj bo tu secondary page
  + doda se še event da se syncata
* duplicates + bonus (Gal)  
* fetchanje, parsanje + headless browser  
  * pove, katere datoteke so za shranit 
  * za fetchanje najbolje knjižnica requests (http://www.python-requests.org/en/latest/api/#classes)   
* fetchanje in shranjevanje datotek  
  * (Maja) Če prav vidim, je mišljeno da se vsebina shranjuje kar v bazo (data field tabeli page_data v shemi baze)
* redirections  
  * treba jih je pohandlat  
  * lahko se uporabi HEAD request da se predhodno preveri
* robots.txt - funkcijo, da prebere
  * če v njem definiran sitemap, je vse te strani za dodati v frontier + pazi v bazi sta dva ločena fielda robots content in sitemap content ---> se ju nekako loči ali je sitemap content podvojena zadeva ubistvu?  
* spider traps in url sanitizer  
* kanonizacija  
* report (sprotno delo) - VZPOSTAVI GOOLE DOCS  
* multiple workers (paralerizacija)  
  * ubistvu ni nujno da zadeva objektna, ena od možnih rešitev: https://www.shanelynn.ie/using-python-threading-for-multiple-results-queue/
  * threading: https://docs.python.org/3.7/library/threading.html
* domain delay
  


