# CI/CD

<img width="1200" height="627" alt="image" src="https://github.com/user-attachments/assets/dcc4e239-e727-4b0d-ac87-20f15be11621" />

## Inleiding
CI/CD is een fundamenteel concept in softwareontwikkeling dat tot doel heeft het softwareontwikkelingsproces te stroomlijnen en te versnellen. CI/CD omvat een reeks werkwijzen en principes die worden gebruikt om de processen van compileren, testen, verifiëren en implementeren van applicaties te automatiseren. Het bevordert de samenwerking tussen teamleden, waardoor een ordelijke integratie, conflictdetectie en probleemoplossing mogelijk worden. Zowel CI als CD spelen een cruciale rol in softwareontwikkeling.

## Continuous Integration (CI)

Continuous Integration identificeert integratieproblemen en conflicten vroeg in het ontwikkelingsproces om ervoor te zorgen dat de codebase stabiel en functioneel blijft. CI omvat het automatiseren van buildprocessen en het uitvoeren van tests wanneer het ontwikkelteam het versiebeheersysteem (bijv. Git) wijzigt.

## Continuous Delivery/Deployment (CD)

Continuous Delivery/Deployment maakt de snelle en succesvolle implementatie van software in productieomgevingen mogelijk. Het omvat het testen, voorbereiden en implementeren van door CI gegenereerde code. CD automatiseert taken zoals het maken van containerimages, het implementeren op cloudplatformen, het uitvoeren van geautomatiseerde tests en het beheren van infrastructuur als code.

## Voordelen van CI/CD

* **Sneller**: Geen manueel builden en pushen meer.
* **Betrouwbaarder**: Elke push wordt automatisch gecontroleerd.
* **Consistenter**: Altijd dezelfde buildstappen, geen menselijke fouten.
* **Efficiënter**: Meer tijd voor development, minder tijd voor deployment.

## Opzetten CI/CD Pipeline

**Stap 1: Repository Aanmaken**

Ik heb een nieuwe publieke repository aangemaakt op GitHub met de naam `getting-started-app` en gecloned op Github Desktop.

<img width="1193" height="840" alt="image" src="https://github.com/user-attachments/assets/25c084fa-c845-434a-987f-9a523693e416" />

***

**Stap 2: App Dowloaden en Pushen**

Ik heb de Docker getting-started app gedownload. Daarna heb ik bestanden gekopieerd naar de lokale repo map en via GitHub Desktop gepusht naar mijn eigen repository.

<img width="1052" height="494" alt="image" src="https://github.com/user-attachments/assets/e6844d6a-52b1-434e-b193-b019aca669f5" />

***

**Stap 3: Dockerfile Aanmaken**

In de root van de repository heb ik een Dockerfile aangemaakt

<img width="403" height="181" alt="image" src="https://github.com/user-attachments/assets/95bc3f1a-36c5-4095-89b1-173023cc315c" />

***

**Stap 4: GitHub Action Workflow Aanmaken**

Ik heb de map .github/workflows/ aangemaakt en daarin het bestand docker-publish.yml.

<img width="838" height="802" alt="image" src="https://github.com/user-attachments/assets/d1a15b8d-588b-4748-960d-1ff6937d780b" />

***

**Stap 5: Eerste Run Mislukt**

Bij de eerste push was er nog geen Dockerfile aanwezig in de repository. De Action gaf de volgende foutmelding.

<img width="1406" height="248" alt="image" src="https://github.com/user-attachments/assets/28bad081-cbab-4d91-8a96-b580b8c892b9" />

***

**Stap 6: Dockerfile Toegevoegd**

Na het toevoegen van de Dockerfile en opnieuw pushen via GitHub Desktop, heeft de Action succesvol gedraaid.

<img width="1445" height="268" alt="image" src="https://github.com/user-attachments/assets/47137de6-ad01-4a37-b4bf-b0012e4511fc" />

***

**Stap 7: Image Gepubliceerd op GitHub Packages**

Na de succesvolle run is de Docker image automatisch gepubliceerd op GitHub Packages en beschikbaar via

`ghcr.io/bilgehan-student/getting-started-app:latest`

<img width="1689" height="503" alt="image" src="https://github.com/user-attachments/assets/6aba266b-86ad-4047-a06c-f170af0b9638" />
