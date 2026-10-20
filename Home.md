# WCAG audit – GameShop Twente

Voor deze opdracht heb ik de homepage van [GameShop Twente](https://gameshop-twente.nl/) getest. Dit is een webshop voor games, consoles en verzamelartikelen. Met deze audit onderzoek ik welke onderdelen goed gaan en waar de toegankelijkheid verbeterd kan worden.

## 1. Lighthouse Accessibility-test

Ik heb met Lighthouse een toegankelijkheidstest gedaan. De desktopversie heeft een score van **94** en de mobiele versie een score van **93**. Dit zijn goede scores, maar ze geven nog geen volledig beeld van de toegankelijkheid van de website. Daarvoor zijn ook handmatige tests nodig. Deze werk ik uit bij punt 2.

Hieronder staan de resultaten van de Lighthouse-test.

[Bekijk het Lighthouse-rapport](https://pagespeed.web.dev/analysis/https-gameshop-twente-nl/zjflnlrd9h?form_factor=desktop&hl=nl).

### Desktop

![Lighthouse Accessibility-score van 94 op desktop](https://raw.githubusercontent.com/SophieeDiepenmaat/wcag-audit/main/docs/images/lighthouse-desktop.png)

### Mobiel

![Lighthouse Accessibility-score van 93 op mobiel](https://raw.githubusercontent.com/SophieeDiepenmaat/wcag-audit/main/docs/images/lighthouse-mobiel.png)

### Contrast

Uit de test blijkt dat sommige teksten te weinig contrast hebben met de achtergrond. Dit komt bijvoorbeeld voor bij releasedatums en de tekst 'Op voorraad'. Op mobiel wordt ook de verzendtekst bovenaan de website genoemd. Hierdoor kunnen mensen die slecht zien deze informatie moeilijker lezen.

Dit kan in de CSS worden verbeterd door de tekst donkerder te maken of de achtergrondkleur aan te passen. Een voorbeeld voor een releasedatum is:


```css
.release-date {
  color: #333;
  background-color: #fff;
}
```

Na het aanpassen moet het contrast opnieuw worden gecontroleerd.

![Lighthouse-melding over te weinig contrast bij releasedatums](https://raw.githubusercontent.com/SophieeDiepenmaat/wcag-audit/main/docs/images/lighthouse-contrast.jpg)

### Links zonder herkenbare naam

Ook hebben sommige links geen herkenbare naam. Dit gaat onder andere om banners en links naar categorieën zoals Nintendo en PlayStation. Voor iemand die een schermlezer gebruikt, kan daardoor onduidelijk zijn waar de link naartoe gaat.

Dit kan in de HTML worden opgelost door duidelijke linktekst toe te voegen. Als de link alleen een afbeelding bevat, kan een passende alt-tekst de bestemming beschrijven. Bijvoorbeeld:


```html
<a href="/nintendo">
  <img src="nintendo.jpg" alt="Bekijk Nintendo-games">
</a>
```

![Lighthouse-melding over links zonder herkenbare naam](https://raw.githubusercontent.com/SophieeDiepenmaat/wcag-audit/main/docs/images/lighthouse-links.jpg)

### Goede uitkomsten (Passed audits)

Bij de geslaagde controles vallen mij de volgende onderdelen op:

- **Knoppen hebben een toegankelijke naam.** Hierdoor kan een schermlezer doorgeven om welke knop het gaat.
- **Formuliervelden hebben labels.** Dit helpt gebruikers te begrijpen welke informatie ze moeten invullen.
- **Afbeeldingen hebben alt-attributen.** Hiermee kan een afbeelding een tekstalternatief krijgen. Of de teksten ook duidelijk zijn, moet ik nog zelf beoordelen.

![Een aantal geslaagde toegankelijkheidscontroles in Lighthouse](https://raw.githubusercontent.com/SophieeDiepenmaat/wcag-audit/main/docs/images/lighthouse-passed.jpg)

## 2. Handmatige tests
