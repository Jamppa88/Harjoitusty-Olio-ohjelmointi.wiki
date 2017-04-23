# UML-kaavio toteutuneista olioista
![](https://github.com/Jamppa88/Harjoitusty-Olio-ohjelmointi/blob/master/UML_final.png)

Kuvassa kaikki oliot, joilla on tällä hetkellä toiminnallisuutta ohjelmassa. Kaaviosta on ulkona osa alustavasti tehtyjä olioita, joilla ei ole vielä mitään toiminnallisuutta lisätty ohjelmaan, kuten Item ja Spell. AppStorage toimii staattisena tallenustilana, jonne voin säilöä globaaliin ohjelman käyttöön tauluja ja tietoja. Extensionit toimivat "lisä"-metodeina lähes kaikelle, että pystyn käsittelemään tiedot varsinaisessa koodissa selkeästi.

# Ohjelman toiminta

Ohjelmassa on tällä hetkellä toimiva etusivu, johon ohjelma pystyy lisäämään hahmot järkevästi esille valintaa varten. Hahmon voi valita käytettäväksi, jolloin ohjelma siirtyy varsinaiseen hahmokorttiin. Hahmon voi myös poistaa halutessaan, jonka jälkeen sivu päivittyy ja lataa käytettävissä olevat hahmot uudestaan.

### Hahmon luonti
Ohjelmassa on lähestulkoon kattava hahmonluontisivu, jonne pääsee nappia painamalla. Hahmonluonti sivu toimii monella tapaa. Valitessa rodun ohjelma täyttää kaikki tarvittavat kentät automaattisesti, ja jos rodulla on alirotuja, avaa se valikon niille. Alirotujen kanssa päivittyy vain Ability Score- kentät. Samalla tapaa toimii myös hahmoluokan valinta: kentät täyttyy automaattisesti ja avaa valinnan arkkityypille, "aliluokalle". Aliluokat eivät muuta sivulla mitään, koska niillä ei ole yleisesti mitään toimintaa perusarvoihin. Viimeisimpänä on tausta, joka myös päivittää kentät automaattisesti.

Arvoja voi vaihtaa halutessaan lennosta, ja ohjelma laskee uudestaan valinnan vaihdon vaikutuksen. Ability Scoren määritykseen ei tällä hetkellä ole työkalua, vaan käyttäjä joutuu itse täyttämään kentät käyttäen lähdemateriaalin sääntöjä. Myöskin valittavat osat kentistä ovat jätetty huomiotta, joten käyttäjällä pitää olla käsillä lähdemateriaali, että pystyy täysin sääntöjen mukaan täyttämään tarvittavat kentät.

Hahmoa tallentaessa ohjelma tarkistaa että kaikki tärkeät kentät ovat täytettynä, että ohjelma pystyy tallentamaan hahmon tietoihinsa .xml-muotoisena. Jos jokin tärkeä kenttä puuttuu, ohjelma ilmoittaa puutteista. Onnistuneen tallennuksen jälkeen ohjelma siirtyy takaisin alkuvalikkoon, johon päivittyy lisätty hahmo.

### Hahmosivu
Itse hahmosivu on vielä todella keskeneräinen. Sivu päivittää tietonsa valitun hahmon perusteella, mutta ei tällä hetkellä osaa tallentaa muutettuja tietoja siellä. Valitettavasti aika loppui kesken kurssin aikataulusta, joten kirjoitushetkellä sivu on hyvin vajavainen. Kehittäminen tulee jatkumaan tulevaisuudessa, ja mahdollisuuksien mukaan siirrän ohjelman Xamarin-alustalle. 


|[<- Edellinen sivu](https://github.com/Jamppa88/Harjoitusty-Olio-ohjelmointi/wiki/UWP-vs-WPF,-Raportti)|[Seuraava sivu ->](https://github.com/Jamppa88/Harjoitusty-Olio-ohjelmointi/wiki/Aikataulun-toteuma,-Raportti)|
|:-:|:-:|