Kuka käyttää? 
- Hoitajat (aloittelevat, vähän tietävät, opintojen loppupäässä (itsenäisestä työtä), valmistunut)

Missä käyttää?
- Koululla? Kotona? Bussissa? Rannalla?

Millä käyttää?
- Mobiili (tabletti/puhelin)? Tietokone? Tehokas/tehoton kone?

Mikä on ongelma?
- Haluttais opetuspeli




Mitä tietoja lääkkeistä?
- Vaikuttava aine (esim. Burana -> ibuprofeeni)
- Halvempi versio samasta lääkkeestä (esim. Burana -> Ibumax)
- Mihin vaivaan auttaa?






Ideoita:
- SRS
- Oppii pelaajilta mikä on vaikeaa ja mikä helppoa


Tietokantavastaavat: Lauri, Juha-Matti, Samuli, Juha


# Haastattelu 1, 27.1.

- Ohjelmassa kuva lääkkeen etiketistä optimaalinen juttu
- Etiketissä lääkkeen nimi ja vaikuttava aine, ja määrä (milligrammaa jne)
- Haluaa oikean labelin
- Antotapa (injektio, IV, peräpuikko, jne)
- Onko muuta lääkettä joka annetaan muulla antotavalla
- Löytyykö oikeaa labelia? Vaikeaa (ja tekijänoikeudet)
- Labeli vaihtuu nopeasti. Kauppanimi voi vaihtua. Vaikuttava aine pysyy samana.
- Label generoidaan: poistetaan kauppanimi, säilytetään vaikuttava aine, antotapa, vahvuus
- Tabletin muodon tunnistus ei suositeltavaa
- Lääkkeiden luokittelu (antibiootit, reumalääkkeet, mielialalääkkeet, jne)
- Infuusio(?)-lääkkeet jätetään pois? Koska edistyneempää asiaa
- Mitä voi antaa kotona? Mitä voi antaa sairaalassa?
- "Myrkyt" pois (morfiini jne)
- Yleisimmin, eniten käytetyt (olemassa tilastoja)
- Samalla lääkkeellä voi olla monta eri antotapaa (tabletti, neste, infuusio, peräpuikko jne)
- Substanssiosaaja voi katsoa tietokannasta mitkä ovat yleisimmät lääkkeet
- Esimerkki: alkaa yhdellä lääkkeellä, sitten lisää toisen, ja pikkuhiljaa lisää lääkkeitä. Kun kaikki lääkkeet (esim 55 lääkettä) on käyty, niin pidetään "tentti"
- "Oppikirjamode": lääkkeiden tietoja voi selailla/etsiä pelaamatta
- Oppimisen näkökulmasta pitäisi tietää yleisimmät lääkkeet, sivuvaikutukset, ...
- Pelin ydinasia: tunnistaminen (ja toissijaisesti lääkelaskut)
- Sivuvaikutukset?
- Lääkettä ei anneta ilman että tunnetaan vahvuus
- Lääkelaskut oltava 100% oikein (ei pientäkään virhettä)
- Kirjautuminen toivottavaa (muistaa vanhat pisteet jne)
- Pelkästään englanniksi (ei lokalisointia suomeksi)
- Aikaisemmat pelit: pelattu (pakotettuna?). Ollut teknisiä vaikeuksia. Tässä työssä aihe tärkeä, joka voi koukuttaa.


Laite:
- Mobiili, tietokone
- Selain

- Käyttäjäprofiilit Narsun kautta

Tietokanta:

- Suomalainen tietokanta on hyvä koska siinä on Suomen markkinoilla hyväksytyt lääkkeet
- Suomeen hyväksymisprosessi

- Kanadalaisessa on sivuvaikutukset, joita ei välttämättä tarvi
- Kanadalainen on laaja

- Manuaalisesti lääketiedot?
- Opettajat pystyy sanomaan mitkä on eniten käytetyt/tärkeimmät lääkkeet

- KAUPPANIMET JÄTETÄÄN POIS, koska copyright/trademark jne. Burana -> Ibuprofeeni, Ibumax -> Ibuprofeeni, jne
- Vaikuttava aine on tärkein seikka


http://terveysportti.fi/
- Lähiverkosta pitäisi päästä suoraan


