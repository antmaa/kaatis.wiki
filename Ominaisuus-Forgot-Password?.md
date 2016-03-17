# Ominaisuus Forgot Password?

* Ominaisuuden vastuuhenkilö: Tero
* Hyväksytty

### Kuvaus

Asiakkaalla on mahdollisuus palauttaa salasanansa, jos se on pässyt unohtumaan.


### Käyttötapaukset (Use Cases)

Täitä käyttötapauksia voidaan tarvittaessa käyttää hyväksyntätesteinä tai pohjana niille.

### Alustavat käyttäjätarinat (User Storys)

* _Apua! Unohdin salasanani, enkä voi ruokkia Mustiani! Kunpa voisin jotenkin saada salasanani tietoon, ettei Musti näänny nälkään._

### Käyttöliittymänäkymä/mock

![](https://raw.githubusercontent.com/antmaa/kaatis/master/Forgot.PNG)

[Linkki aplikaatioon](https://www.fluidui.com/editor/live/preview/p_OfEvoKIfyPltgXJAKgPwHfeTkU8ezw8f.1458211347833)


### Ominaisuuteen liittyvät toiminnalliset vaatimukset

* Käyttäjä pääsee käsiksi Forgot Password? -toimintoon kirjautumisnäytöstä (login screen)
* Asiakkaan sähköpostiin lähetetään hänen tilinsä salasana

### Ominaisuuteen liittävät ei-toiminnalliset vaatimukset

* Salasana täytyy lähettää enintään 10 min kuluttua

### Ominaisuuteen liittyvät rajaukset

* Salasanaa ei saa lähettää väärään sähköpostiin

### Testauksessa huomioitavaa:

* Käyttäjäpalaute on otettava huomioon mahdollisimman aikaisessa vaiheessa