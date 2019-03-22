## TODO  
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
  * https://blog.miguelgrinberg.com/post/easy-web-scraping-with-python/page/3
* domain delay


## VAJE:  
- koliko približno je teh strani? za vnaprej podane domenene cca 10.000  
- pdfjem se lahko omeji količino prenosa - ni treba celih, lahko se npr smao 10 MB, da se malo pohitri prenos  
- bloom filter: nima pojma kaj je to, neki je bluzil z contentom...ampak kakor se je kej od drugih stvari govoril na vajah, komot brez tega  
- pravi da naj nekje 2 dni pustimo to laufat, vejetno ne bomo prišli čez vse, je pa u reportu treba mal download/fetch statistike za posamezne stvari napisat  
- crawl delay: naj vsaj 1 thread ga upošteva, po defaultu naj bi bil 4 sekunde, drugače glej robots.txt; greš pač drugo domeno tačas gledat  
- redirectov ni treba handlat, lahko pa jih  
- postgres poskusi imeti ves čas odprto...ali pa uporabljaj thread pool (najbolj enostavno da se kar prenaša en connection)  
- vizualizacija: npr 1 domena, uvozi v nek program ki bo to zvizualiziral,  karkoli ubistvu, nekaj zanimivega iz tega kar imaš med podatki, lahko npr kako so domene povezane med sabo,...  
- frontierja ni nujno da se tam sploh hrani, tudi binary ni nujno da se uporabi (za page type se gre to)
  


