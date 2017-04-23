# UWP vs WPF

UWP käyttäytyy yllättävän eri tavalla, kuin WPF. Suurimpana erona suunnitteluun näkyy se, että UWP:lla pystyy simuloimaan miten ohjelma toimii mobiilialustassa. Käydään nopeasti läpi näkyvimmät erot.

* UWP:lla on omat, joskus hyvinkin erilaiset työkalut XAMLin kirjoittamiseen, päällimäisenä RelativePanel.

UWP:n suurin etu on RelativePanel-komponentin käyttö, jolla voi sijoittaa muita komponentteja paneeliin muiden komponenttien mukaan. Tämän avulla sain helposti rakennettua varsin monitasoisia paneeleja, ja lisäämään paneeleihin komponentteja C#-koodilla minne tahansa paneeliin.

* UWP:n tiedon tallennus toimii C#-koodissa hyvin eri tavalla kuin WPF-alustalla.

Kun WPF-alustalla käytetään yleensä StreamWriter-oliota tiedostojen kirjoitukseen, UWP:ssa tiedostot toimivatkin hyvin eri tavalla. UWP käyttää StorageFolder-muotoisia oliota kansioden käsittelyyn, ja StorageFile-olioita tiedostoihin. Näistä lisää myöhemmin, koska näiden kanssa oli monia haasteita työn kanssa.

![](https://github.com/Jamppa88/Harjoitusty-Olio-ohjelmointi/blob/master/SaveToFile(1).PNG)
>Tallentamisen metodi

### Miksi UWP?
UWP:n käyttö oli tietoinen valinta projektiini, koska halusin kehittää ohjelman mobiilialustat mielessä. UWP:n kautta sain paljon hyvää kokemusta mobiililaitteiden tiedon käsittelyyn. Suurimmilta osin kuitenkin UWP toimii samalla tapaa kuin WPF, joten kaikkea ei tarvinnut opetella alusta alkaen.


|[<- Edellinen sivu](https://github.com/Jamppa88/Harjoitusty-Olio-ohjelmointi/wiki/Johdanto,-Raportti)|[Seuraava sivu ->](https://github.com/Jamppa88/Harjoitusty-Olio-ohjelmointi/wiki/Toteutuneet-toiminnot,-Raportti)|
|:-:|:-:|