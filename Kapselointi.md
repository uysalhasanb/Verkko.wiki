# Verkkomallit
Tietoliikenteessä käytettään useita erilaisia standardeja määrittelemään sitä, missä muodossa dataa pitää lähettää ja vastaanottaa. Kansainvälisellä standardointijärejestö ISO:lla (International Standardisation Organisation) on ns. viitemalli (reference model), johon viitataan kun halutaan kuvata verkkojen ja ohjelmistojen toimintaa. Perustavoitteena on modulaarinen rakenne, jossa sovelluksen eri osat hoitavat tarkasti rajattuja toimintoja puuttumatta toisen osan toimintoihin. Menetelmästä käytetään nimitystä kapselointi (encapsulation).
## OSI-malli
ISO:n OSI-malli (Open Systems Interconnection Reference Model) suunniteltiin alunperin standardiksi, mutta käytännössä se on viitekehys toimintojen kuvaamiseen. OSI-malli koostuu 7 kerroksesta, joista kukin hoitaa yhden tehtävän. TCP/IP ei ole mallin mukainen, mutta useimmissa dokumenteissa viitataan vastaaviin OSI-kerrosten numeroihin, jolloin niiden summittaisesta osaamisesta on hyötyä.

Numero | Englanti | Suomi | Tehtävät | Laite
-- | -- | -- | -- | --
7 | Application | Sovellus | Varsinaiset ohjelmiston toiminnot | Tietokone
6 | Presentation | Esitystapa | Koodijärjestelmät, pakkaus ja salaus | Tietokone
5 | Session | Istunto | Kirjautuminen ja käyttäjähallinta | Tietokone
4 | Transport | Kuljetus | Miten datavirta pilkotaan lähetysyksiköiksi | Tietokone
3 | Network | Verkko | Miten reititys ja liikenteen priorisointi hoidetaan | Reititin
2 | Datalink | Siirtoyhteys | Lähiverkkoliikenteen kehysten muodostus | Kytkin ja verkkokortit / tukiasemat
1 | Physical | Fyysinen | Kaapelit, liittimet ja sähköiset arvot | Yleiskaapelointi (EN50173 standardi)

Tietokoneen ohjelmiston avulla toimivia kerroksia kutsutaan isäntäkerroksiksi (host layers) ja laitteiston avulla hoidettavista kerroksista käytetään nimityksiä media tai medium layers. Kotoinen termi on rautataso tai rautakerrokset joiden toiminnot hoidetaan verkon aktiivilaitteiden ja kaapeleiden avulla.
## TCP/IP-malli
TCP/IP-sovelluksissa ei ole tehty selkeää jakoa sovelluksen, esitystavan ja istunnon välillä, vaan ohjelmoija saa ratkaista asiat haluamallaan tavalla. Käytännössä OSI-mallin ajatukset näkyvät useimmissa käytännön ratkaisuissa.

Numero | Englanti | Suomi | Tehtävät
-- | -- | -- | --
4 | Application | Sovellus | Kaikki sovellukseen liittyvät ohjelmistokomponentit
3 | Transport | Kuljetus | Pakettien muodostus, tarvittaessa kättelyt ja kuittaukset
2 | Internet | Internet | Verkkojen välinen tietoliikenne: reititys, priorisointi ja hallinta
1 | Link | Linkki | OSI:n siirtoyhteys ja fyysinen kerros yhdistettynä -> Ethernet

OSI-mallin kerrokset kuitenkin löytyvät useimpien sovellusten protokollapinoja tutkittaessa, esim. suojattu web-liikenne Unicode, HTML, HTTPS ovat esitystapaan vaikuttavia määrityksiä, käyttäjien tunnistautumisessa taas käytetään vakiintuneita kirjastoja.
### Kuljetuskerros
Kuljetuskerroksella valittavissa on kaksi eri protokollaa. TCP (Transmission Control Protocol) on tarkoitettu suurempien tietomäärien lähettämiseen. Siinä työasema ja palvelin suorittavat ensin ns. kättelyn (hand shaking) jossa molemmin puolin annetaan lupa datan lähettämiseen. Protokollassa on mekanismi kerrallaan lähetettävän datan maksimimäärästä sopimiseen ja saadun datan kuittaamiseksi vastaanotetuksi. Internetissä lähetetyt datapaketit voivat tulla vastaanottajalle eri reittejä ja eri järjestyksessä kuin ne on lähetetty. Protokollaa käytettäessä ne saadaan alkuperäiseen järjestykseen ja kadonneet paketit pyydetään lähettämään uudelleen.

Kun halutaan lähettää lyhyitä viestejä, joiden perillemenoa ei tarvitse varmistaa, käytetään UDP-protokollaa (User Datagram Protocol). Se on ns. yhteydetön protokolla, jossa datan lähettämisestä ei sovita erikseen. Se vain lähetetään vastaanottajalle. Myöskään mitään kuittausmekanismeja tai pakettien uudelleen järjestämistä ei tehdä. DNS-palvelin on esimerkki tätä protokollaa käyttävästä sovelluksesta. Lähetetään lyhyitä kysymyksiä ja saadaan lyhyitä vastauksia.
# Kapselointi
Verkkokeskeisten (Network Centric) sovellusten suunnitteluun ja ohjelmointiin liittyy olennaisesti kapselointi (encapsulation). Siinä sovelluksen datasiirtoon osallistuvat komponentit käsittelevät ainoastaan omaan toimintaansa liittyviä tietoja lukematta tai muuttamatta kaikkea siirrettävää dataa. TCP/IP-mallin mukainen kapselointi kuvataan yleensä seuraavasti:

