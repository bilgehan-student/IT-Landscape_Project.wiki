# **DOCKER**
<img width="1929" height="300" alt="image" src="https://github.com/user-attachments/assets/cc6ddfef-db62-426c-b702-3842160fcdf3" />


## **Inleiding**
Softwareontwikkeling heeft een lange weg afgelegd sinds de tijd van "maar het werkt wel op mijn machine!". Dit is grotendeels te danken aan containerisatie. Containerisatie maakt het mogelijk dat een applicatie naadloos lokaal en op meerdere cloudservers draait, waardoor migratie en schaalbaarheid naar behoefte mogelijk zijn via geïsoleerde, consistente omgevingen. Docker is een open-source en standaard softwareplatform dat ontwikkelaars helpt om snel applicaties te bouwen, te testen en te implementeren met behulp van een gecontaineriseerde architectuur. Docker, dat in 2013 opdook als een vrijwel onbekende en zeer technische open-source technologie, is nu uitgegroeid tot een officieel ondersteunde standaard besturingsomgeving voor veel bedrijfsproducten.

## **Wat is Docker?**
Docker is, simpel gezegd, een open-source 'container'-technologie. Het biedt virtualisatie door middel van honderden, of zelfs duizenden, geïsoleerde en onafhankelijke containers die op hetzelfde besturingssysteem draaien. Het maakt de installatie, het testen, de werking en de implementatie van webapplicaties eenvoudig, terwijl de serverkosten aanzienlijk worden verlaagd. Docker werd voor het eerst geïntroduceerd door de visionaire software-engineer Solomon Hykes, die het concept presenteerde op PyCon 2013. Hykes en een toegewijd team wilden de uitdagingen van het implementeren van applicaties op servers aanpakken, een taak die doorgaans gepaard gaat met resource-intensieve, arbeidsintensieve en foutgevoelige processen. Docker is ontworpen om de gehele applicatielevenscyclus te vereenvoudigen en te optimaliseren.

<img width="648" height="452" alt="image" src="https://github.com/user-attachments/assets/8767e6ab-5156-4253-b494-1993d4808375" />

***

## **Installatie**

### **Stap 1**
Ga naar docker.com en klik op "Docker Desktop downloaden". Docker Desktop bevat alles wat je nodig hebt: de Docker-engine, CLI-tools en een visueel dashboard.

<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/eda67281-aea1-4dde-aedf-477f222d91ac" />



### **Stap 2**
Voer het installatieprogramma uit. Gebruik WSL 2 in plaats van Hyper-V. WSL 2 biedt betere prestaties op Windows. Kies "All-users installation" als Docker beschikbaar moet zijn voor iedereen op de computer.

<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/66b39f73-5587-469b-9dd1-2d6929b83f89" />




### **Stap 3**
Het installatieprogramma installeert bestanden/componenten en maakt de docker-gebruikersgroep aan. Dit duurt doorgaans 1 tot 3 minuten.

<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/a2e04197-4b35-4ad6-ba6e-53fe064215ed" />




### **Stap 4**
Zodra "Installation succeeded" verschijnt, klik op "Close". Het is mogelijk dat er gevraagd wordt om uw computer opnieuw op te starten. Doe dit indien gevraagd.

<img width="600" height="600" alt="image" src="https://github.com/user-attachments/assets/8a637e09-9b07-4652-92c9-edc110d798bb" />




### **Stap 5**
Docker Desktop wordt gestart en vraagt ​​u om in te loggen. U kunt inloggen met Google, GitHub of een Docker-account. Klik op "Skip" als u alleen lokaal wilt experimenteren.

<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/80aa659b-0995-4a85-b9c5-63c85750d4ea" />




### **Stap 6**
Open PowerShell of Command Prompt en voer deze twee commando's uit om te controleren of Docker werkt:

`docker --version`

`docker run hello-world`

Het tweede commando downloadt een test image en toont een bevestigingsbericht. Als je dat ziet, is Docker klaar voor gebruik.

<img width="750" height="600" alt="image" src="https://github.com/user-attachments/assets/64ab257b-43b7-49f2-8564-28d6eaafee69" />

***

## **Container**
Een container is de naam die wordt gegeven aan elk van de processen die geïsoleerd binnen de Linux kernel draaien door de **Docker daemon** (het Docker equivalent van een hypervisor, waar alle taken voor CPU- en RAM-beheer worden afgehandeld). Als we Docker vergelijken met een hypervisor, dan komt elk besturingssysteem (virtuele server) dat momenteel op de fysieke server draait overeen met een container in Docker.


## **Image**
Containers bestaan ​​uit lagen van images. Een Docker image is het imagebestand van de applicaties of besturingssystemen die in de containers worden geïnstalleerd en uitgevoerd. Er is echter een cruciaal detail. Er is een bestand dat de inhoud en definities van de images binnen de container bevat. Dit bestand heet een **Dockerfile**, het registreert de images in de containers. Het is belangrijk dat elke image in dit Dockerfile wordt gedefinieerd.

