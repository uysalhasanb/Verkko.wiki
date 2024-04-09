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
Koneen paikallisessa lähiverkossa käymä liikenne perustuu fyysisiin osoitteisiin eli ns MAC-osoitteisiin (Media Access Control). Kun työasema haluaa muodostaa yhteyden palvelimeen selvitetään ensin, mitä IP-osoitetta palvelin käyttää. Yleensä tieto saadaan DNS-palvelimelta. Seuraavaksi selvitetään kuuluvatko työasema ja palvelin samaan lähiverkkoon. Se tehdään vertaamalla omaa IP-osoitetta ja maskia palvelimen IP-osoitteeseen. Jos verkko-osat molemmissa osoitteissa ovat samat, molemmat koneet kuuluvat samaan lähiverkkoon ja ne voivat keskustella suoraan keskenään.

Esim. halutaan muodostaa yhteys palvelimeen `sql1.starasoft.intra`:
1. Katsotaan omista IP-asetuksista DNS-palvelimen IP-osoite ja kysytään siltä palvelimen IP-osoitetta
2. DNS-palvelin vastaa, että tietokantapalvelin löytyy IP-osoitteesta `192.168.253.10` 
3. Saatua osoitetta verrataan omaan osoitteeseen `192.168.253.50/24`. Siinä 24 ensimmäistä bittiä kuuluu osoitteen verkko-osaan, jolloin verkoksi tulee `192.168.253.0` eli kolme ensimmäistä pisteiden erottamaa **oktettia** muodostavat verkko-osan, viimeisen oktetin jäädessä koneen osoitteeksi ko.verkon sisällä. Jos oma maski (24) yhdistetään palvelimen osoiteeseen, sillä on sama verkko-osa. Tästä päätellään, että molemmat koneet sijaitsevat samassa lähiverkossa (Local Area Network, LAN). 
4. Koska koneet ovat samassa verkossa pitää selvittää palvelimen MAC-osoite. Se saadaan selville **Address Resolution Protocol**:n avulla lähittämällä ns. ARP-kysely kaikille lähiverkon koneille "192.168.196.10 kerro MAC-osoitteesi". Kone jolla on tuo osoite, vastaa ja kertoo oman MAC-osoitteensa tyyliin "192.168.196.10 on A0-00-5D-36-FF-D2" 
5. Työasema tallentaa tämän tiedon omaan ARP-välimuistiinsa (Windows-koneessa 4 min. ajaksi).
6. Työasema lähettää viestin tähän osoitteeseen, jonka lähiverkon kytkin välittää oikeaan kaapeliin. 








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