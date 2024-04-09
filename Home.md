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