### Testitapaus ID  : PCPR102

  * Testitapauksen suunnittelija: Tero
  * Testitapauksen hyväksyjä: Tero
  * Luontipvm : 12.03.2016

### Päivityshistoria

* versio 1.1 - 24.03.2016 - Tero - pohjaan tehty kosmeettisia muutoksia
* versio 1.0 - 12.03.2016 - Tero - testitapaus hyväksytty
* versio 0.1 - 12.03.2016 - Tero - testitapaus luotu

### Testin kuvaus

Kokeillaan, että ruokintakone osaa annostella oikean määrän ruokaa, sekä toimii aplikaatiosta käsin.

### Testin tavoite

Löytää mahdolliset viat ruokintalaitteen toimivuudessa ja korjata ne.

### Linkit

  * Vaatimus: Koneen toimiminen moitteettomasti aplikaatiota käytettäessä
  * Käyttötapaus: [Käyttötapaus 2 Ruokintalaitteen asetuksien säätäminen](Asetuksien säätäminen)
  * Ominaisuus: [Ominaisuus Puheluruokinta](Puheluruokinta)

### Alkutilanne (Pre-state): 

Aplikaatio on käynnistetty ja ruokintalaitteen ruokasäiliö on täytetty.

### Testiaskeleet (Test Steps)

Toista seuraavat testiaskeleet ruokintalaitteen annoskooilla 50 grammaa, 150 grammaa ja 300 grammaa
 1. Aktivoi kone aplikaatiosta
 2. Mittaa annosteltu ruokamäärä
 3. Tarkista ettei mikään ole mennyt rikki

### Huomioitava testin aikana

 * *Huomioi:* Kone ei saa jumiutua missään vaiheessa
 * *Huomioi:* Annosteluun ei saa kulua enemmän kuin 5 sekuntia

### Testin lopputilanne (End-State)

 - Annostelu onnistui aplikaatiosta ja kone ei jumiutunut.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Kone annosteli oikean määrän ruokaa +-5 grammaa

FAIL Kone jumiutui tai ei toiminut aplikaatiosta