# 👋 Amy helpen met haar vindbaarheid op Google

### 🚀 Inleiding
In dit document zullen we de stappen bespreken die we hebben genomen om de vindbaarheid van Amy's website op Google te verbeteren. Amy benaderde ons met de vraag of we haar konden helpen om haar website hoger te laten scoren in de zoekresultaten, en we hebben deze uitdaging met enthousiasme aangepakt. Hieronder volgt een gedetailleerde analyse van de prestaties van haar website en het verbeteringsplan dat we hebben opgesteld.

## Analyse van Amy's Websiteprestaties

Tijdens het eerste gesprek bracht Amy de vraag naar voren of wij haar vindbaarheid op Google konden verbeteren, omdat zij nu niet vindbaar was. Deze uitdaging pakten we met enthousiasme op, en we zijn vastbesloten haar hierbij te ondersteunen. Om te begrijpen waarom haar website momenteel niet goed presteert, hebben we een inspectie uitgevoerd van haar huidige website. De resultaten waren teleurstellend: Amy's website scoorde laag op alle belangrijke aspecten, met een performance score van 71, toegankelijkheid 86 en SEO slechts 75.

**Website Analyse van Pagespeed Insights**

<img width="800" src="https://github.com/rosahoffer/RQST/assets/112861375/3a320732-b086-489d-8721-d4e73095cf21">

Bij het analyseren van haar SEO ontdekten we dat haar website ontbrak aan essentiële META tags. Het toevoegen van deze tags is cruciaal omdat ze de zichtbaarheid op zoekmachines verbeteren, de gebruikerservaring optimaliseren, helpen bij responsief ontwerp en de inhoud optimaliseren voor sociale media. Bovendien ontbraken ALT attributen bij haar afbeeldingen, wat een negatieve invloed heeft op zowel de toegankelijkheid als de SEO van haar website.

Daarnaast merkten we op dat haar pagina is geblokkeerd voor indexering, waardoor zoekmachines zoals Google niet in staat zijn de pagina op te nemen in hun zoekresultaten. Dit kan verschillende redenen hebben, variërend van privacybescherming tot technische fouten in de websiteconfiguratie.

## Verbeteringsplan

<img width="800" alt="Schermafbeelding 2024-03-29 om 13 45 41" src="https://github.com/rosahoffer/RQST/assets/112861375/e9693ea7-10a3-4fb4-978c-9d80a7434cfa">

Na de analyse hebben we een gedetailleerd verbeteringsplan opgesteld om Amy's website te optimaliseren voor een betere vindbaarheid op Google. Gelukkig hebben we al ervaring met het oplossen van dergelijke problemen, aangezien onze eigen website goed scoort op alle genoemde aspecten. Dit hebben we ook aan Amy laten zien; ze was onder de indruk van de resultaten die we behaalden en begreep daardoor beter wat we bedoelden. Door onze eigen successen te tonen, kreeg Amy meer vertrouwen in onze capaciteiten. 

Hier zijn enkele belangrijke stappen die we hebben genomen:

### 1. Het gebruiken van het framework Nuxt 3
Het gebruik van Nuxt 3 kan om verschillende redenen goed zijn voor SEO (Search Engine Optimization). Nuxt.js is een framework gebaseerd op Vue.js dat speciaal ontworpen is voor server-side rendering (SSR) en statische sitegeneratie (SSG).

- SSR betekent dat de HTML van de pagina op de server wordt gegenereerd en naar de browser wordt gestuurd. Dit zorgt ervoor dat zoekmachines de volledige inhoud van de pagina kunnen indexeren, omdat de inhoud al aanwezig is in de HTML bij het laden van de pagina. Dit is vooral belangrijk omdat sommige zoekmachines moeite hebben met het correct indexeren van dynamisch geladen inhoud.

- Nuxt 3 optimaliseert de laadtijden van je website door gebruik te maken van technieken zoals code splitting en lazy loading. Snellere laadtijden verbeteren de gebruikerservaring en worden door zoekmachines zoals Google beloond met een hogere ranking.

- Nuxt 3 ondersteunt het genereren van volledig statische websites. Statische sites worden vaak sneller geladen en zijn eenvoudiger te hosten, wat kan bijdragen aan een betere gebruikerservaring en SEO-prestaties.

- Nuxt 3 helpt bij het optimaliseren van je site voor mobiele apparaten. Aangezien zoekmachines zoals Google mobile-first indexering gebruiken, is het hebben van een mobiele-vriendelijke site essentieel voor goede SEO-prestaties.

### 2. Het gebruik van meta tags
Meta tags helpen zoekmachines om de inhoud en het onderwerp van een webpagina beter te begrijpen, wat kan leiden tot een hogere ranking in zoekresultaten. De volgende meta tags hebben we toegepast voor de website van Amy:

