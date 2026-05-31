# MongoDB
<img width="1200" height="600" alt="image" src="https://github.com/user-attachments/assets/e3f6d96e-1a95-43e6-a9b6-505bb0bd4322" />

## Inleiding
Een van de belangrijkste keuzes die je voor je website moet maken, is de keuze tussen MySQL en NoSQL. Een verkeerde keuze kan tot ongewenste situaties leiden. MongoDB komt in beeld wanneer je deze keuze moet maken. Het is een sterke oplossing voor websites die veel data verwerken, contentmanagementsystemen, en databases die met de tijd groeien.

## NoSQL
De afgelopen jaren is NoSQL, door de exponentiële toename van data, uitgegroeid tot een alternatief voor de huidige relationele databasesystemen. Het grootste verschil tussen relationele en NoSQL databases is dat relationele databases data opslaan in tabellen en kolommen, terwijl NoSQL data opslaat in een JSON-structuur.

Wat de voordelen van NoSQL systemen betreft, bieden ze ten eerste prestatieverbeteringen. Lees en schrijfbewerkingen zijn veel sneller dan in relationele databases. Ten tweede zijn NoSQL systemen horizontaal schaalbaar. Duizenden servers kunnen samenwerken om ongelooflijk grote hoeveelheden data te verwerken.

## Wat is MongoDB
MongoDB is een open source NoSQL database die in 2009 is ontwikkeld. Tegenwoordig zijn er veel andere NoSQL databases op de markt, zoals Cassandra en Dynamo. In MongoDB wordt elk record weergegeven als een document, en deze documenten worden opgeslagen in JSON formaat. De tabelstructuur, bekend bij wie met relationele databases heeft gewerkt, wordt een collectie genoemd, de rijstructuur een document en de kolomstructuur een veld.

***

## Installatie

### Stap 1: Controleer Docker
Zorg dat Docker Desktop geïnstalleerd en actief is voordat je begint. Je kan dit controleren met: `docker --version`

### Stap 2: Image Downloaden
Download de officiële MongoDB image via deze commando: `docker pull mongodb/mongodb-community-server:latest`

<img width="969" height="396" alt="image" src="https://github.com/user-attachments/assets/462a149f-62f2-49c9-81a8-55760b75ec30" />

### Stap 3: MongoDB Container Starten
Start een MongoDB container via deze commando: `docker run -d --name mongodb -p 27017:27017 -e MONGO_INITDB_ROOT_USERNAME=admin -e MONGO_INITDB_ROOT_PASSWORD=secret mongodb/mongodb-community-server:latest`

<img width="1455" height="140" alt="image" src="https://github.com/user-attachments/assets/4a2fecde-4eb9-410f-9e73-7ba24e6271eb" />

### Stap 4: Beheerssoftware installeren
Als beheerssoftware gebruiken we Mongo Express, een webgebaseerde interface voor MongoDB die je eenvoudig via Docker kan installeren. Zorg dat je MongoDB container al actief is, maak dan eerst een netwerk aan zodat beide containers met elkaar kunnen communiceren via deze commando

`docker network create mongo-netwerk`

Herstart MongoDB met de volgende twee commando's

1. `docker rm -f mongodb`
2. `docker run -d --name mongodb --network mongo-netwerk -p 27018:27017 -e MONGO_INITDB_ROOT_USERNAME=admin -e MONGO_INITDB_ROOT_PASSWORD=secret -v mongo-data:/data/db mongodb/mongodb-community-server:latest` 

Start Mongo Express met deze commando

`docker run -d --name mongo-express --network mongo-netwerk -p 8081:8081 -e ME_CONFIG_MONGODB_ADMINUSERNAME=admin -e ME_CONFIG_MONGODB_ADMINPASSWORD=secret -e ME_CONFIG_MONGODB_SERVER=mongodb mongo-express`

Open Mongo Express op localhost:8081. Gebruik `admin` als gebruikersnaam en `pass` voor wachtwoord.

