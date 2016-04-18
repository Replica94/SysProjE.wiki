<!--
Pohja löytyy täältä. https://github.com/JAMK-IT/TT0S0100-software-desing-and-testing/blob/master/suunnitteludokumentaation-pohja.md
# Lähde

Tämä wiki-dokumentin runko pohjautuu seuraavaan lähteeseen. http://www.cs.tut.fi/ohj/dokumenttipohjat/pohjat/suunnittelu/hytt_drsuunnittelu.doc

Kiitokset alkuperäisen tekijöille!
-->
#Table of contents
- **1 Introduction**
    - 1.1 Purpose and coverage
    - 1.2 Product and environment
    - 1.3	Expressions, conventions and abbreviations
    - 1.4	References
    - 1.5	Overview 
- **2 System overview**
    - 2.1 Application domain
    - 2.2	System and its environment
    - 2.3	Hardware environment
    - 2.4	Software environment
    - 2.5	Preconditions
    - 2.6	Contracts and standards
- **3 Architecture description**
    - 3.1	Design principles
    - 3.2 Software architecture, modules and processes
    - 3.3 Database architecture
        - 3.3.1 Application database
        - 3.3.2 Drug database
    - 3.4 Bug and exception procedures
- **4 Module, class and process descriptions**
- **5 Outside components and technical solutions**
- **6 Abandoned solutions**
- **7 Follow-up development**
- **8 Anything else worth of notice**

***

## 1. Introduction
### 1.1	Purpose and coverage
This documentation is designed to be public documentation about the project and the product made during the Spring 2016. 

Technical documentation is for those who might want to know something about the process and the product itself. It will also tell everything about the primary technologies used during the 

Esitetään dokumentin tarkoitus, miksi se on tehty ja mihin tarkoituk-seen ja kenelle se on tarkoitettu (oman firman toteutusporukka vai ali-hankkija vai kuka).
Luetellaan, mitä asioita dokumentissa kuvataan; varsinkin jos lukija ei ole tottunut lukemaan suunnitteludokumentteja.
Määritetään suunnittelun kattavuus suhteessa määrittelyyn. Mikäli suunnittelu ei kata koko määrittelyä tulee se mainita tässä (eli mitä muita suunnitteluvaiheen dokumentteja on olemassa, esim. jos käyttö-liittymän tai tietokannan suunnittelu on irrotettu omiksi dokumenteik-seen).

### 1.2	Product and environment
The product name was decided to be The Medicutor. This product is designed to work as studying program for the students of the JAMK School of Health and Social Studies. The product will help these students in their endeavours to learn the basics and the advanced things of healthcare. Users mostly consists of 1st to 4th year students.

The product is designed to work on a browser, primarily on the PC environment. The mobile devices shall have the support in the process.

### 1.3	Expressions, conventions and abbreviations
The following list contains all the needed information about
Selitetään aakkosjärjestyksessä sanat ja käsitteet, jotka eivät ole lukijal-le tuttuja, tai joiden voidaan ajatella tuottavan sekaannuksia erikoisella käytöllään tai jotka eivät yleisesti ole tiedossa. Nämä kannattaa esittää aakkosjärjestyksessä. Esim. ASCII-merkistöstä ilmoitetaan, onko se 7-bittinen (esim. ISO 10646) tai 8-bittinen (esim. ISO 8859-1).

### 1.4	References
Luetellaan viittaukset muihin lähteisiin (dokumentit, standardit, käsi-kirjat, tyyliohjeet, jne.) viitteen mukaan aakkosjärjestyksessä. Viitteistä ilmoitetaan nimi, versio, päiväys ja mistä ne ovat löydettävis-sä. Viitteiksi voidaan laittaa esimerkiksi:

  * dokumentit, joihin on viitattu (esim. määrittely)
  * dokumentit, jotka liittyvät systeemiin tai sen rakentamiseen
  * lisätiedot
  * (koodaus)tyyliohjeet. 
  * Mikäli suunnittelu ei kata koko määrittelyä, se mainitaan tässä. Samalla selvitetään, mitä muita suunnitteluvaiheen dokumentteja on olemassa. 
  * Esimerkiksi tietokannan tai käyttöliittymän suunnittelu on voitu irrot-taa omaksi dokumentikseen).

