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