# Projektitapaaminen 1.2.2016

~~- Kysy asiakkaalta käykö tekaistut kauppanimet (esim. Purana)~~ Päivitys 15.2.2016: kysytty, käy
- Kysy asiakkaalta reseptissä olevista virheistä (esim. Ibuprofeenia määrätty 8000mg, eli lääkärillä tullut yksi nolla liikaa)

[Drug names](http://karelian.ovh/~karelian/drugnames.txt)

# Mockup presentation 15/2/2016

* klikkailee joka paikkaan (-> klikattavat objektit erottumaan selvästi + ehkä highlight?)
* setting / graphics are great
* might be repetitive
* want interaction with patients
  * speech bubbles (thanks for treatment, complain for long queues, etc)
* inhalable medicine calculations are difficult
* different settings/backgrounds -> children's ward, emergency ward, etc... (perhaps connected to difficulty?)
* add female characters
* practice mode (untimed, no rush)
* what to do when a drug isn't available? -> alternative drugs?
* phramacists vs nurses
* difficulty names connected to level of students? (freshman, sophomore, etc)
* choose the best package for the given prescription
* hospital: drugs in a cup
  * multiple drugs per patient, put them in a cup
* triage (evaluation of severity of problem, priorization of patients)
* get content from teachers
* cooperation with medical students for content!
* emphasis on drug recognition and dilution


# DB Schema

ER diagram of project specific database: http://student.labranet.jamk.fi/~H9132/druq/schema.png

Medical DB relationships: http://student.labranet.jamk.fi/~H9132/druq/druq.png

Medical DB tables: http://student.labranet.jamk.fi/~H9132/druq/druq-tables.png


# Program structure and style guidelines

* PHP code: Follow Basic Code Standard and Coding Style Guide in [PHP Standards Recommendations](http://www.php-fig.org/psr/) 

## Directory structure

* public/ - all files that are served on the web
  * css/ - CSS files
  * assets/ - Assets in their own subdirectories (img/, sound/ etc)
  * js/ - JavaScript files
  * api/ - AJAX interfaces
* templates/ - HTML template files
* resource/ - Resources like name lists
* lib/ - PHP classes and libraries
* config/ - Configuration files
* tests/ - Unit tests

## Queries

**Vahvuudet, lääkemuodot ja säilytysastia halutulle lääkeaineelle:**

    SELECT DISTINCT lm.laakemuotonimie, pak.vahvuus, sa.nimie
    	FROM pakkaus AS pak
    		INNER JOIN laakeaine AS la ON pak.pakkausnro = la.pakkausnumero
    		INNER JOIN laakemuoto AS lm ON lm.laakemuototun = pak.laakemuototun
    		INNER JOIN sailytysastia AS sa ON sa.astiatun = pak.astiatun
    	WHERE
    		la.ainenimi = 'IBUPROFENUM\r'
    ORDER BY lm.laakemuotonimie, pak.vahvuus, sa.nimie;

**Satunnainen lääkeaine:**

    SELECT ainenimi FROM laakeaine ORDER BY RAND() LIMIT 1;


## AJAX API

### Random lääke

`http://medicutor.herokuapp.com/api/random.php`

Hakee annetun määrän satunnaisia lääkkeitä, jotka vastaavat annettuja parametreja.

**Parametrit**: 
`n = satunnaisesti haettavien lääkkeiden lukumäärä, voi olla POST tai GET`
`form = läkkeen muoto (esim tablet)`

**Palauttaa**: json objekti jossa avaimessa drugs on array jossa lääkkeiden tiedot

Esim:

`http://medicutor.herokuapp.com/api/random.php?n=2&form=tablet`

`{"drugs":[{"drug":"olanzapinum","name":"oftarm","form":"orodispersible tablet","strength":"20 mg","container":"blister"},{"drug":"escitaloprami oxalas","name":"medac","form":"film-coated tablet","strength":"10 mg","container":"bottle"}]}`

### Lääkkeen tiedot

Hakee annetun lääkkeen tiedot.

`http://medicutor.herokuapp.com/api/drugdata.php`

**Parametrit**: drug = lääkeaineen nimi

**Palauttaa**: json objekti, jossa avaimessa "data" on array objekteja

Esim:

`http://medicutor.herokuapp.com/api/drugdata.php?drug=Indapamidum`

`{"data":[{"form":"film-coated tablet","strength":"10 mg \/ 2.5 mg","package":"Tablet container"},{"form":"film-coated tablet","strength":"10 mg \/ 2.5 mg \/ 10 mg","package":"Tablet container"},{"form":"film-coated tablet","strength":"10 mg \/ 2.5 mg \/ 5 mg","package":"Tablet container"}, ... ]}`

### Lisää score (kirjautuneelle käyttäjälle)

`http://medicutor.herokuapp.com/api/newscore.php`

Lisää uuden pistesuorituksen kirjautuneelle pelaajalle.

**Parametrit**: 
`score = Lisättävä pistemäärä (kutsutaan aina kun pelaaja lopettaa pelin)`
`difficulty = Vaikeustaso (oletus 1) EI TOTEUTETTU VIELÄ`

**Palauttaa**: JSON objekti, jonka success kenttä on true jos toimenpide onnistui, tai false jos epäonnistui. Epäonnistuessa error kentässä on tekstinä kuvaus epäonnistumisen syystä.

**Esim:**

`http://medicutor.herokuapp.com/api/newscore.php?score=599`

`{"success":true}`

**Esim:**

`http://medicutor.herokuapp.com/api/newscore.php?score=599`

`{"success":"false","error":"Not logged in"}`

### Pelaajan highscoret

`http://medicutor.herokuapp.com/api/getscore.php`

Hakeen kirjautuneen käyttäjän parhaat pistesuoritukset joko annetulle vaikeustasolle tai kaikille vaikeustasoille jos vaikeustasoa ei ole määritelty.

**Parametrit**:
`difficulty = vaikeustaso, jonka pisteet haetaan, tai kaikki vaikeustasot jos ei määritelty`

**Palauttaa**:
`JSON objekti, jonka success kenttä kertoo, onnistuiko toimenpide. Jos onnistui, niin tiedot löytyvät data kentästä, avaimina vaikeustasot ja arvoina kirjautuneen käyttäjän korkein pistemäärä kyseisellä vaikeustasolla. Jos kaikki onnistui mutta käyttäjällä ei ole pistesuorituksia annetulle vaikeustasolla, niin data kenttä on tyhjä array. Jos tapahtui virheitä, niin virheestä tekstimuotoinen kuvaus kentässä error.`

**Esim**

`http://medicutor.herokuapp.com/api/getscore.php`

`{"success":"true","data":{"1":"500","2":"600"}}`

**Esim**

`http://medicutor.herokuapp.com/api/getscore.php?difficulty=2`

`{"success":"true","data":{"2":"600"}}`

**Esim**
`http://medicutor.herokuapp.com/api/getscore.php?difficulty=3`
 
`{"success":"true","data":[]}`


### Hall of fame

`http://medicutor.herokuapp.com/api/gethalloffame.php`

Hakee parhaat pistemäärät kaikkien pelaajien keskuudesta annetulle vaikeustasolle.

**Parametrit**:
`difficulty = vaikeustaso, jonka parhaat pistemäärät haetaan (PAKOLLINEN)`

**Palauttaa**:
`JSON objekti, jonka success kenttä kertoo onnistuiko toimenpide. Pistemäärät data-kentässä järjestyksessä olevana arrayna, jossa korkein pistemäärä ensimmäisenä. Array alkiot ovat objekteja, joissa highscore kenttä sisältää pistemäärän ja username kenttä sisältää pistemäärän saavuttaneen pelaajan. Error kenttä kertoo selkokielisesti mikä meni pieleen, jos tapahtui virheitä.`

**Esim**:
`http://medicutor.herokuapp.com/api/gethalloffame.php?difficulty=1`

`{"success":"true","data":[{"highscore":"500","username":"asdf"},{"highscore":"70","username":"fdsa"}]}`

**Esim**:
`http://medicutor.herokuapp.com/api/gethalloffame.php?difficulty=2`

`{"success":"true","data":[{"highscore":"700","username":"fdsa"},{"highscore":"600","username":"asdf"}]}`