![Kapselointi](https://github.com/uysalhasanb/Verkko/assets/122529625/dc296cfd-c83f-47ba-9be2-74cc4abfbbdd)

Sovellus haluaa lähettää dataa. Kuljetuskerroksen protokolla lisää dataan omat tietovirran pilkkomiseen ja tiedon perillemenon varmistamiseen liittyvät tiedot. Verkkokerroksen protokolla lisää tarvittavat loogiset (IP) osoitteet ja muut verkkojen välisen tietoliikenteen edellyttämät tiedot. Lähiverkkoliikennettä varten verkkokortti lisää tähän tarvittavat fyysiset (MAC) osoitteet ja muut lähiverkon kannalta olennaiset tiedot.

Kunkin kerroksen lisäämiä tietoja kutsutaan otsakkeiksi (header). Yleisterminä puhutaan tavallisesti paketeista (packet) tai käytetään lyhennettä PDU (Protocol Data Unit). TCP/IP-mailmassa Ethernet-verkkokortin pakettia kutsutaan kehykseksi (frame), IP-pakettia IP-tietosähkeeksi (IP datagram). TCP-pakettia kutsutaan segmentiksi (segment) ja UDP-pakettia UDP-tietosähkeeksi (UDP datagram).

Kun data tulee vastaanottavalle laitteelle, verkkokortti lukee Ethernet-kehyksen tiedot ja poistaa siihen liittyvät otsakkeet. Verkkokerroksen ohjelmisto lukee IP-otsakkeet ja poistaa ne. TCP- tai UDP-ohjelmisto lukee ja poistaa kuljetuskerroksen otsakkeet. Varsinainen sovellus käsittelee jäljelle jääneen datan.

## Ethernet-kehys
![Ethernet](https://github.com/uysalhasanb/Verkko/assets/122529625/2c16c18d-7db0-49ff-aed8-abaa9cd934dd)

Ethernet-kehys alkaa ns. tahdistukuviolla, jonka tarkoituksena on kertoa, että kysessä on kokonaisen kehyksen alku, eikä esim. viallinen kehys. Siinä on vuorotellen 1- ja 0-bittejä tietty määrä. Seuraava tieto on vastaanottavan koneen fyysinen osoite. Ethernetissä tämä MAC-osoite on 48 bittiä pitkä. 24 ensimmäistä bittiä on valmistajatunnus ja loput verkkokortin 24 bittiä sarjanumero. Esitystapana heksadesimaalinumerot. DSAP ja SSAP ovat numerokoodeja, jotka kertovat mitä verkkokerroksen protokollaa Ethernet-kehys kuljettaa. Nykyisin se on lähes poikkeuksetta IP-protokolla. Nykyaikana DSAP ja SSAP sisältävät saman numeron.

## IP-datagrammi
![IP-paketti](https://github.com/uysalhasanb/Verkko/assets/122529625/fcf88ddd-c1fb-42e9-8856-7558fbdfbb37)

IP-tietosähkeessä tärkeimpinä tietoina ovat vastaanottajan ja lähettäjän loogiset (IP) osoitteet. Internetin luonteesta johtuen paketit voivat saapua perille eri järjestyksessä kuin ne on lähetetty. Tästä syystä paketit on numeroitu, jolloin ne voidaan järestää oikeaan järjestykseen vastaanottopäässä. Pitkissä datasiirroissa saatetaan joutua pilkkomaan dataa pienempiin yksiköihin matkan varrella. Reitittimet huolehtivat tästä. Lippujen avulla ilmoitetaan pilkkomisesta ja lähettäjä voi myös kieltää sen lippujen avulla. TTL (Time To Live) määrittelee kuinka monen reitittimen yli paketti saa kulkea. Tämä mekanismi estää virheellisen osoitteen omaavien pakettien loputtoman kiertämisen internetin reitittimien välillä. Windows-koneissa oletus on 128. Seuraavan tason protokolla on numerokoodi, joka kertoo, mitä IP-datagrammi kuljettaa sisällään. Yleensä se on TCP taI UDP. Ping-komentoa käytettäessä se olisi ICMP (Internet Control Message Protocol).

## TCP-segmentti
![TCPSegmentti](https://github.com/uysalhasanb/Verkko/assets/122529625/7cd54e87-95db-40a1-afbe-3e8b9a4afbe0)

Porttinumeroiden perusteella kerrotaan, mille sovellukselle data on menossa. Pakettinumerolla (segmenttinumerolla) hallitaan kuljetuskerroksen tasolla datavirran pilkkomista lähetysyksiköihin, jotka reitityksessä voivat tulla välillä hitaammin ja välillä nopeammin perille. Tästä syystä pakettien järjestys voi muuttua. Kuittauksella kerrotaan, että suurin sallittu datamäärä on otettu vastaan ja lisää dataa saa lähettää. Ikkunakoon (window size) avulla ilmoitetaan lähettäjälle kuinka paljon dataa pystytään sillä hetkellä ottamaan vastaan ja käsittelemään. Lipuilla ilmoitetaan erilaisia asioita, jotka liittyvät yhteyden avaamiseen ja sulkemiseen.