<img width="828" height="94" alt="image" src="https://github.com/user-attachments/assets/6864f0bd-9350-4b9d-a44c-a7ac2c4962c0" />
<img width="780" height="55" alt="image" src="https://github.com/user-attachments/assets/7fa95b2f-f4dd-412a-bf72-961a3c40f938" />
<img width="516" height="78" alt="image" src="https://github.com/user-attachments/assets/f19865c6-f583-43fa-b88e-1977d71fee70" />
<img width="1463" height="116" alt="image" src="https://github.com/user-attachments/assets/211246b2-e9b3-42d8-934f-8523812a0d8e" />
<img width="1454" height="444" alt="image" src="https://github.com/user-attachments/assets/dd252687-3f7d-42f0-b356-133a53225332" />
<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/1310ce1e-8f60-4989-ae26-261d176c4efe" /

***

## Beheer

**Verbinden met de database**
Voordat je iets kan beheren moet je eerst verbinding maken met de MongoDB shell. Zo open je hem vanuit Docker:

`docker exec -it mongodb mongosh -u admin -p secret --authenticationDatabase admin`

<img width="900" height="600" alt="image" src="https://github.com/user-attachments/assets/71663f61-07f9-4e46-8e79-748d13f1a7c8" />

**Databases**
* `show dbs` Alle databases tonen
* `use <databasenaam>` Database aanmaken of selecteren
* `db.dropDatabase()` Huidige database verwijderen

<img width="378" height="170" alt="image" src="https://github.com/user-attachments/assets/d74dba69-d1fc-44bd-af6a-e3ea1203f928" />

***

**Collections**
* `show collections` Alle collecties tonen
* `db.createCollection("<naam_collection>")` Collectie aanmaken
* `db.<naam_collection>.drop()` Collectie verwijderen

<img width="515" height="251" alt="image" src="https://github.com/user-attachments/assets/81e2221c-1aef-40ab-93b4-8eae4db83253" />

***

**Documents**
* `db.<naam_collection>.insertOne({ naam: "<naam>", leeftijd: <leeftijd> })` Document toevoegen
* `db.<naam_collection>.find()` Alle documenten bekijken
* `db.<naam_collection.find({ naam: "<naam>" })`
* `db.<naam_collection>.updateOne({ naam: "<naam>" }, { $set: { leeftijd: <leeftijd> } })`
* `db.<naam_collection>.deleteOne({ naam: "<naam>" })`

<img width="833" height="298" alt="image" src="https://github.com/user-attachments/assets/5768e069-3daf-4f11-8ae9-29d5a6d713af" />
<img width="654" height="116" alt="image" src="https://github.com/user-attachments/assets/ef2a1dfc-989e-4a23-96d8-109ad3844c0e" />

## Back-up
Met **mongodump** maak je een back-up van je database. De back-up wordt opgeslagen als bestanden die je later kan terugzetten met **mongorestore**.



1. `docker exec mongodb mongodump -u admin -p secret --authenticationDatabase admin --out /data/backup` Back-up maken in de container
2. `docker cp mongodb:/data/backup ./backup` Back-up kopiëren naar je pc
3. `docker cp ./backup mongodb:/data/backup` Kopieer terug naar container
4. `docker exec mongodb mongorestore -u admin -p secret --authenticationDatabase admin /data/backup` Zet de back-up terug

<img width="1456" height="291" alt="image" src="https://github.com/user-attachments/assets/98e06835-961c-45b4-a888-e341a01e0f39" />

## Volume
Zonder een volume verlies je alle data wanneer je container verwijderd wordt. Een volume koppelt een map in de container aan je pc zodat de data bewaard blijft.

1. `docker run -d --name mongodb --network mongo-netwerk -p 27018:27017 -e MONGO_INITDB_ROOT_USERNAME=admin -e MONGO_INITDB_ROOT_PASSWORD=secret -v mongo-data:/data/db mongodb/mongodb-community-server:latest` Volume gebruiken bij opstarten
2. `docker volume ls` Alle volumes tonen
3. `docker volume inspect mongo-data` Details van het volume bekijken
4. `docker volume rm mongo-data` Volume verwijderen

<img width="881" height="600" alt="image" src="https://github.com/user-attachments/assets/b4aeb9b7-3987-411d-b584-a899900e5ddc" />


## Schaalbaarheid
Als je applicatie groeit kan je meerdere MongoDB instanties draaien met Docker Compose. Dit heet een **replica set**. Als een instantie uitvalt nemen de anderen het over.

Gebruik deze commando `docker compose up -d` om op te starten.

<img width="580" height="504" alt="image" src="https://github.com/user-attachments/assets/f05bb9ab-e9a2-40e9-bcc4-236dcb28d611" />

