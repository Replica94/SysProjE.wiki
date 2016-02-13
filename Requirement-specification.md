# Dokumentista

Tämä dokumentti on "elävä"-dokumentti, joka päivittyy jatkuvasti. Se on karkea vaatimusmäärittelydokumentin runko, jota voi käyttää projektien vaatimusmäärittelyn pohjana. Rakennetta saa ja pitää muokata! Tavoitteena on luoda dokumentti, joka yhdistää palvelumuotoilun ja ohjelmistosuunnittelun saumattomasti yhteen. Tekijä ei ota mitään vastuuta dokumentin sisällöstä.

tv:NarsuMan



## Requirement specification

Document version 0.1

### Material classification

Material is public

### Rights

This document is owned by E-Team members: Eppu Heilimo, Antti Mäkelä, Lauri Korte, Santeri Taponen, Risto Karjalainen

## Introduction

  * Purpose of the document 
     * This document provides the information of E-team's project's scope. 
       Document contains information about what the client demands.
      
  * Mihin se liittyy ? 

  * Tärkeätä tietää
  * 
  * Oleellista lukijalle ?
  * This documentation may contain software engineering vocabulary. 

### Customer story

The client specified the product as a game that could help students with medical calculations and drug recognition. The  game will be a browser based game and the client also wishes it to work on mobile and game language will be English. The game should be used as a means of studying medical calculations according to the client. Also people who prepare for entrance exams could use this game as a prepping tool. Both the calculations and recognition are very important but only recognizing the drug is not enough. Certain types of drugs, such as IVs, will be left out of the game and the client has sent a list of most used drugs.

### Client

 Niilo Kuokkanen (Senior Lecturer, School of Health and Social Studies)
 

### Supplier

  E-Team (See below for the members of the team)
  

