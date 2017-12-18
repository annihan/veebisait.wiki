[anni-liisi.hanni.ee](https://anni-liisi.hanni.ee/)

Saidil on HTTPS ja kasutakse muid turvalisuse norme (nt admin kataloogile on ligipääs keelatud).
- Kirjutasin sellest [siin](https://anniliisi.wordpress.com/2017/09/30/kuidas-panna-paris-oma-veebileht-pusti/)

Saidil on näidissisu piisavas mahus. Lehestik paistab korralik ja ei ole liigseid komponente, mida ei kasutata. Lorem, Hipster, Pirate jm Ipsum ei ole lubatud. Lisasin oma CV ja Kontakti lehel kirjutasin endast
![Lehe sisu](https://anniliisi.files.wordpress.com/2017/12/lehe-sisu.png?w=525)

Saidil on kasutusel oma Post Type nt sündmus/arvustus/vms ja on olemas vastav vaade nt /uritused vms. Post Type on ise loodud, mitte ei ole valmislahendus. Post Type’i ja sellele kohase vaate loomiseks võib kasutada mingisugust lisateeki. E-poe puhul on tootel eriväli nt kaunisus, mehelikkus, naiselikkus (1-10) vms.
- Teemaga Bridge tuli kaasa Portfolio ja Testimonials Post Type
![Post Type](https://anniliisi.files.wordpress.com/2017/12/lisa.png)

Saidil saab lisada kommentaare postitustele või e-poe puhul toodetele, soovitavalt eraldi lisatud DISQUS vms, mitte sisseehitatud moodul.
- Lisasin plugina Disqus Comment System, mis aga ei töötanud; võtsin selle maha ja nüüd saab kommenteerida.
![Comment](https://anniliisi.files.wordpress.com/2017/12/comment.png?w=525)

Saidil on kontaktivorm, mis kasutab spämmitõrjeks reCAPTCHA‘t või muud alternatiivi.
- Lisasin plugina Contact Form 7
![reCAPTCHA](https://anniliisi.files.wordpress.com/2017/12/recaptcha.png?w=525)

Saidile on lisatud Google Analytics või alternatiiv.
- Ühendasin lehe Google Analytics'iga ja lehele lisasin plugina Monster Insights
![GA](https://anniliisi.files.wordpress.com/2017/10/anni-ga-e1509913163319.png?w=525)

Saidil on üks leht küljemenüüga alamlehtedest ja nendele saab ligi. Näiteks leht Toidumenüü. Lehele navigeerides on seal alamenüü küljel Päevapakkumised, Joogikaart, Desserdid jne). Nendel lehtedel liikudes küljemenüü säilib. 
- Lisasin alamlehe Minust -> CV

Saidil on galerii (piltide vahetus töötab ka mobiilsel seadmel näpu pühkimisega), e-poe puhul toote juures tootepiltidele sama nõue.
- Eraldi on Post Type Portfolio, mille kaudu saab hästi galeriid lisada.
![Portfoolio](https://anniliisi.files.wordpress.com/2017/12/porfoolio.png)

Saidil on erilahendusena ilus ja huvitav Not Found 404 leht.
- Lisasin teistmoodi tekstid.
![404](https://anniliisi.files.wordpress.com/2017/12/404.png?w=525)

Saidil on töötav otsing. 
- Teemaga ei tulnud seda kaasa ja enda lehel pole seda vaja ka.

Saidil on töötav RSS viide.
- Tuleb WordPressiga kaasa

Saidil on saidikaart XML kujul (ingl sitemap).
- Lisasin plugina Google XML Sitemap Generator (lähemalt kirjutasin [siin](https://anniliisi.wordpress.com/2017/10/09/otsingumootorid-ja-seo/))

Saidi kujundus töötab hästi mobiilsel seadmel.
- WordPress automaatselt kohandub mobiili
![Mobiilis](https://anniliisi.files.wordpress.com/2017/12/mobiil.png)

Saidil on lahendatud varundamine väljaspool serverit (andmebaas ja failid).
- Lisasin plugina UpdraftPlus - Backup/Restore ja selle alt läksin Settings -> UltraftPlus Backup/Restore -> Settings -> Google Drive ja ühendasin ära oma kontoga.
![Backup](https://anniliisi.files.wordpress.com/2017/12/bakcup.png?w=525)

Saidil on genereeritud sobivad favicon’id.
- Telefoni laadisin app'i Logo Maker ja seal tegin logo ja lisasin kodulehele.
![Favicon](https://anniliisi.files.wordpress.com/2017/12/favicon.png)

Saidil on üles ühe lehe või selle osa ulatuses A-B testimine.
- Lisasin plugina Nelio A/B Testimine ja selle kaudu tegin Kontakti vormi testimise. Sealt valisin Nelio A/B Testing -> Add Experiment -> New A/B Test for Pages (tegin kaks erinevat kontaktivormi)
![A/B testimine](https://anniliisi.files.wordpress.com/2017/12/ab.png?w=525)

Saidil on vähemalt ühe sotsiaalvõrgustiku (Twitter, Instagram, Facebook) postituste voog.
- Lisasin plugina Instagram Feed ja lisasin selle Minust lehe alla.
![Instagrami voog](https://anniliisi.files.wordpress.com/2017/12/mobiil.png)

On olemas Installeerimise juhis, kuidas sellist lehte üles seada ja eraldi tõendus kogu eelpool loetletud funktsionaalsuste kohta GitHub’i Wiki’i keskkonnas samas repositooriumis.
- Vaata lisaks [siit](https://github.com/annihan/veebisait/wiki/Installeerimise-juhis)