# Requirement specification

Document version 1.0

### Material classification

All material produced during this course is public.

### Rights

This document is owned by E-Team members: Eppu Heilimo, Antti Mäkelä, Lauri Korte, Santeri Taponen, Risto Karjalainen

## Introduction

  This document specifies the requirements for a medical calculations and recognition game. It also describes the most important features that will be included in the game. Some extra features may also be added that are not shown here.
  * This documentation may contain software engineering vocabulary. 

### Short product description

The client specified the product as a game that could help students with medical calculations and drug recognition. The  game will be a browser based game and the client also wishes it to work on mobile and game language will be English. The game should be used as a means of studying medical calculations according to the client. Also people who prepare for entrance exams could use this game as a prepping tool. As such this game will have multiple difficulties. Both the calculations and recognition are very important but only recognizing the medicine is not enough. Certain types of drugs, such as IVs, will be left out of the game and the client has sent a list of most used medicine. Information about the medicine will be compiled to a database.

### Client
Niilo Kuokkanen (Senior Lecturer, School of Health and Social Studies)  
**Email:** *niilo.kuokkanen(at)jamk.fi*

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
  

## Customer Profiles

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

![](https://raw.githubusercontent.com/Replica94/SysProjE/master/resources/Stakeholdermap2.png)

## General Customer Journey

Product prototype on Ninjamock: [https://ninjamock.com/s/XL6KS](https://ninjamock.com/s/XL6KS)

## Service Domain areas

**Sub-regions of the program**

The product will be available on Heroku. Both mobile and desktop versions are available.

**Different versions of the program**

The product will be running on Heroku. Should this be enough for it to work on every modern platform, there is no need for specific versions for different platforms, for example mobile or PC. Heroku is designed to work on every device, one must only have internet connection and a browser which can run the application. 

**Other things of note in our program**

  * Dashboard
    * Dashboard will be simple, functional and pleasing to the eye. We try to make it as easy to use as possible.
  * Database
    * Main database will be stationed on Digital Ocean and then used on Heroku. This will make data easier to use for our project.
  * User interface
    * Graphic user interface
  * Authentication
    * Users shall be authenticated in order for one to use this program.
  * Billing
    * Program shall be free of charge for all students of the School of Health and Social Studies. Use outside this instance can be billable but this shall be agreed separately with the Client.

## Customer Journey Maps

  

### A first year student registering a new account


The user sees the new user registration screen after clicking register on the login screen. They will enter a username (has to be unique) and a password. The entered information will then be saved to a database.


### A registered user playing the game

The user logs in to their account. Chooses the difficulty and starts a new game. After playing the game if they got a new highscore it will be saved to the database.


## Features

Here are the most important features of the program. These features are the ones described by the Client in the first meeting and from what we started to plan our own program.
  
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
    * **Side effects**; our program shall also include the side effects of the drugs, if this is possible with our database. Side effects are important; the wrong drug can be harmful for the wrong patient.
  * Requirements
    * The database must have the knowledge of the side effects for the drugs, otherwise this feature shan't be possible.
  * UI view
    * The view may be the same as in the 1st feature, but the student must recognize possible side effects of the drug.
  * Note while testing
    * The side effects must be correct, no room for errors.

Other features shall be added when it is deemed necessary. These are the most important described by the Client and the program should at least contain the one's showed above.

## Use cases

![](https://raw.githubusercontent.com/Replica94/SysProjE/master/resources/Usecase.png)

### Use case 1

   * New user registration:  
     * User chooses a username (Unique)
     * User chooses a password


### Use Case 2

   - User playing the game
     - User logins to their account
     - User plays the game

### Use Case 3
  - Administrator removing a violating user
    - Administerial person logs into the administration panel
    - Administerial person queries the list of users
    - Administerial person selects the offending user account for further inspection
    - Administerial person initiates and confirms the account deletion



## General Requirements

| ID | Description | Type | Sector | Who's responsible | Priority | 
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|GRE0001| Service has to work on mobile | Technical |  | | P1 |
|GRE0002| Service has to work on multiple web-browsers | Technical |  |  | P1 |
|GRE0003|  |  |   |  |

  * P1 = Very important, P3 = Relevant, P5 = Trivial

## Functional Requirements

| ID | Description | Type | Sector | Who's responsible | Priority | 
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|FRE0001| User has to change password | Functional |  | |P5 |
|FRE0002|  |  |  |  |
|FRE0003|  |  |  |  |

  * P1 = Very important, P3 = Relevant, P5 = Trivial

## Non-Functional Requirements

| ID | Description | Type | Sector | Who's responsible | Priority | 
|:-----:|:-----:|:-----:|:-----:|:-----:|:-----:|
|NFR0201|  No passwords and other configuration will be hardocoded for security reasons; the project source code will be hosted in GitHub where it is on public display.  | Security |   | Antti Mäkelä | P2 |
|NFR0202| The confidential user account information must be encrypted | Security |  | Antti Mäkelä | P2 |
|NFR0203|  |  |   |  |  |

  * P1 = Very important, P3 = Relevant, P5 = Trivial

### Usability

  The product will be web-based to maximize usability on different platforms. The technologies used in implementation may have a detrimental effect on usability on mobile devices unless resources are specifically allocated to mobile version implementation.

# User interface prototype


### Prototype

  Product prototype on Ninjamock: [https://ninjamock.com/s/XL6KS](https://ninjamock.com/s/XL6KS)
  


## Service/software architecture

The software design will be carried to execution at the start of the development cycle, but a rough description of the most prevalent objectives follows:
  * Intertwining of account management interface and the game logic in a coexistential manner.
  * Representing the game state with a user interface, that is intuitive to all.
  * Abstracting the input handling into a simple, cross device interface.
  * Division and encapsulation of project segments into smaller independent chunks. Developing the application concurrently must be possible for the sake of the version control.
  * Making everything easily maintainable and reusable.

## Technologies in use

* JavaScript
* HTML
* CSS
* PHP
* Python 3
* MySQL

### Application Database Diagram

![](https://raw.githubusercontent.com/Replica94/SysProjE/master/resources/schema.png)

### Medicine Database Diagram

![](https://raw.githubusercontent.com/Replica94/SysProjE/master/resources/druq.png)
![](https://raw.githubusercontent.com/Replica94/SysProjE/master/resources/druq-tables.png)

### Class Proposal Diagram

The following diagram does not necessarily represent the final class structure. However it may be a road-map for further class design. The classes in this diagram also may not present actual class, only an encapsulated portion of the software.

![](https://raw.githubusercontent.com/Replica94/SysProjE/master/resources/ClassDiagram.png)
* Account Database Helper
  * Handles connection to the account database. 
  * Performs authentication and provides account information.
* Drug Database Helper
  * Abstracts queries to the database into more usable format.
* Game User Interface
  * Displays the state of the game to the player
* Game
  * State of the game. Hosts the drug gameplay.
* Session Manager
  * Stores the data of current user authentication.
* Account Management System
  * Provides facilities for user account management.
* Account User Interface
  * Sign In and Sign Up screens.

### Deployment diagram

  
![](https://raw.githubusercontent.com/Replica94/SysProjE/master/resources/Deployment.png)


## Risk based testing plan

### Known risks and test subjects

  * Risks
    * Medicine database goes down. 
    * Bot registration.
  * Requirements
    * Product has to work on desktop and mobile and on multiple browsers -> Test the game on multiple devices and browsers.


##  Prioritization

This is the rough order in which the various functionalities will be released. Many of them shall be developed concurrently and their features depend on each other.
  * Database (medicine database and user info database)
  * Game Functionality
  * User interface

### Roadmap

[![Roadmap](https://raw.githubusercontent.com/Replica94/SysProjE/master/resources/roadmap.PNG)](https://raw.githubusercontent.com/Replica94/SysProjE/master/resources/roadmap.PNG)

## Release schedule
  * Final product in late April.