### Haaste 1: Tiedon tallentaminen ja lukeminen
Kun WPF:n kanssa tottui käyttämään StreamWriter ja -Reader-olioita, tuli yllätyksenä itselleni että UWP:lla tiedon käsittely toimii eri tavalla. UWP:hen on sisään rakennettu StorageFolder ja -File-oliot, ja niiden kanssa en löytänyt ratkaisua määrätä itse tiedostosijaintia, vaan piti käyttää ApplicationData- ja Application-olioiden alla olevia valmiita StorageFolder ratkaisuja.

Seuraavana huomasin, kun löysin lopulta tien projektin Assets-kansioon, että kirjoittaminen ei ollut suoraviivaista. Tämä johtui siitä, että projektin omat kansiot olivat Read-only-kansioita, joten tässä vaiheessa piti soveltaa. Ratkaisu löytyi LocalFolder-olion alta, jonne pystyin kirjoittamaan omat tiedostot, ja siirtämään ne sen jälkeen omille kansioilleen Assets-kansion sisälle.

![](https://github.com/Jamppa88/Harjoitusty-Olio-ohjelmointi/blob/master/SaveToFile(1).PNG)
>SaveToFile-metodi

Lukeminenkin tuotti päänvaivaa, vaikka se toimi paljon suoraviivaisemmin. Tässä vaiheessa vastaan tuli asynkroniset metodit, joista tarkemmin alempana. Myös lukeminen tietyn tyyppiseen olioon hämmensi hetken, kunnes tein kyseisestä metodista Task<T>-muotoisen. Tämän jälkeen ratkaisut oli saatu.

![](https://github.com/Jamppa88/Harjoitusty-Olio-ohjelmointi/blob/master/ReadFromFile.PNG)
>ReadFromFile-metodi

### Haaste 2: Asynkroniset metodit
Asynkroniset metodit tulivat yllätyksenä projektia tehdessä, aikaisemmin kun WPF:n kanssa ei niitä tarvinnut miettiä. Suurimmaksi osaksi niiden käyttö keskittyi tiedon hallintaan. Kuitenkin kun sai kiinni miten niitä käytetään, projektin hallinta osoittautui yllättävän helpoksi. Esim. kun kutsuu tallennusmetodia, pystyy laittamaan muun ohjelman odottamaan metodin valmistumista.

![](https://github.com/Jamppa88/Harjoitusty-Olio-ohjelmointi/blob/master/SaveCall.PNG) 
>Kutsu SaveToFile-metodille Creation-sivun sisältä

### Haaste 3: Hahmojen esittäminen pääsivulla
Koska jokainen hahmo ohjelmassa on oma itsenäinen .xml-tiedosto, tarvitsin tavan jolla esittää hahmo selkeästi valintaa varten. Tätä varten käytin MVVM-suunnittelua, ja loin staattisen resurssin joka ottaa sisäänsä vain tarvitsemani tiedot.

![](https://github.com/Jamppa88/Harjoitusty-Olio-ohjelmointi/blob/master/PageResource.PNG)
>Page.Resource jolla esitän hahmot

Tarvitsin myös olion jolla esittää hahmot.

![](https://github.com/Jamppa88/Harjoitusty-Olio-ohjelmointi/blob/master/ChrViewM.png)
>CharacterViewModel

Näiden avulla lisäsin ne sitten ListView-elementtiin, johon jouduin tekemään pieniä tyylimuutoksia.

![](https://github.com/Jamppa88/Harjoitusty-Olio-ohjelmointi/blob/master/ListView.PNG)
>ListView-elementti, jossa järjestys vaihdettu horisontaaliseksi

Varsinaisessa sivun C#-koodissa liitin ListView:lle resurssin.

### Haaste 3: Popup-ikkuna
Pääsivua tehdessä tajusin, että valittaessa hahmon syntyy popup-ikkuna, joka näyttää perustiedot valitusta hahmosta, ja mahdollistaa  valinnan tai poiston. Tätä varten minun piti siis luoda oma popup-ikkuna.

![](https://github.com/Jamppa88/Harjoitusty-Olio-ohjelmointi/blob/master/Popup_XAML.PNG)
>Popupin teko XAMLissa

![](https://github.com/Jamppa88/Harjoitusty-Olio-ohjelmointi/blob/master/Popup.PNG)
>Popup käyttöliittymässä

### Muut
Ohjelman teon aikana tuli useita eri haasteita vastaan, mutta suurin osa oli niin pieniä, ettei niitä kannata mainita erityisesti. Tälläisiä olivat mm. tietotyyppimuunnokset XAML-elementteihin, haku eri paneelien sisällä olevista elementeistä yms. Näiden ratkaisut olivat helppoja, joten en suuremmin näe syytä avata jokaista näistä.



|[<- Edellinen sivu](https://github.com/Jamppa88/Harjoitusty-Olio-ohjelmointi/wiki/Aikataulun-toteuma,-Raportti)|[Seuraava sivu ->](https://github.com/Jamppa88/Harjoitusty-Olio-ohjelmointi/wiki/N%C3%A4ytteet,-Raportti)|
|:-:|:-:|