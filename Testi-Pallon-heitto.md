### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Kimmo Oinonen
  * Testitapauksen hyväksyjä: 
  * Luontipvm : 24.03.2016

### Päivityshistoria

* versio 0.1 - 24.03.2016 - Kimmo Oinonen - testitapaus luotu

### Testin kuvaus

Testin tarkoituksena on kokeilla että PetCapsulessa oleva pallonheittokone toimii oikein.

### Testin tavoite

Testin tavoitteena on todentaa että videopuhelun aikana käyttäjä voi siirtyä tilaan jossa lemmikilleen voi heittää palloa.
Pallon heittäminen tapahtuu ilman ongelmia.

### Linkit

  * Vaatimus:    
  * Käyttötapaus: [UC12345]()
  * Ominaisuus: [Pallon heitto](https://github.com/antmaa/kaatis/wiki/Ominaisuus:-Pallon-heitto)

### Alkutilanne (Pre-state): 

Alkutilanteessa on videopuhelun perusnäkymä. Käyttäjä siirtyy pallonheittotilaan.

### Testiaskeleet (Test Steps)

 1. Käyttäjä painaa heitä-painiketta ja pallo lähtee koneesta. Käyttäjä näkee koneessa olevien pallojen määrän.
 2. Käyttäjä heittää palloja niin kauan kuin niitä on jäljellä.
 3. Pallojen loppuessa, niitä lisätään koneessa olevaan kuppiin. Käyttäjä näkee koneessa olevien pallojen määrän.
 4. Käyttäjä heittää palloja niin kauan kuin haluaa.
 5. Käyttäjä siirtyy videopuhelun perusnäkymään ja lopettaa sen.

### Huomioitava testin aikana

 * *Huomioi:* Pallot lähtevät koneesta
 * *Huomioi:* Kone ottaa vastaan syötetyt pallot
 * *Huomioi:* Kone näyttää pallojen määrän oikein

### Testin lopputilanne (End-State)

 - Pallojen heittäminen tapahtui onnistuneesti

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Pallonheittokone toimi oikein