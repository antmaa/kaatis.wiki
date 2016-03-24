### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: NarsuMan
  * Testitapauksen hyväksyjä: Tarhytti
  * Luontipvm : 26.06.2015

### Päivityshistoria



### Testin kuvaus

Tarkistetaan, että ohjelma oikeasti lähettää käyttäjän sähköpostiin käyttäjän salasanan.

### Testin tavoite
Käyttäjille ei aiheudu päänvaivaa Forgot password toiminnon käytössä.

### Linkit

  * Vaatimus: [REQID10202]() Käyttäjän sähköpostiin saapuu yksilöllinen salasana  
  
  * Ominaisuus: [Ominaisuus Forgot Password?](Ominaisuus Forgot Password?)

### Alkutilanne (Pre-state): 

Siirrytään Ohjelman alkunätöltä ForgorPassword ikkunaan.

### Testiaskeleet (Test Steps)

esim
Toista seuraavat testiaskeleet palvelun kuormitusasteilla 30%, 50% ja 80%
 1. Annetaan olemassa olevan käyttäjätunnuksen vaadittavat tiedot ikkunaan.
 2. Tarkistetaan kyseisen käyttäjätunnuksen sähköposti.
 3. Varmistetaan saapunut salasana oikeaksi.

### Huomioitava testin aikana

esim
 * *Huomioi:*  Käyttäjä saa varmasti OIKEAN salasanan
 * *Huomioi:* esim. Lokalisaatio ja kellon aika ovat samat kuin käyttäjän aiemin valitsemat.
 * *Huomioi:* esim. Tervetuloviesti ilmestyy välittömästi (alle 1s)

### Testin lopputilanne (End-State)


 - Uusi salasana toimii

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Salasana toimii
FAIL UUsi salasana ei toimi kyseisellä käyttäjätunnuksella