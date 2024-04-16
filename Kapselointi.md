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