### 1.5	Overview 
Kohdassa kuvataan dokumentin rakenne, sisältö ja organisointi; mitä missäkin luvussa käsitellään. Tämä on tärkeää varsinkin jos lukija ei ole tottunut lukemaan suunnitteludokumentteja.
Mikäli ensimmäinen luku on kokonaisuudessaan samalla sivulla kuin tämä kohta (1.5 yleiskatsaus) tai se on kovin lyhyt, ei sitä tarvitse tässä kohdassa mainita, vaan voidaan aloittaa luvun 2 asioista.
Kunkin luvun sisältöä kuvataan enemmän kuin mitä pelkkä sisällysluet-telon selaaminen kertoo.
Myös mahdolliset liitteet kuvaillaan tässä, esim. liitteet 1-4 sisältävät järjestelmän pääosien luokkakaaviot.

## 2 System overview
Luvussa esitetään toteutettavan järjestelmän yleiskuvaus, johdatus asi-akkaan ympäristöön ja sovellusalueeseen.

### 2.1	Application domain
Kuvataan ympäristö, johon tuote tai järjestelmä liittyy. Esimerkiksi TUT:n opintotoimiston salivarausjärjestelmä.

### 2.2	System and its environment
Määritetään, mitä järjestelmä tässä ympäristössä tekee, ja käyttääkö kuvattu järjestelmä muita ohjelmia tai järjestelmiä, eli onko se jonkin suuremman järjestelmän osa.

### 2.3	Hardware environment
Kuvataan laitteistoympäristö, jossa järjestelmä toimii. Esimerkiksi mitä oheislaitteita tarvitaan, mitä keskusyksiköltä odotetaan, mitä laitteiden ominaisuuksia ohjelma hyödyntää, mitkä laitteiston ominaisuudet ra-joittavat teknisiä ratkaisuja ja millaiset ovat liittymät muihin tietoko-neisiin.

### 2.4	Software environment
Esitetään järjestelmän ohjelmistoympäristö tarkkoine versioineen: käyt-töjärjestelmä, kääntäjä, muut apuvälineet, tietokantaohjelmisto, tieto-liikenneohjelmisto, www-selain, liittymät muihin ohjelmistoihin ja so-velluksiin sekä muut laitteistossa yhtä aikaa ajettavat ohjelmat. Tarvit-taessa voidaan selittää myös kehitys- ja testausympäristö. 

### 2.5	Preconditions
Mainitaan tärkeät reunaehdot. Ne ovat usein asiakkaalta vaatimuksia.  Niitä voivat olla esimerkiksi toteutuslaitteisto, ohjelmisto, lait tai ase-tukset, vasteajat, kriittisyys, oikeellisuus, turvallisuus ja ohjelmointikie-li.
Tässä voidaan mainita myös ohje dokumentin sekä koodin komment-tien, muuttujien ja funktioiden yms. kielisyydestä.

### 2.6	Contracts and standards
Jos käytetään standardien ja/tai eri sopimusten mukaisia suunnittelu-menetelmiä, kuvaustapoja, dokumentointimalleja tms., niin ne maini-taan. Kuvataan myös mahdollisesti valmisosien käyttö ja niiden ni-meämissäännöt (tarvittaessa viittaus liitteeseen tai omaan dokument-tiinsa).
Myös erilaiset direktiivit, viranomaismääräykset ja ohjeistot mainitaan, mikäli ne vaikuttavat suunnitteluun. Tässä ne voi mainita nimeltä ja kohdassa 1.5 esitetään koko lähde tarkasti.
Otetaan kantaa myös projektin aineiston luottamuksellisuuteen mikäli siitä on aiheellista mainita. Luottamuksellisuuteen liittyviä asioita ovat esimerkiksi: jakelu, säilytys, vanhojen versioiden hävittäminen jne.