### Schedule

  The schedule can be found [here](https://github.com/Replica94/SysProjE/wiki/schedule).

## Stakeholders and customers 


### Stakeholders 

* **Project team**
  * Eppu Heilimo
  * Risto Karjalainen
  * Lauri Korte
  * Antti Mäkelä
  * Santeri Taponen
* **Instructors**
  * Marko Rintamäki
  * Matti Mieskolainen
  * Paavo Nelimarkka
* **Client**
  * Niilo Kuokkanen
  * Eila Rahunen

## Customer Profiles -Lauri

* **School of Health and Social Studies**
  * 1st year students
    * new to school, knows very little if anything about drugs or healthcare in general
    * can learn some basic stuff with the product, for example basic medical calculations and drug recognition
  * 2nd year students
    * has some kind of knowledge about healthcare
    * can learn more advanced stuff with the product, medical calculations and drug recognition
  * 3rd year students
    * has higher knowledge about healthcare
    * can use the product to educate one even further
    * can train for exams
  * 4th year student
    * can continue educating one with this program, same as above

## Stakeholder map

![](http://student.labranet.jamk.fi/~H8652/Projectcourse/Stakeholdermap.png)

## General Customer Journey

tähän tullee jotain hianoa

![](https://camo.githubusercontent.com/1429ec848bc406a1bc7f38874188e4af03d3ee46/68747470733a2f2f7777772e64726f70626f782e636f6d2f732f6c6f7076357a6a6a337076676261392f757365725f6a6f75726e6579732d30322e706e673f646c3d31)

Käydään läpi asiakaspolku, jossa käytetään nimettyjä sidosryhmien edustajia

  *  [Mikä ihmeen palvelupolku](https://www.google.fi/search?q=palvelupolku&espv=2&biw=1626&bih=843&site=webhp&tbm=isch&tbo=u&source=univ&sa=X&ved=0ahUKEwjU3Kn22pnKAhWDWywKHWrDB-wQsAQIHA)


## Service Domain areas -Lauri

**What kind of sub-regions does the program have?**

The product will be available on Heroku. This means that a desktop version is available and if Heroku works on a mobile device then also a mobile version is available.

**Are there any different versions of the product?**

The product will be working on Heroku. Should this be enough for it to work on every modern platform, there is no need for specific versions for different platforms. Heroku is designed to work on every device, one must only have internet connection and a browser which can run the application. 

**Other things of note in our program**

  * Dashboard
    * Dashboard will be simple, functional and pleasing to the eye. We try to make it as easy to use as possible.
  * Database
    * Main database will be stationed on Digital Ocean and a database on Heroku. This will make data easier to use for our project.
  * User interface
    * Graphic user interface
  * Authenticity
    * Not sure what this means?
  * Billing
    * Program shall be free of charge for all students of the School of Health and Social Studies. Use outside this instance can be billable but this shall be agreed separately with the Client.

## Customer Journey Maps

  * Tarkennetaan kuvausta tehtävän mukaisesti ?

### Asiakaspolku käytöönotto [asiakasprofiili_1] näkökulmasta

* lorem ipsum
* Blue Print-kuva ?


### Asiakaspolku tuotteen takuukorjaus [asiakasprofiili_2] näkökulmasta

* lorem ipsum
* Blue Print-kuva ?

### Asiakaspolku tuotten uudelleenasennus [asiakasprofiili_3] näkökulmasta

* lorem ipsum
* Blue Print-kuva ?


## Features -Lauri

Here are the most important features of the program. These features are the ones described by the Client in the first meeting and from what we started to plan our own program.
  * [MVP - Minimum Viable Product Features](https://en.wikipedia.org/wiki/Minimum_viable_product)

### Feature 1

  * Description
    * **Drug recognition**; students need to be able to recognize a good few drugs in order to be graduated from the school. This is crucial, for wrong dosages can be disastrous.
  * Requirements
    * We shall use fake labels on our drugs, but the effective substances must be real and they must be right. Because of this we shall use specifically made database for our program, which contains all needed data.
  * UI view
    * We shall show a fake labeled drug to the student who then needs to recognize this drug based on the effective substance written on the side of the box.
  * Note while testing
    * The recognition of the effective substances must be right, there is no room for errors here.

### Feature 2

  * Description
    * **Drug calculations**; while this was not supposed to be one of the most important features of the program, the Client insists that this will be on the program. Therefore this feature has become the 2nd important feature of the game. Drug calculations are very important for the students and they must be done right, otherwise there will be serious consequences.
  * Requirements
    * The database described before will be needed here as well. In addition some careful mathematics is required from us to work out the right answers. And these answers must be right, errors shall be forbidden.
  * UI view
    * The view may be the same as in the 1st feature, but it will take the student to calculation site, where one must figure out the right dosage for the character in the game.
  * Note while testing
    * Calculations must be right, errors shan't happen.

### Feature 3

  * Description
  * Requirements
  * UI view
  * Note while testing

### Feature 4

  * Description
  * Requirements
  * UI view
  * Note while testing

## Use cases

### Tärkeimmät käyttötapaukset kuvana

![](https://www.lucidchart.com/publicSegments/view/6994e113-aa9d-4eeb-ab5d-edc605b604ef/image.png)

### Käyttötapaus 1

   * [Rekisteröityminen](https://github.com/JAMK-IT/TT0S0100-software-desing-and-testing/blob/master/kayttotapauskuvauksen-pohja.md)

### Käyttötapaus 2

   * [Salasanan vaihto](https://github.com/JAMK-IT/TT0S0100-software-desing-and-testing/blob/master/kayttotapauskuvauksen-pohja.md)

### Käyttötapaus 3

   * [Esimerkki4](https://github.com/JAMK-IT/TT0S0100-software-desing-and-testing/blob/master/kayttotapauskuvauksen-pohja.md)

### Käyttötapaus 4

   * [Esimerkki4](https://github.com/JAMK-IT/TT0S0100-software-desing-and-testing/blob/master/kayttotapauskuvauksen-pohja.md)

## Risks

   * Tunnistetaan ohjelmistoon/palveluun liittyviä riskejä..
   * [Riskienhallinta](https://fi.wikipedia.org/wiki/Riskienhallinta)

| Vaatimus ID | Kuvaus | Tyyppi | Osa-alue | Vastuullinen | Prioriteetti | 
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|RISK001| Käyttäjämäärän äkillinen lisääntyminen, esim poikkeustilanteen aikana | - | P1 |
|RISK002| Palvelun käytettävyys heikkenee kovan kuormituksen aikana | Toiminnnallinen |  | P5 |
|RISK003| Heikon verkkoyhteyden vaikutus palvelun käyttöön | Toiminnnallinen | - | P3 |

  * Miten taulukoita luetaan: P1 = Erittäin tärkeä, P3 = Oleellinen, P5 = Triviaali

## General Requirements

  * Tässä osiossa voidaan nostaa esiin huomioitavia tärkeitä vaatimuksia, jotka on hyvä pitää mielessä!

| Vaatimus ID | Kuvaus | Tyyppi | Osa-alue | Vastuullinen | Prioriteetti | 
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|YVA0001| Palvelun täytyy toimia Android versiosssa 4.x alkaen | Tekninen | "ASAP"-tuotantotiimi | P1 |
|YVA0002| Palvelun täytyy toimia Windows Phonessa | totetutus |  "ASAP"-tuotantotiimi | P2 |
|YVA0003| Palvelun täytyy toimia Windows 95:ssa, koska johtajalla on moinen koneessaan! | totetuts |  "ASAP"-tuotantotiimi | P5 |

## Functional Requirements

| Vaatimus ID | Kuvaus | Tyyppi | Osa-alue | Vastuullinen | Prioriteetti | 
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|VAT0001|  | Toiminnnallinen | "ASAP"-tuotantotiimi | P1 |
|VAT0002| Käyttäjä voi tarvittaessa vaihtaa salasanansa | Toiminnnallinen |  "ASAP"-tuotantotiimi | P5 |
|VAT0003| Salasanan vaihdon jälkeen ei käyttäjän tarvitse kirjautua uudestaan | Toiminnnallinen |  "ASAP"-tuotantotiimi | P3 |

  * Miten taulukoita luetaan: P1 = Erittäin tärkeä, P3 = Oleellinen, P5 = Triviaali


## Non-Functional Requirements

  * [Esimerkkejä tietoturvavaatimuksista](https://confluence.csc.fi/display/oppija/10.+Tietoturvavaatimukset)

| Vaatimus ID | Kuvaus | Tyyppi | Osa-alue | Vastuullinen | Prioriteetti | 
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|VAL0201| Palvelun pitää skaalatua hetkellisesti 1000 käyttäjälle | Skaalautuvuus | "ASAP"-tuotantotiimi | P1 |
|VAL0202| Palvelun saatavuus on oltava 99.1 % | Stabiilisuus |  "ASAP"-tuotantotiimi | P5 |
|VAL0203| Käyttäjän tiedot on salattavat | Tietoturva |  "ASAP"-tuotantotiimi | P3 |

  * Miten taulukoita luetaan: P1 = Erittäin tärkeä, P3 = Oleellinen, P5 = Triviaali

### Usability



  * Mitä on otettava huomioon ?
  * Asiakkaan toiveet ?
  * Teknologiset osa-alueet/asiat, jotka vaikuttavat käytettävyyteen?

# User interface prototype


### Prototype

  Product protptype on Ninjamock: [https://ninjamock.com/s/XL6KS](https://ninjamock.com/s/XL6KS)
   * Tarvittavat tiedot prototyypin tarkasteluun


## Service/software architecture

  * Tämä osio voidaan sisällyttää osaksi teknistä suunnittelua. 
  * Vaatimusmäärittelyssä voi kuitenkin olla  hyvä tarvittaessa kuvata yleistä totetutusta ja siihen liittyviä ongelmakohtia
  

![](https://camo.githubusercontent.com/5c169deb4debb278bb6219208f577843075ddab3/68747470733a2f2f7777772e64726f70626f782e636f6d2f732f6179707170797376726831316133312f636f6e747269626f6172642d6172636869746563747572652e706e673f646c3d31)

   * [Esimerkki elävästä elämästä](https://confluence.csc.fi/display/OPHPALV/Koodistopalvelun+tekninen+dokumentaatio)




### Class proposal

  * Yleensä osa tarkempaa suunnittelua
  * Voidaan viitata linkeillä...

  * Tunnistetut luokkaehdokkaat

![](https://www.lucidchart.com/publicSegments/view/16b2b5a7-f349-48bf-8efb-594521131e09/image.png)

### Class Diagram

  * Ainoastaan karkea kuvaus tarpeen ?

![](https://www.lucidchart.com/publicSegments/view/c680dd6c-6e68-43b7-bf6c-421bbe21a17c/image.png)

### Sequence Diagram

  * Sekvenssikuvalla on aika kätevä esittää muutakin

![](https://en.wikipedia.org/wiki/File:CheckEmail.svg)

### Deployment diagram

  * Vaatimusmäärittelyssä tämä saattaa olla yksi hyödyllisimpiä UML-kuvauksia ?
  * Miten ohjelmisto/palvelu tulee karkeasti toimimaan osana vanhaa totetutusta..
  * Miten olemassa oleva järjestelmä tulee karkeasti toimimaan

![](https://www.lucidchart.com/publicSegments/view/6f727a36-f880-4dca-b5ac-133f6f860697/image.png)


## Risk based testing plan

### Tunnistetut riskit ja testikohtee

  * Riski -> Testaustarve
  * Vaatimus -> Testaustarve


##  Release plan and priorisation

Julkaisujärjestys ei aina ole lineaarinen. [Ks. Kriittinen polku](https://fi.wikipedia.org/wiki/Kriittinen_polku)
Joskus se saattaa tuntua siltä: [Release Plan](https://wiki.documentfoundation.org/ReleasePlan)


Toiminnallisuudet ja toteuttamisjärjestys

  * Ominaisuus 1 - Maaliskuu 2019
  * Ominaisuus 3 - Huhtikuu 2019
  * Ominaisuus 5 - Toukokuu 2019
  * Ominaisuus 2 - Syyskuu 2019
  *     


### Priorisation 


  * Miten taulukoita luetaan: P1 = Erittäin tärkeä, P3 = Oleellinen, P5 = Triviaali


## Standardid ja lähteet

  * ISTQB
  * IPMA
  * etc..



# Lähteet

# Lähteitä

  * https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely