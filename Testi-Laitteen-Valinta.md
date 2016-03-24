### Testitapaus ID  : TCID5672

  * Testitapauksen suunnittelija: Maaheimo
  * Testitapauksen hyväksyjä: Antti
  * Luontipvm : 24.03.2016



### Testin kuvaus

Ohjelma muodostaa yhteyden ja oikeaan laitteeseen.

### Testin tavoite

Monien laitteiden managointi onnistuu sulavasti.

### Linkit

  * Vaatimus: [REQID10202]() Asiakkaan kirjautumispyyntö palveluun saa kestää normaalisti korkeintaan (3) sekuntia   
  * Käyttötapaus: [UC12345]()
  * Ominaisuus: [Ominaisuus Laitteen Valinta](Ominaisuus Laitteen Valinta)

### Alkutilanne (Pre-state): 

Kirjauduttu sisään tunnuksilla, joille on yhdistetty monta laitetta.

### Testiaskeleet (Test Steps)


Toistetaan kaikilla laitteilla vuorotellen
 1. Valitaan ja yhdistetään laite Devices ikkunassa.
 2. Tarkistetaan onko laite yhdistynyt.
 3. Vaihdetaan laitetta

### Huomioitava testin aikana

esim
 * *Huomioi:* Juuri oikea laite yhdistyy
 * *Huomioi:* Yhdistyminen on nopeaa?
 * *Huomioi:* Laitteet eivät toimi päällekkäin, vaan vaihtaessa myös katkaisee yhteyden.

### Testin lopputilanne (End-State)

 - Jokainen laite yhdistyi ja katkaisi yhteyden sujuvasti.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Jokainen laite yhdistyi ja katkaisi yhteyden sujuvasti.

FAIL Joko yhdistymistä ei tapahtunut tai yhteyden katkaisu ei onnistunut.