## 3 Architecture description
Tämä on suunnitteludokumentin tärkein kohta. Luku sisältää asiat, jot-ka kaikkien järjestelmän toteutusta tekevien täytyy tietää ja ymmärtää. Luvussa kuvataan (perusteluineen) mm. suunnittelu¬periaatteet, tekno-logiavalinnat ja ohjelmiston arkkitehtuuri yleisesti.  Jaottelua alilukui-hin ei välttämättä kannata tehdä tässä esitetyllä tavalla, vaan kannattaa miettiä, mikä on kulloisessakin tapauksessa järkevin esitysjärjestys lu-vun asioille. Esimerkiksi kohdat 3.1 ja 3.2 kannattaa joskus yhdistää.

### 3.1	Design principles
Tässä kohdassa esitetään kehitettävän järjestelmän toteutuksen  ”pe-rusfilosofia”. Filosofia määrittelee mahdollisimman suppean ja yksin-kertaisen joukon peruskäsitteitä ja sääntöjä, joiden mukaan suunnittelu-päätöksiä nyt ja tulevaisuudessa tehdään. Peruskäsitteet ja säännöt voivat liittyä kohdan 3.2 arkkitehtuurikuvauksen joihinkin keskeisiin moduuleihin niin kiinteästi, että niiden kuvaus kannattaa siirtää tähän (tai jopa yhdistää kohdat 3.1 ja 3.2). Myös tehdyt teknologiavalinnat voivat olla osa ”sääntöjä”. Filosofian voi ajatella sisältävän järjestelmän toteutuksesta sellaiset asiat, jotka säilyvät (todennäköisesti) muuttu-mattomina koko elinkaaren ajan. Filosofia helpottaa toteuttajien keski-näistä kommunikointia ja yhdenmukaistaa suunnitteluratkaisuja järjes-telmän eri osissa. Esimerkkejä: 
  * Ohjausjärjestelmä toteutetaan mikrokontrollerissa ilman käyttö-järjestelmätukea.
  * Järjestelmä jakaantuu osiin seuraavasti: laitteisto¬abstraktio-kerros, käyttöjärjestelmäkerros ja sovellusmoduulikerros.
  * Laitteistoabstraktiokerroksen tarkoituksena on piilottaa käytet-tävän piirikortin ominaisuudet, jotta toteutusalusta on myö-hemmin tarvittaessa vaihdettavissa.
  * Käyttöjärjestelmä toteuttaa sovellusmoduulikerroksen proses-sien skeduloinnin ja keskeytyskäsittelyn ohjauksen sovellusmo-duulikerrokselle.
  * Sovellusmoduulikerroksen moduulit ovat joko passiivisia (kirjas-toja) tai aktiivisia (prosesseja). Molempien tyyppien koodirun-goista on esimerkki liitteessä x.
  * Kutakin ulkoista keskeytyslähdettä kohti määritellään ko. kes-keytyksen käsittelevä aktiivinen sovellusmoduuli.
Esimerkiksi luokka- ja tapahtumasekvenssikaavioita voi käyttää ku-vauksen selkeyttämiseksi.

### 3.2 Software architecture, modules and processes

The game engine itself is written using JavaScript, with some assets loaded from JSON. The engine is written in a mix of procedural, functional and object oriented programming style. The prototypical inheritance of JavaScript is exploited to produce class based structures. 

If future developements occur, the JavaScript implementation of the game engine might be subject to large scale refactoring. 


Tässä kohdassa esitetään yksityiskohtaisesti ohjelmiston jako osajärjes-telmiin, ohjelmiin, prosesseihin, moduuleihin, pakkauksiin ja/tai luok-kiin. Lisäksi kuvataan moduulinen välistä kommunikointia esimerkiksi tapahtumasekvenssikaavioiden avulla.
Moduuleista erotellaan "valmisosat", eli muualta sellaisenaan tai muo-katen napatut osat. Nämä seikat voi kuvata esim. moduulikaaviossa erilaisilla korostuskeinoilla.  
Tässä voidaan myös esittää nimeämiskäytäntöjä, viittauksia tyylioppai-siin yms. kaikkien moduulien toteutukseen liittyviä asioita.

### 3.3 Database architecture

