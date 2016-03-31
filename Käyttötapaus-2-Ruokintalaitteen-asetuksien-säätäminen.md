### Laatija	Tero Björkman

  * Päiväys: 31.01.2016 / Versio: 1.2
  * Prosessi: Ruokintalaitteen asetuksien säätäminen
	
### Käyttäjäroolit	

  * rooli 1	Käyttäjä   
  * rooli 2	Aplikaatio
  * rooli 3	Pilvipalvelu

### Esitiedot/ehdot	

  * Asiakas on hankkinut Pet Capsulen, ja asentanut mobiiliaplikaation puhelimelleen

### Käyttötapauksen kuvaus

  * 1	Asiakas kirjautuu mobiiliaplikaatioon puhelimellaan
  * 2	Aplikaatio pyytää asiakkaalta ruokintaan liittyvät asetukset
  * 3	Asiakas syöttää annoskoon, sekä ruokinta-aikavälin asetuksiin
  * 4	Aplikaatio tallentaa asetukset pilvipalveluun
  * 5	Käyttäjä kirjautuu aplikaatioon jollain toisella laitteella
  * 6   Aplikaatio pyytää pilvipalvelulta jo tallennetut asetukset (P1)
  * 7   Asetukset tallentuvat uudelle laitteelle

![](https://www.lucidchart.com/publicSegments/view/ef2aee5b-8623-4f56-98f8-5b9076166860/image.png)

### Poikkeukset
 
   * P1	Aplikaatio huomaa että pilvipalveluun on jo aikaisemmin tallennettu ruokinta-asetukset ja pyytää käyttäjää joko lataamaan tallennetut asetukset, tai syöttämään uudet

### Lopputulos	

Tiedot on tallennettu tietokantaan.
Asiakkaalle on lähetetty vahvistus tietojen päivittämisestä.

Muut vaatimukset 
v1	Pilvipalvelun käyttäminen ei saa kestää kauemmin kuin 3 sekuntia

### Käyttötiheys

Asiakas vaihtaa asetuksia keskimäärin 3 kertaa viikossa.

### Muuta	Kuvataan muita käyttötapaukseen liittyviä oleellisia tietoja, kuten avoimia asioita, viittauksia käytettäviin koodistoihin jne.

# Lähde

Tämä wiki-dokumentin runko pohjautuu [Julkisenhallinnon suosituksiin](http://www.jhs-suositukset.fi/web/guest/jhs/recommendations/173)

Kiitokset alkuperäisen tekijöille!