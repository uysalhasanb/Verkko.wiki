# TCP/IP-verkon periaate

![A253Verkko](https://github.com/uysalhasanb/Verkko/assets/122529625/a914baf6-b46e-4af8-8baa-e4b12f447771)

Kuvassa on kuvattu koulun verkon ydinpalvelut yhden luokassa olevan koneen kannalta. Kone on Windows 11 -käyttöjärjestelmää käyttävä työasema. Kaaviossa on koneen TCP/IP-asetusten ikkuna ja siihen liittyvät palvelimet, joiden IP-osoitteet on saatu DHCP-palvelimelta.

## DHCP-palvelu
Nykyaikaisissa koti- ja yritysverkoissa työasemat saavat tarvitsemansa asetukset **Dynamic Host Configuration Protocol** -protokollaa (DHCP) käyttävältä palvelimelta. Se antaa työasemille tyypillisesti seuraavat asetukset:

* IP-osoite
* IP-osoiteen verkko- ja koneosaan jakava verkkopeite (maski)
* Lähimmän reittitimen IP-osoite eli ns. oletusyhdyskäyttävä (Default Gateway)
* Internet-nimipalvelinten (Domain Name Service, DNS) IP-osoitteet

Aseuksissa voi olla myös runsaasti muita koneen toimintaan vaikuttavia asetuksia, mutta yleensä edellä luetellut asetukset riittävät. Nykyisin on käytössä rinnakkain IPv4 ja IPv6 osoitteet. Palvelin voi jakaa molempia tai useimmin ainoastaan IPv4 osoitteita.

### DHCP-palvelun toiminta
Käynnistyessään työasema lähettää kaikille lähiverkon koneille oseitetun **DHCP Discovery** -viestin. Jos verkosta löytyy DHCP-palvelin, se vastaa viestiin **DHCP offer** -viestillä, jossa se tarjoaa koneelle IP-asetuksia. Viestin saatuaan työasema lähettää **DHCP Request** -viestin, jolla se tilaa tarjotut asetukset. Lopullisesti asetukset ovat käytettävissä, kun DHCP-palvelin vahvistaa ne **DHCP Acknowledgement** -viestillä.

Työasema saa asetukset käyttöönsä vain määräajaksi (lease time) joka vaihtelee tyypillisesti puolesta tunnista useisiin vuorokausiin. Kun puolet määräajasta on kulunut, työasema yrittää uusia saamansa asetukset lähettämällä DHCP Request -viestin. Jos palvein vastaa siihen DHCP Acknowledgement - viestillä asetusten käyttöä voidaan jatkaa. Jos palvelimen asetuksia on muutettu, se vastaa **DHCP Not Acknowledged** -viestillä. Silloin vanhojen astusten käyttöä ei voi enää jatkaa ja asetusten haku alkaa alusta. Näin tehdään myös jos palvelimelta ei saada mitään viestiä.

## DNS-palvelu
Jokainen organisaatio vastaa omien palvelimiensa nimipalveluista. Yleisin nimipalvelu on Domain Name Service. Nimipalvelussa käyttäjä tietää palvelimen nimen ja kysyy sitä vastaavaa IP-osoitetta palvelimelta. Jos kysely koskee jonkin toisen organisaation laitetta, kysely välitetään eteenpäin, esim. oman operaattorin nimipalvelimelle (Forwarder DNS), joka taas lähettää sen tarvittaessa eteenpäin.

![Screenshot 2024-04-09 132720](https://github.com/uysalhasanb/Verkko/assets/122529625/3e191361-5ea0-43ed-853b-59debbe281be)

Internetissä tietokoneiden nimet ovat hierarkkisia. Täydellisesti muodostettu nimi (Fully Qualified Domain Name, FQDN) on muotoa `kone.organisaatio.verkkotyyppi.` Arkisessa käytössä jätetään viimeinen piste pois koneen nimestä. Esim. Rasekon web-palvelimen nimi olisi FQDN-muodossa `www.raseko.fi.`. Monet organisaatiot eivät kuitenkaan ylläpidä julkista (internettiin näkyvää) nimipalvelua, vaan ovat ulkoistaneet sen omalle operaattorilleen. Todellisuudessa Rasekon web-palvelinkaan ei ole Rasekon verkossa, vaan web-hotellin palvelimella. Sille on luotu alias. Oikea nimi on `fi-rantala.seravo.com` jolle on luotu alias, jotta kone lyötyy organisaation nimellä. Nykyisin nimien merkitys Internetissä on vähentynyt, koska koneet saavutetaan pääasiassa hakukoneiden, kuten Googlen, avulla. Organisaation sisäisessä käytössä nimipalvelinten rooli on edelleen ensiarvoisen tärkeä. Tästä syystä sisäverkossa on yleensä vähintää kaksi DNS-nimipalvelinta.

## WINS-palvelu
Suuremmissa organisaatioissa saattaa olla useita reitittimien erottamia lähiverkkoja, joissa käytetään **NetBIOS** -nimiä. Ne ovat ei-hierarkkisia konenimiä. Tyypillinen esimerkki voisi olla  SQL Server -tietokantapalvelimen instanssinimi `\\SERVER1\SQLEXPRESS`. Nimiä vastaavia IP-osoitteita voi tallentaan **Windows Internet Name Services** -palvelimelle. Jos sellainen on käytössä DHCP-palvelin kertoon osoitteen työasemille.

## Reititys
Koneen paikallisessa lähiverkossa käymä liikenne perustuu fyysisiin osoitteisiin eli ns MAC-osoitteisiin (Media Access Control). Kun työasema haluaa muodostaa yhteyden palvelimeen selvitetään ensin, mitä IP-osoitetta palvelin käyttää. Yleensä tieto saadaan DNS-palvelimelta. 

### Reititys -koneet samassa verkossa
Seuraavaksi selvitetään kuuluvatko työasema ja palvelin samaan lähiverkkoon. Se tehdään vertaamalla omaa IP-osoitetta ja maskia palvelimen IP-osoitteeseen. Jos verkko-osat molemmissa osoitteissa ovat samat, molemmat koneet kuuluvat samaan lähiverkkoon ja ne voivat keskustella suoraan keskenään.

Esim. halutaan muodostaa yhteys palvelimeen `sql1.starasoft.intra`:
1. Katsotaan omista IP-asetuksista DNS-palvelimen IP-osoite ja kysytään siltä palvelimen IP-osoitetta
2. DNS-palvelin vastaa, että tietokantapalvelin löytyy IP-osoitteesta `192.168.253.10` 
3. Saatua osoitetta verrataan omaan osoitteeseen `192.168.253.50/24`. Siinä 24 ensimmäistä bittiä kuuluu osoitteen verkko-osaan, jolloin verkoksi tulee `192.168.253.0` eli kolme ensimmäistä pisteiden erottamaa **oktettia** muodostavat verkko-osan, viimeisen oktetin jäädessä koneen osoitteeksi ko.verkon sisällä. Jos oma maski (24) yhdistetään palvelimen osoiteeseen, sillä on sama verkko-osa. Tästä päätellään, että molemmat koneet sijaitsevat samassa lähiverkossa (Local Area Network, LAN). 
4. Koska koneet ovat samassa verkossa pitää selvittää palvelimen MAC-osoite. Se saadaan selville **Address Resolution Protocol**:n avulla lähittämällä ns. ARP-kysely kaikille lähiverkon koneille "192.168.196.10 kerro MAC-osoitteesi". Kone jolla on tuo osoite, vastaa ja kertoo oman MAC-osoitteensa tyyliin "192.168.196.10 on A0-00-5D-36-FF-D2" 
5. Työasema tallentaa tämän tiedon omaan ARP-välimuistiinsa (Windows-koneessa 4 min. ajaksi).
6. Työasema lähettää viestin tähän osoitteeseen, jonka lähiverkon kytkin välittää oikeaan kaapeliin. 

### Reititys -koneet eri verkoissa
Silloin kun palvelin ja työasema sijaitsevat eri verkoissa liikenne menee perille loogisten eli IP-osoitteiden perusteella. Myös MAC-osoite tarvitaan, mutta nyt selvitetään lähimmän reitittimen (Next Hop Router) MAC-osoite. Esim. halutaan lukea iltalehden uutiset:

1. Haetaan DNS-palvelimelta [www.iltalehti.fi:n](http://www.iltalehti.fi:n/) IP-osoite 13.33.243.70
2. Otetaan oma IP-osoite 192.168.253.50 ja maski /24, joista saadaan verkon osoitteeksi 192.168.253.0
3. Yhdistetään oma maski iltalehden IP-osoitteeseen jolloin saadaan verkon osoitteeksi 13.33.243.0
4. Koska verkko-osat eivät ole samoja, liikenne pitää mennä reitittimen kautta
5. Haetaan omista IP-asetuksista reitittimen (oletusyhdyskäytävä, default gateway) IP-osoite, joka on 192.168.253.1
6. Kysytään ARP-kyselyllä, mitä MAC-osoitetta reitin 192.168.253.1 käyttää.
7. Tallenetaan vastaus c8-cb-b8-de-6b-00 ARP-välimuistiin.
8. Lähetetään viesti reitittimen MAC-osoitteeseen

### Oktetit ja maskit
Oktetilla tarkoitetaan 8 bitin muodostamaa kuviota (bit pattern). Kyseessä on binaarimuotoinen esitys, mutta koska luvuista tulee pitkiä, käytetään lyhyempiä muotoja eli kymmenjärjestelmän (desimaali) tai 16-järejestelmän lukuja (heksadesimaali)

Binääri | Heksadesimaali | Desimaali
-- | -- | --
11111111 | FF | 255
00000000 | 00 | 0

Binääriluvut ovat 2:n potensseja, esim. 1011 0011 luetaan oikealta vasemmalle: 1 x 20 + 1 x 21 + 0 x 22 + 0 x 23 + 1 x 24 + 1 x 25 + 0 x 26 1 x 27 = 1 + 2 + 0 + 16 + 32 + 128 = 179

Osoite tai peite | 1. oktetti | 2. oktetti | 3. oktetti | 4. oktetti
|---|---|---|---|---
Desimaali osoite (dot notation) | 179 | 123 | 65 | 100
Binääriosoite | 1011 0011 | 0111 1011 | 0100 0001 | 0110 0100
Binäärimaski | 1111 1111 | 1111 1111 | 1111 1111 | 0000 0000 
Desimaalimaski | 255 | 255 | 255 | 0

Maskin tarkoituksen on kertoa, kuinka monta bittiä osoitteesta kuuluu verkko-osaan. Windowsissa on perinteisesti suosittu tapaa, jossa muutetaan bittimaski desimaaliluvuksi okteteittain. Muissa käyttöjärjestelmissä kerrotaan yksinkertaisesti montako bittiä kuuluu verkko-osaan. Maskissa pitää aina olla katkeamaton 1-bittien ketju, jota seuraa katkeamaton 0-bittien ketju.

### Luokalliset ja luokattomat osoitteet
Alunperin IP-osoitteiden yhteydessä ei käytetty maskeja lainkaan (Class based addressing scheme). IP-osoitteet jaettiin osoiteluokkiin:

|Luokka|Mistä - Mihin| Konemäärä / verkko|
|---|---|---|
A|1.0.0.0 - 127.255.255.255|16 milj.
B|128.0.0.0 - 191.255.255.255| 65 534
C|192.0.0.0 - 223.255.255.255|254
D|224.0.0.0 - 239.255.255.255| Ryhmäosoitteet (multicast)
E|239.0.0.0 - 254.255.255.255| Kokeilut ja protokollakehitys

Luokallisten osoitteiden ongelmana on joko liian suuri tai liian pieni konemäärä verkkoa kohden. Tästä syystä siirryttiin käyttämään erillistä maskia, joka mahdollistaa vapaan  verkko- ja koneosan muodostamisen. Menetelmään viitataan usein termillä CIDR (Classless Inter Domain Routing).

IP-osoite tarvitaan myös pelkälle verkolle ilman koneita. Se osoite, jossa koneosassa on pelkästään 0-bittejä on verkon osoite. Lisäksi tarvitaan yhteinen osoite verkon kaikille koneille. Sitä kutsutaan levitysosoitteeksi (broadcast). Osoite, jossa kaikki konebitit ovat 1-bittejä, on verkon levitysosoite. Esim. luokan verkossa `192.168.253.0` on verkon osoite. `192.168.253.255` osoitteeseen lähetetty viesti menee verkon kaikille koneille. Tarkkaan ottaen tämä on ns. suunnattu levitysviesti (directed broadcast). Yleislevitystiviesti käyttää osoitteena `255.255.255.255` osoitetta. Kun kone etsii DHCP-palvelinta se käyttää tätä osoitettv, koska sillä ei ole vielä mitään tietoja verkosta, jossa se on. 

Useimmissa tapauksissa ja varsinkin yksityisiä osoitteita käytettäessä maskit tehdään kokonaisista okteteista tyyliin `/8`, `/16` tai `/24`. Julkisia osoitteita käytettäessä ei ole varaa tuhlata, siksi maskit voivat olla muunkin mittaisia.

Esim. pienin mahdollinen verkko sisältää kaksi konetta tai laitetta, verkon osoitteen ja broadcast-osoitteen. Tällainen verkko muodostetaan yrityksen tai kodin reittimen ja operaattorin reitittimen välille:
![Screenshot 2024-04-16 114641](https://github.com/uysalhasanb/Verkko/assets/122529625/01028c4c-5e43-4c3b-b664-7277e9d729c4)

Kuvan linkkiverkko yhdistää kodin tai pienyrityksen verkon operaattorin verkkoon. Verkon osoite on `83.124.66.4`, ensimmäisen koneen (operaattorin reitittimen liitynnän) osoite `83.124.66.5` ja oman reitittimen WAN-liitynnän (Wide Area Network -> internet) IP-osoite `83.124.66.6`. Linkkiverkon broadcast-osoite on `83.124.66.7`. Linkkiverkon laitteiden käyttämä maski on `/30`, joka olisi desimaalimuodossa `255.255.255.252`.

Konemäärältään pieniä C-luokan verkkoja voidaan yhdistää maskia muuttamalla suuremmiksi verkoiksi. Yhdistäminen pitää aina aloittaa ensimmäisestä verkosta, jotta se onnistuu. Kuvassa on yhdistetty C-luokan osoitesarjat `192.168.0.0` ja `192.168.1.0` toisiinsa käyttämällä 23 bitin verkkopeitettä `23`, joka olisi desimaalimuodossa `255.255.254.0`.
![Screenshot 2024-04-16 130752](https://github.com/uysalhasanb/Verkko/assets/122529625/38479c89-7087-4455-8f24-0541a44e9414)
Yhdistetyn verkon ensimmäinen käyttökelpoinen osoite on `192.168.0.1` ja se on perinteisellä tavalla annettu reitittimen lähiverkkoliitynnän (LAN interface) osoitteeksi. Viimeinen käyttökelpoinen osoite on `192.168.1.254`. Verkon osoite on `192.168.0.0` ja broadcast-osoite `192.168.1.255`

>⚠️ Jotkin järjestelmät eivät osaa käyttää C-luokan alkuperäisiä broadcast-osoitteita. Esim. `192.168.0.255` on täysin laillinen osoite, mutta vanhoissa Window-koneissa saa virheilmoituksen, jos koneelle antaa tämän osoitteen.

Yhdistämiskelpoisten verkkojen määrittäminen pitää aina aloittaa ensimmäisestä verkosta, jotta tiedetään mitkä verkot ovat keskenään yhdistettävissä. Seuraavassa kaaviossa on C-luokan intranet-sarjojen yhdistämissuunnitelma:

![Screenshot 2024-04-16 134536](https://github.com/uysalhasanb/Verkko/assets/122529625/719a646e-926b-4f25-b54d-3402deed3205)

### Julkiset ja yksityiset osoitteet
Julkisilla IP-osoitteilla voi käyttää suoraan internet-liikenteessä. Käytettävät IP-osoitteet on ostettava ja rekisteröitävä. Koska julkisten IPv4 osoitteiden pelättiin loppuvan määriteltiin IPv6-standardi, jossa osoitteen pituus on 128 bittiä ja johon sisältyy suoraan MAC-osoite. Yksityisiä IP-osoitteita puolestaan ei voi käyttää internet-liikenteessä, eikä kukaan voi reksiteröidä niitä itselleen. Yksityiset IP-osoitteet eli ns. intranet-osoitteet ilmenevät seuraavasta taulukosta:

Luokka | Osoite-alueet
-- | --
A | 10.0.0.0
B | 172.16-31.0.0
C | 192.168.0 - 255.0

Yksityisistä IP-osoitteista ei voi liikennöidä suoraan internettiin. Yksityinen IP-osoite on muutettava julkiseksi IP-osoitteeksi liikenteen mahdollistamiseksi. Tämä tehdään osoitteenkääntöpalvelun avulla. Palvelusta käytetään usein lyhennettä NAT (Network Address Translation). Pienissä yrityksissä ja kotiverkoissa kyseessä on yleensä NAPT (Network Address and Port Translation), josta käytetään myös lyhennettä PAT (Port-Address Translation)

#### Socket
TCP/IP-verkossa työasema muodostaa yhteyden palvelimeen IP-osoitteen ja palvelinsovelluksen käyttämän vakioidun porttinumeron perusteella. Esim. HTTP-protokolla käyttää TCP-porttia 80, SQL Server TCP-porttia 1433 ja PostgreSQL TCP-porttia 5432.

![Screenshot 2024-04-11 105213](https://github.com/uysalhasanb/Verkko/assets/122529625/8aaaaba7-6f93-469e-9c70-360fbbe8d62a)

Kun työasema haluaa muodostaa yhteyden palvelimeen sen pitää tietää etukäteen, mitä porttia palvelin sovellus käyttää (kuuntelee, listen) ja selvittää DNS-palvelimen kautta palvelimen IP-osoite. IP-osoite ja porttinumero yhdessä käytettävän kuljetustason protokollan kanssa muodostavat ns. socketin. Microsoft SQL Server:n tapauksessa kuljetustason protokollana on TCP (Transmission Control Protocol) ja porttinumerona oletuksena 1433. Yhteyden muodostuksen yhteydessä työasema kertoo oman sockettinsa tietot: IP-osoitteen ja porttinumeron. Työaseman porttinumerot ovat dynaamisia. Porttinumeroksi ilmoitetaan jokin käyttämätön portti (>1024). Tästä palvelin tietää mihin IP-osoitteeseen ja TCP-porttiin vastaukset pitää lähettää.

#NAPT-palvelu Pienyrityksellä ja kotikäyttäjällä on yleensä vain yksi julkinen IP-osoite reitittimen internet-liitynnässä (WAN interface) ja tietokoneet käyttävät yksityisiä IP-osoitteita. Liikenteen mahdollistamiseksi yksityinen IP-osoite pitää muuttaa julkiseksi ja internetistä tulevien paluupakettien osalta julkinen osoite takaisin yksityiseksi. Seuraava taulukko havainnollistaa asiaa. Luokan 253 koneet muodostaa yhteyden Rasekon web-palvelimeen. Rasekon NAT-palvelimen käyttämä julkinen IP-osoite on 62.183.143.129.

Alkuperäinen lähettäjä | Alkuperäinen vastaanottaja | Muunnettu lähettäjä | Kommentti
-- | -- | -- | --
192.168.253.50:23482 | 135.181.140.230:447 | 62.183.143.129:50001 | Opettajan kone muodostaa yhteyden
192.168.253.62:14654 | 135.181.140.230:447 | 62.183.143.129:50002 | Opiskelijan kone muodostaa yhteyden samaan palvelimeen
192.168.253.62:14655 | 13.33.243.70:447 | 62.183.143.129:50003 | Opiskelijan kone muodostaa yhteyden Iltalehden web-palvelimeen

Taulukon kirjanpidon avulla paluupaketit saadaan ohjattua oikeisiin sisäverkon yksityisiin osoitteisiin.

Tärkeimmät internetin ja sisäverkkojen palvelimet käyttävät TCP-protokollaa, joka on luotettava ns. yhteydellinen protokolla. Jotkut yksikertaiset palvelut, kuten DNS käyttävät kevyempää yhteydetöntä UDP-protkollaa (User Datagram Protocol), joka on tarkoitettu lyhyiden viestien lähettämiseen. Myös UDP:ssa on käytettävissä 65 000 porttia.

> ⚠️ Kaikki IP-sovellukset eivät käytä lainkaan porttinumeroita. Esim. PING (Packet Internet Gropher) perustuu ICMP-protokollaan (Internet Control Message Protocol), josta porttinumerot puuttuvat. Esim. jos kotona pingaa yhdeltä koneelta vaikkapa Rasekon web-palvelinta, vastaukset tulevat takaisin oikealle koneelle. Jos toinen kone pingaa samaa konetta, vastaukset lähetetään NAPT-palvelimesta takaisin ensimmäiselle pingaajalle. Pahimmassa tapauksessa ensimmäisen koneen palomuuri reagoi tähän estämällä PING-liikenteen.