<img width="414" height="216" alt="image" src="https://github.com/user-attachments/assets/2863f14e-b1ab-4812-aad9-3f6b4a67e243" />

* `FROM node:18-alpine` Start van Node.js 18 op Alpine Linux, een kleine, lichte basis-image.

* `WORKDIR /app` Stel de werkmap in op /app. Alle volgende commando's worden vanuit hier uitgevoerd.

* `COPY . .` Kopieer alle bestanden van je pc naar /app in de container.

* `RUN yarn install --production` Installeer alleen de productie-packages (geen dev-dependencies) om de image klein te houden.

* `CMD ["node", "src/index.js"]` Start de app via Node.js wanneer de container opstart.


## **Docker Compose**
Docker Compose wordt gebruikt om meerdere Docker-containers binnen een project te beheren. Gebruikers kunnen hun containers definiëren in een Compose-bestand en ze allemaal tegelijk starten, stoppen of herstarten. Dit maakt het beheren en testen van de componenten van een project eenvoudig. Docker Compose biedt gemak wanneer een applicatie uit meerdere containers bestaat. U kunt bijvoorbeeld de webserver, database en andere componenten van een webapplicatie in verschillende containers draaien en deze containers gezamenlijk beheren.

<img width="595" height="676" alt="image" src="https://github.com/user-attachments/assets/6f6ebaee-72ed-4bdf-964d-37ce619ef0dc" />

* `app: image + command` Start de Node.js app in developer-modus met yarn run dev.

* `ports: 3000:3000` Poort 3000 van je pc is verbonden met poort 3000 in de container. Open localhost:3000 in je browser.

* `volumes: ./:/app` Je lokale code is live gekoppeld aan de container. Wijzigingen zijn meteen zichtbaar zonder herbouwen.

* `environment (app)` Geeft de database-inloggegevens mee aan de app zodat hij verbinding kan maken met MySQL.

* `mysql: image + volumes` Start een MySQL 8.0 database. Het volume todo-mysql-data bewaart de data ook na een herstart.

* `environment (mysql)` Stelt het root-wachtwoord en de databasenaam in bij het eerste opstarten van MySQL.

***

## **Basiscommando's**

**Container**
* `docker ps -a` Toon alle containers, ook de gestopte.
* `docker stop <containernaam>` Stop de container.
* `docker rm -f <containernaam>` Stop en verwijder de container in één commando.
* `docker logs -f <containernaam>` Volg de logs van de container live mee. Druk Ctrl+C om te stoppen.
* `docker exec -it <containernaam> sh` Open een interactieve shell in de container.

**Image**
* `docker run -d -p 80:80 <imagenaam>` Start een nieuwe container van een image.
* `docker images` Toon alle lokale images.
* `docker pull <imagenaam>` Download de nieuwste versie van een image van Docker Hub.
* `docker rmi <imagenaam>` Verwijder een image lokaal. Zorg dat de container eerst verwijderd is.

**Docker Compose**
* `docker compose up -d` Start alle services uit je docker-compose.yml op de achtergrond.
* `docker compose down` Stop en verwijder alle Compose containers.

***

## **Docker Voordelen**
De containerisatiediensten van Docker bieden diverse extra voordelen ten opzichte van de traditionele methode waarbij software rechtstreeks naar een server wordt geupload.

* **Consistentie**: Door applicaties en hun afhankelijkheden in containers op te nemen, kan consistent runtimegedrag en prestatie worden gegarandeerd.
* **Isolatie en beveiliging**: Containers bieden procesisolatie, wat de beveiliging verbetert voor elke applicatie die op een server draait.
* **Vereenvoudigd beheer**: De intuïtieve interface van Docker en de uitgebreide set tools en commando's vereenvoudigen het beheer van containers, waardoor het gemakkelijk is om applicaties te monitoren, bij te werken en te schalen.
* **Efficiënt gebruik van resources**: Een server kan worden toegewezen aan één enkele Docker-container. Als de container echter niet alle resources van de server nodig heeft, kan die server ook worden gebruikt om extra containers te draaien, waardoor de hardware optimaal wordt benut.
* **Snelle implementatie**: Containers kunnen eenvoudig worden gestopt en gestart, met snelle opstarttijden en efficiënt resourcegebruik. Dit maakt eenvoudige updates van de runtimecode en effectieve taakverdeling mogelijk.

## **Docker VS Virtuele Machine**
Docker is een open-source virtualisatietechnologie. De manier waarop het virtualisatie uitvoert, verschilt echter enigszins van die van klassieke virtuele machines (hypervisor, VMware). Dit komt doordat het de hypervisorlaag mist die in virtuele machines aanwezig is en bestaat uit volledig onafhankelijke en geïsoleerde processen, containers genaamd. Honderden of duizenden Docker containers kunnen op één besturingssysteem draaien waarop Docker is gehost. Omdat deze containers systeembestanden delen, is hun resource verbruik zeer laag, wat resulteert in lagere kosten.

<img width="850" height="524" alt="image" src="https://github.com/user-attachments/assets/2a505b60-dfff-469f-aea9-a1f5d8f01a1e" />