Medicutor uses two separate databases: one for application data, 
such as account names and passwords and player highscores; and 
another database for constant medicine data.

#### 3.3.1 Application database

The application database uses PostgreSQL hosted on Heroku.
It contains login related data and player highscores. It holds
three tables in total.

[[https://raw.githubusercontent.com/Replica94/SysProjE/master/resources/appdb.png|alt=DB diagram]]

##### Account

The account table holds account data (usernames and passwords).

NOTE: When deleting rows from the account table, it is necessary to first 
delete rows from auth_token and score that belong to the user
that is to be deleted.

```SQL
CREATE TABLE account
(
    id serial NOT NULL,
    username character varying(20),
    pwhash character varying(255),
    CONSTRAINT account_pkey PRIMARY KEY (id),
    CONSTRAINT account_username_key UNIQUE (username)
);
```

| Field    | Description                                         |
| -------- | --------------------------------------------------- |
| id       | surrogate key                                       |
| username | account username                                    |
| pwhash   | user's password, as hashed by PHP's password_hash() |

##### Auth token

The auth_token table holds tokens that are used to authorize the user
with the *remember me*-functionality.

```SQL
CREATE TABLE auth_token
(
    id serial NOT NULL,
    userid serial NOT NULL,
    selector character varying(12) NOT NULL,
    token character varying(64) NOT NULL,
    expires timestamp without time zone NOT NULL,
    CONSTRAINT auth_token_pkey PRIMARY KEY (id),
    CONSTRAINT auth_token_userid_fkey FOREIGN KEY (userid)
        REFERENCES account (id) 
);
```

| Field    | Description                                         |
| -------- | --------------------------------------------------- |
| id       | surrogate key                                       |
| userid   | owner of the token, references account.id           |
| selector | used to select the token. stored in a cookie        |
| token    | the token itself, used to validate the login        |
| expires  | time when the token expires                         |

##### Score

The score table holds player scores.

```SQL
CREATE TABLE score
(
    id serial NOT NULL,
    accountid serial NOT NULL,
    difficulty integer NOT NULL,
    score integer NOT NULL,
    added timestamp without time zone NOT NULL,
    CONSTRAINT score_pkey PRIMARY KEY (id),
    CONSTRAINT score_account_fkey FOREIGN KEY (accountid)
        REFERENCES account (id)
);
```

| Field      | Description                                                          |
| ---------- | -------------------------------------------------------------------- |
| id         | surrogate key                                                        |
| accountid  | owner of the score, references account.id                            |
| difficulty | difficulty that the score was achieved in, 1 = easy, 2 = medium, etc |
| score      | the score as an integer                                              |
| added      | date and time when the score was achieved                            |


#### 3.3.2 Drug database

The drug database is hosted on a VPS provided by Digital Ocean
and uses MySQL. It contains medicine data that is queried from 
the application and used to populate the game with real world
data.

The Drug database is shared by other teams working on the same
project.

[[https://raw.githubusercontent.com/Replica94/SysProjE/master/resources/druq.png|alt=DB diagram]]

The drug database data was imported from Fimea.
See [Fimea's page](http://www.fimea.fi/laakehaut_ja_luettelot/perusrekisteri)
for more detailed information about the database and its fields.

	
### 3.4	Bug and exception procedures

#### JavaScript thingy
The exception protocols observed within JavaScript code are mostly absent. If modules or classes throw exceptions, no message is displayed to the user. Sometimes only feedback to the user is the apparent inoperability of certain functionalities, UI elements or the whole application. However, if a game object causes errors, the Engine catches them and redirects the message to browsers debugging log.

Virhe- ja poikkeusmenettelyt yleisellä (arkkitehtuuri) tasolla. Luvussa 4 kuvataan tarkemmin moduulitasolla. 
Virheilmoitusten tekstit tulee kiinnittää viimeistään suunnittelussa (oli-si parempi miettiä ne jo määrittelyvaiheessa). Virheenkäsittelystä ote-taan huomioon seuraavanlaisia asioita:
  * yleiset virhekäsittelysäännöt
  * yleiset moduulit virheiden käsittelemiseksi
  * virheilmoitusten tunnistaminen
  * virheilmoitusten tallettaminen (muistiin, levylle)
  * virheilmoitusten ryhmittely (vakavuus, käyttäjän vai jär-jestelmän)
  * virheilmoitustekstit.
Toiminta epänormaaleissa tilanteissa kuuluu määrittelydokumenttiin, mutta viimeistään suunnittelussa on asiaan otettava kantaa. Esimerkiksi miten järjestelmä käyttäytyy virtakatkoksissa: "nouseeko itse pystyyn" vai "jääkö jumiin".
. 
## 4 Module/class/process descriptions
Tämän luvun lukurakenne suunnitellaan ohjelman arkkitehtuurin mukaiseksi: Jos yksitasoinen jaottelu riittää, käytetään tässä esitettyä tapaa (4.1 Moduuli X, 4.2 Moduuli Y…). Jos ohjelma jakaantuu esi-merkiksi pakkauksiin, joiden sisällä on useita luokkia, kannattaa kulle-kin pakkaukselle tehdä oma kohtansa, jonka alakohdissa kukin luokka kuvataan. Pakkauksen kaikille luokille yhteiset asiat kuvataan luvun alussa, ja jos pakkauksella on rajapinta, myös se kuvataan tässä. Laa-joissa hankkeissa kunkin pakkauksen tai osajärjestelmän sisäisestä ra-kenteesta kirjoitetaan erillinen suunnitteludokumentti.
Jokaisesta moduulista kuvataan sen tehtävä, liittymät muihin osiin, ra-japinta sekä toteutusnäkökohdat. Tekniset yksityiskohdat täytyy selit-tää niin tarkasti, että kuvauksen perusteella pystytään suorittamaan moduulin testaus mustalaatikkotestauksena.

### 4.1 Module X (kustakin moduulista oma alakohtansa 4.i)

### 4.1.1 Description 
Moduulin nimi:
Moduulin tyyppi: (luokka, funktio, prosessi, pakkaus, alijärjestelmä, kirjasto)
Yleiskuvaus: Lyhyt kuvaus moduulista – miksi se on olemassa, mitä se tekee.
Asiakkaat: mitkä/minkä tyyppiset osat järjestelmästä tarvitsevat tämän osan palveluita (yleiskäyttöisen komponentin tapauksessa tämä kohta puuttuu).
Riippuvuudet ja liittymät muihin moduuleihin: Kuvataan lyhyesti, mi-ten moduuli käyttää hyväkseen muita moduuleita ja palveluita ympä-ristössään (voi usein yhdistää yleiskuvaukseen).

### 4.1.2 Interface
Kuvataan yleisesti moduulin tarjoamat palvelut ja rajapintafunktioiden yhteiset ominaisuudet (esimerkiksi virhetilanteiden käsittely). Joissain tapauksissa kannattaa antaa esimerkkejä moduulin käytöstä kuvaamalla asiakkaan ja moduulin välinen kommunikointi esimerkiksi tapahtuma-sekvenssikaaviona. Tässä mainitaan myös rajapinnasta mahdollisesti ulos näkyvät vakiot yms. määrittelyt, mahdolliset kapasiteettirajoituk-set ja niiden muuttaminen, moduulin tallettamat tilatiedot jne.

### 4.1.3 Interface functions
Tässä kuvataan erikseen omassa alakohdassaan jokainen rajapintafunk-tio:
  * Funktion nimi
  * Funktion parametrit ja paluuarvo
  * Toiminta: mitä funktio tekee
  * Esiehdot: kuvataan, mikä ohjelman tilan pitää olla ennen funk-tion kutsua.
  * Jälkiehdot: kuvataan, mikä ohjelman tila on funktion kutsun jäl-keen (mm. sivuvaikutukset).
  * Virhetilanteet: poikkeukset ja muut virhetilanteet, toiminta kun esiehdot eivät kutsuttaessa pidä paikkaansa

### 4.1.4 Module implementation
Tarvittaessa voidaan antaa ohjeita toteutusta varten, esimerkiksi:
  * Ajatuksia moduulin sisäisten tietorakenteiden toteutuksesta.
  * Ajatuksia käytettävistä algoritmeista. 
  * Tiedossa olevat mahdollisesti uudelleenkäytettävät komponen-tit.
  * Mikäli moduuli on monimutkainen, voidaan käyttää pseudokoodia, ak-tiviteettikaavioita yms. Tarvittaessa voidaan tehdä erillinen moduuli-suunnitteludokumentti.

### 4.1.5 Error handling
Kuvataan virheiden ja poikkeusten käsittely moduulitasolla.

## 5 Outside components and technical solutions
Mikäli on valmisosia eli ulkopuolisia komponentteja, niin sellaisista se-lostetaan:
  * mistä ne saadaan 
  * mihin ne sijoitetaan 
  * käyttö 
  * muuta olennaista (jotta joku toinen osaisi koota sovelluksen tai lisätä ne mukaan). 
Mikäli jotkin asiat poikkeavat projektin tavanomaisista työtavoista. "Alan tavanomaisista käytännöistä poikkeavat ratkaisut", joita alan työntekijä ei ehkä heti arvaisi. 
Esimerkiksi seuraavia asioita, mikäli tarpeellista:
  * suojaukset, turvallisuus
  * varmistukset
  * toipumiset
  * ylläpidettävyys
  * joustavuus
  * siirrettävyys tai kannettavuus.
Varsinkin jos on jokin erityinen tai poikkeava tapa tehdä jotakin. 
Myös toteutusvälineet voidaan mainita tässä, mikäli se on todellakin oleellista kertoa jo tässä (suunnittelu) vaiheessa (harvinaista eikä suosi-teltavaa, esimerkiksi B-kääntäjän versio 2.77 joka tukee D-kirjastoa 4.56). Projektisuunnitelmassahan on tarkat tiedot toteutusvälineistä. 
Esimerkiksi pystyykö ohjelma toipumaan automaattisesti sähkökatkois-ta tai käyttöjärjestelmän "kaatumisista"? -EI!!!

	
## 6 Abandoned solutions
The project did have some bad solutions which were ironed out in order to proceed in creating a perfect product.

Mietityt, mutta hylätyt, ratkaisuvaihtoehdot kannattaa kirjata peruste-luineen johonkin sopivaan lukuun tai kohtaan päivämäärineen. Siten seuraava dokumentin lukija näkee, että tuotakin asiaa on mietitty. Sa-moin jos itse lukee suunnitteludokumenttia puolen vuoden päästä, voi olla vaikea muistaa, mitä asioita on mietitty järjestelmää tehtäessä.

Projektin lopussa hylätyt ratkaisuvaihtoehdot kerätään projektisuunni-telman loppuun.

## 7 Follow-up development
Kerätään matkan varrella mieleen tulleita hyödyllisiä ajatuksia, joita ei tämän projektin puitteissa kuitenkaan suunnitella tarkemmin tai toteu-teta; esimerkiksi ajan puutteen, rahan puutteen, resurssien puutteen tai taitojen ja osaamisen takia.
Jatkokehitysajatukset kannattaa esimerkiksi numeroida, jotta niihin viittaaminen olisi helpompaa myöhemmin. Päiväys ja ehdottajan ni-mi(kirjaimet) auttavat jälkitarkastelussa, varsinkin jos lähde on projek-tin ulkopuolinen, jos vuoden kuluttua projekti saa yllättäen rahoitusta jatkokehitystä varten.
Projektin lopussa tämä luku kerätään projektisuunnitelman loppuun. Jatkokehitysajatukset voi esittää myös omana liitteenään, joka voi tar-vittaessa kulkea muidenkin projektin dokumenttien liitteenä. 

## 8.VIELÄ AVOIMET ASIAT
Luku on epävirallinen ja sitä ei pitäisi olla enää projektin lopussa. Tä-hän voidaan merkitä dokumentin elinkaaren aikana avoinna olevia eli ratkaisua vaativia asioita, jotta ne muistettaisiin selvittää ennen doku-mentin lopullista valmistumista.