```
      <meta name="description" content="Ontdek de kracht van lymfedrainage en sportmassage voor optimaal herstel bij Massagepraktijk Amy de Wit. Laat mij 
      je begeleiden op een reis van herstel en vernieuwing in Hem.">
      <meta name="keywords" content="lymfedrainage, sportmassage, voetreflex, Amy de Wit, massage, massagepraktijk">

      <!-- Facebook-pagina -->
      <meta property="og:url" content="https://www.facebook.com/p/Massagepraktijk-Amy-de-Wit-100068390764954/?locale=nl_NL" />
      <meta property="og:type" content="website" />
      <meta property="og:title" content="Massagepraktijk Amy de Wit" />
      <meta property="og:description" content="Massagepraktijk Amy de Wit biedt lymfedrainage, sportmassage en meer voor optimaal herstel en 
      vernieuwing." />
      <meta property="og:image" content="https://www.amydewit.nl/_nuxt/sportmassage-3.D4JtxzRM.avif" />

      <!-- Adres -->
      <meta name="address" content="Elbaweg 30, 1607 HEM, Nederland" />
      
      <!-- Openingstijden -->
      <meta property="openingHours" content="Dinsdag 09:00-14:00 en 19:30-21:00; Woensdag 10:45-14:00 en 19:30-21:00; Donderdag 09:00-14:00" />
```

- Open graph tags: zijn speciaal ontworpen voor sociale media platforms zoals Facebook. Deze tags zorgen ervoor dat wanneer jouw pagina wordt gedeeld op sociale media, er een aantrekkelijke en informatieve preview wordt weergegeven. Dit kan leiden tot meer klikken en een betere betrokkenheid.

- Adres tags: kan helpen bij lokale SEO door zoekmachines te voorzien van de exacte locatie van je bedrijf. Dit is vooral belangrijk voor lokale zoekopdrachten waarbij gebruikers op zoek zijn naar diensten in hun directe omgeving.

- Openingstijden tags: kan bijdragen aan lokale SEO door gebruikers en zoekmachines te informeren over de openingstijden van je bedrijf. Dit kan helpen bij het verbeteren van de zichtbaarheid van je bedrijf in lokale zoekresultaten.

### 3. Het maken van een sitemap
Een sitemap is een bestand dat de volledige structuur van een website beschrijft, inclusief de URL's van alle pagina's en belangrijke metadata zoals de laatste wijzigingsdatum, de frequentie van wijzigingen en de prioriteit van de pagina's. Sitemaps zijn meestal in XML-formaat en zijn bedoeld om zoekmachines te helpen bij het efficiënt crawlen en indexeren van de inhoud van een website.

Crawlen is het proces waarbij zoekmachines zoals Google, Bing, en andere, gebruik maken van geautomatiseerde programma's (ook wel bekend als spiders, bots, of crawlers) om het web te verkennen en informatie van websites te verzamelen. Crawlen is de eerste stap in het indexeringsproces. Zonder crawlen kan een pagina niet worden geïndexeerd, wat betekent dat deze niet in de zoekresultaten zal verschijnen. Indexeren is het proces waarbij zoekmachines de informatie die ze hebben verzameld tijdens het crawlen van webpagina's, organiseren en opslaan in een database. Dit stelt de zoekmachines in staat om snel en efficiënt relevante zoekresultaten aan gebruikers te presenteren wanneer zij zoekopdrachten uitvoeren.

Om een sitemap aan te maken in Nuxt 3 hebben we de volgende command uitgevoerd om het toe te voegen aan de modules:
```
npm install @nuxtjs/sitemap --save-dev
```

Om bepaalde pagina's uit te sluiten van de sitemap hebben we de volgende code toegevoegd aan nuxt.config.ts bestand:
```
sitemap: {
        exclude: [
            '/404',
            '/algemene-voorwaarden',
            '/succes-page-form',
        ],
```

De resultaten van de sitemap zijn als volgt: 
![image](https://github.com/studioRQST/amy-de-wit/assets/96306220/6fa8fa57-b194-4e2c-bb73-e1c31df0f8b1)

### 4. Resultaten
Als we de website van Amy testen via PageSpeed Insights is de score voor mobile en desktop als volgt:<br>
![image](https://github.com/studioRQST/amy-de-wit/assets/96306220/0c553d06-ef3c-4597-ad90-48cf6e40b97a)

Op Google zelf is de website van Amy ook te vinden als je zoekt op massage Amy de Wit:<br>
![image](https://github.com/studioRQST/amy-de-wit/assets/96306220/c870ccda-286e-446c-bb23-e4f659b25a5e)

## 🏁 Conclusie

Door het implementeren van deze verbeteringen zijn we erin geslaagd om de vindbaarheid van Amy's website op Google aanzienlijk te verbeteren. We blijven echter werken aan verdere optimalisaties om haar positie in de zoekresultaten te versterken.
