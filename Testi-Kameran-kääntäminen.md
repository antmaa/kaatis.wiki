### Testitapaus ID  : TCID1234

  * Testitapauksen suunnittelija: Kimmo Oinonen
  * Testitapauksen hyväksyjä: 
  * Luontipvm : 24.03.2016

### Päivityshistoria

* versio 0.1 - 24.03.2016 - Kimmo Oinonen - testitapaus luotu

### Testin kuvaus

Testin tarkoituksena on kokeilla että videopuhelu-toiminnossa oleva kameran kääntäminen toimii oikein.

### Testin tavoite

Testissä painetaan videopuhelu-toiminnossa olevia vasen- ja oikea-painikkeita ja katsotaan että PetCapsulen kamera kääntyy haluttuun suuntaan.

### Linkit

  * Vaatimus: Kamera kääntyy käyttäjän haluamaan suuntaan.   
  * Käyttötapaus: [Linkki](https://github.com/antmaa/kaatis/wiki/K%C3%A4ytt%C3%B6tapaus-4.-Kameran-k%C3%A4%C3%A4nt%C3%A4minen)
  * Ominaisuus: [Kameran kääntäminen](https://github.com/antmaa/kaatis/wiki/Ominaisuus:-Kameran-k%C3%A4%C3%A4nt%C3%A4minen)

### Alkutilanne (Pre-state): 

Alkutilanteessa kamera on oletusasennossa tai siinä asennossa mihin se on viimeksi jäänyt. PetCapsule on valmis ottamaan vastaan komentoja kameran kääntämiseen.

### Testiaskeleet (Test Steps)

 1. Aloita videopuhelu
 2. Paina vasemmalle-painiketta, kamera toivottavasti kääntyy vasemmalle
 3. Paina oikealle-painiketta, kamera toivottavasti kääntyy oikealle
 4. Lopeta videopuhelu

### Huomioitava testin aikana

 * *Huomioi:* Painikkeen painalluksen ja kameran kääntämisen välillä on mahdollisimman lyhyt viive.

### Testin lopputilanne (End-State)

 - Kameran kääntäminen tapahtui onnistuneesti

### Testin "tuomio"/tulos (Pass/Fail Criteria):

PASS Kamera kääntyi halutusti.