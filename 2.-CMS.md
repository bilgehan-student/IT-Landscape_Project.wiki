# Wordpress
<img width="1200" height="500" alt="image" src="https://github.com/user-attachments/assets/2917cb60-1957-4dfa-8be4-c5df4551bdff" />

## Inleiding
WordPress is een gratis en open source contentmanagementsysteem (CMS) geschreven in PHP en gekoppeld aan een MySQL of MariaDB, met ondersteuning voor HTTPS.Dit betekent dat het een platform is waar allerlei soorten content bewerkt en gepubliceerd kunnen worden. Het systeem maakt gebruik van plugins en een sjabloonsysteem genaamd "thema's" binnen WordPress.

WordPress is een krachtig platform voor persoonlijke publicaties, ontworpen om de gebruikerservaring als online uitgever zo aantrekkelijk mogelijk te maken. Het biedt een gratis, standaard, snel en lichtgewicht publicatieplatform met aanpasbare instellingen en een kern die volledig kan worden aangepast aan individuele voorkeuren. Bovendien kan elke gebruiker thema's maken en gebruiken die aansluiten bij zijn of haar behoeften en programmeerkennis.

Omdat ik al vaker van WordPress had gehoord en ermee in aanraking was gekomen, besloot ik er een wiki over te schrijven op deze pagina.

## CMS Opstarten

**Stap 1: Docker Controleren**

Controleer eerst of Docker werkt met deze commando

`docker --version`

<img width="506" height="91" alt="image" src="https://github.com/user-attachments/assets/b814d582-3886-40fd-82cb-76e84b14a3e9" />

***

**Stap 2: Netwerk Aanmaken**

Maak een netwerk aan zodat WordPress en MySQL met elkaar kunnen communiceren met deze commando 

`docker network create wordpress-netwerk`

<img width="796" height="103" alt="image" src="https://github.com/user-attachments/assets/0c318cfe-6b2c-457b-9fe3-2e9dc415b0b6" />

***

**Stap 3: MySQL Container Aanmaken**

Start een MySQL container met de onderstaande commando.

`docker run -d --name wordpress-mysql --network wordpress-netwerk -e MYSQL_ROOT_PASSWORD=rootpassword -e MYSQL_DATABASE=wordpress -e MYSQL_USER=wordpress -e MYSQL_PASSWORD=wordpress -v mysql-data:/var/lib/mysql mysql:8`

<img width="1466" height="446" alt="image" src="https://github.com/user-attachments/assets/0196ac13-798c-4edc-b230-1ceba5882343" />


***

Stap 4: Wordpress in Browser

Gebruik deze link om wordpress te openen in uw browser.

`http://localhost:8080`

## CV Pagina

**Stap 1: Wordpress Installeren**

Na het opstarten van de container open je `http://localhost:8080` in je browser. Vul uw gegevens in en klik op install.

<img width="826" height="907" alt="image" src="https://github.com/user-attachments/assets/6bd2d886-e810-480b-8d10-860f0c8c995d" />

***

**Stap 2: Inloggen**

Na de installatie log je in via `http://localhost:8080/wp-admin`. Je ziet het WordPress dashboard.

<img width="1919" height="903" alt="image" src="https://github.com/user-attachments/assets/cda846d3-7859-4440-8fed-5c10f9ba089b" />

***

**Stap 3: Thema's en Plugins installeren**

Via de dashboard kunt u naar Thema's pagina om mooie thema's terug te vinden. Ik zelf heb de plugin Starter Templates geïnstalleerd.

<img width="321" height="175" alt="image" src="https://github.com/user-attachments/assets/9c93d051-7962-40bb-8b68-27a9ca2e7d4b" />
<img width="327" height="276" alt="image" src="https://github.com/user-attachments/assets/9fc4ea5d-5d44-4472-a088-15ac70b1ddc0" />
<img width="1900" height="902" alt="image" src="https://github.com/user-attachments/assets/4b3d5aff-e458-45fe-b390-9de37b07dcbb" />

**Stap 4: Template/Thema Kiezen & Aanpassen**

***

Blader door de beschikbare templates en kies er een die bij jou past. Pas het kleurenpalet en lettertype aan naar jouw voorkeur en klik op Continue om de template te importeren. Vanaf dat moment kan je alle tekst, afbeeldingen en secties vervangen door je eigen inhoud.

<img width="1919" height="834" alt="image" src="https://github.com/user-attachments/assets/82673f5d-1558-4cde-9982-2daccbe03b44" />
<img width="1910" height="720" alt="image" src="https://github.com/user-attachments/assets/a7cc33fe-084f-4630-bf7d-b728a0e31fad" />
<img width="1917" height="775" alt="image" src="https://github.com/user-attachments/assets/d642fbc3-13db-4076-8892-de1657c03518" />

## Eindresultaat

Hier is de eindresultaat van mijn CV.

<img width="1886" height="913" alt="image" src="https://github.com/user-attachments/assets/19050799-da0d-45d5-b195-5f4cd3bdd0bd" />
<img width="1916" height="785" alt="image" src="https://github.com/user-attachments/assets/fc00d6a2-2a57-4d6b-8b7c-853c2523e93b" />

