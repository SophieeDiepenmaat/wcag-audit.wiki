# WCAG audit – GameShop Twente

## Welke website heb ik gekozen?

Voor deze opdracht onderzoek ik [GameShop Twente](https://gameshop-twente.nl/). Dit is een webshop voor onder andere games, consoles en verzamelartikelen. Ik heb de homepage gekozen om de toegankelijkheid te onderzoeken.

Het automatische gedeelte staat hieronder. De handmatige tests doe ik later zelf, zodat ik leer waar ik op moet letten bij een toegankelijke website.

## 1. Lighthouse Accessibility-test

Ik heb de resultaten van PageSpeed Insights voor desktop en mobiel bekeken. In dit verslag kijk ik alleen naar **Accessibility (Toegankelijkheid)**. Meldingen over laadsnelheid, SEO en andere categorieën vallen buiten deze audit.

- Geteste pagina: https://gameshop-twente.nl/
- Rapportdatum: **20 oktober 2026, 11:49:01 CEST**.
- Tool: Lighthouse **13.5.0** via PageSpeed Insights, met HeadlessChromium 153.0.8010.36.
- Mobiel: een nagebootste Moto G Power met langzame 4G.
- Desktop: desktopemulatie met aangepaste throttling.
- Beide tests gaan over de eerste keer laden van één pagina. Andere pagina's en het hele bestelproces zijn hiermee nog niet onderzocht.

[Bekijk het desktoprapport](https://pagespeed.web.dev/analysis/https-gameshop-twente-nl/zjflnlrd9h?form_factor=desktop&hl=nl) · [Bekijk het mobiele rapport](https://pagespeed.web.dev/analysis/https-gameshop-twente-nl/zjflnlrd9h?form_factor=mobile&hl=nl)

### Resultaten

| Accessibility | Desktop | Mobiel |
| --- | --- | --- |
| Score | **94/100** | **93/100** |
| Niet-geslaagde controles | 2 | 2 |
| Geslaagde controles | 30 | 27 |
| Niet van toepassing | 31 | 34 |
| Aanvullende handmatige controles | 10 | 10 |

Dit zijn hoge automatische scores, maar ze betekenen niet dat de website 94% of 93% toegankelijk is. Lighthouse berekent een gewogen score. De handmatige controles tellen daar niet in mee. Ook met een score van 100 kunnen er nog problemen zijn. [Uitleg van de Lighthouse-score](https://developer.chrome.com/docs/lighthouse/accessibility/scoring).

### Mijn screenshots

**Desktop**

![Aangeleverd PageSpeed-screenshot met Desktop geselecteerd en toegankelijkheidsscore 94 van 100](https://raw.githubusercontent.com/SophieeDiepenmaat/wcag-audit/main/docs/images/lighthouse-desktop.png)

**Mobiel**

![Aangeleverd PageSpeed-screenshot met Mobiel geselecteerd en toegankelijkheidsscore 93 van 100](https://raw.githubusercontent.com/SophieeDiepenmaat/wcag-audit/main/docs/images/lighthouse-mobiel.png)

De screenshots laten de scores zien. De details hieronder komen uit de uitgeklapte controles in hetzelfde PageSpeed-rapport. De tekst 'Geslaagde controles (12)' boven de score hoort bij Prestaties, niet bij Toegankelijkheid.

### Probleem 1: te weinig contrast tussen tekst en achtergrond

Lighthouse meldt op desktop en mobiel: **de contrastverhouding van achtergrond- en voorgrondkleuren is niet voldoende**.

Voorbeelden die in het rapport staan:

| Desktop | Mobiel |
| --- | --- |
| Releasedatums, bijvoorbeeld 'Release: 2026-11-05' en 'Release: 2026-10-23' | Releasedatums, bijvoorbeeld 'Release: 2026-11-05' en 'Release: 2026-10-23' |
| Voorraadtekst zoals 'Op voorraad' | Voorraadtekst zoals 'Op voorraad' |
| De tekst 'Alleen in de winkel' | De verzendtekst 'Op werkdagen vóór 16:00 besteld, vandaag verzonden!', inclusief het vetgedrukte deel |

Hierdoor kan informatie moeilijk leesbaar zijn voor mensen die slecht zien. Ook bij fel licht kan weinig contrast lastig zijn. Bij een product wil je bijvoorbeeld wel kunnen lezen wanneer het uitkomt en of het op voorraad is.

**Hoe zou dit verbeterd kunnen worden?** De tekstkleur of achtergrondkleur aanpassen en de combinatie opnieuw meten. Volgens [WCAG 2.2, criterium 1.4.3 Contrast (minimum), niveau AA](https://www.w3.org/TR/WCAG22/#contrast-minimum) moet gewone tekst minimaal 4,5:1 contrast hebben en grote tekst minimaal 3:1, met uitzonderingen zoals logo's en inactieve onderdelen. Grote tekst is vanaf 18 pt, of 14 pt vet. De precieze gemeten verhoudingen noteer ik hier niet, omdat die niet zichtbaar waren in de uitgelezen details.

*Ruimte voor extra bewijs: een screenshot van de uitgeklapte contrastmelding met een voorbeeld van het gemelde element.*

### Probleem 2: links hebben geen herkenbare naam

Lighthouse meldt op beide apparaten: **links hebben geen herkenbare naam**. Het rapport wijst onder andere bannerlinks en categorie- en merklinks aan.

- Op beide apparaten staan bijvoorbeeld links naar Nintendo, PlayStation, Xbox, Pokémon, Magic: The Gathering en Yu-Gi-Oh in de lijst.
- Op beide apparaten worden banners genoemd, onder andere voor Castlevania en Nintendo Switch Sports Resort.
- Op desktop worden daarnaast onder andere de bannerlinks voor Fire Emblem, Star Wars Galactic Racer en de inruilpagina genoemd.

Een link kan visueel duidelijk lijken door een afbeelding, terwijl een schermlezer geen bruikbare naam krijgt. Iemand die via een lijst met links navigeert, weet dan niet goed waar de link naartoe gaat.

**Hoe zou dit verbeterd kunnen worden?** Iedere link een duidelijke naam geven. Bij een afbeeldingslink kan passende alternatieve tekst de bestemming uitleggen, bijvoorbeeld 'Bekijk Nintendo-games'. Zichtbare linktekst kan ook helpen. Als dat niet past, kan een goed gekozen toegankelijk label nodig zijn. Dit sluit aan bij [WCAG 2.4.4 Linkdoel (in context)](https://www.w3.org/TR/WCAG22/#link-purpose-in-context) en [4.1.2 Naam, rol, waarde](https://www.w3.org/TR/WCAG22/#name-role-value). Of de namen daarna duidelijk worden voorgelezen, test ik later zelf.

*Ruimte voor extra bewijs: een screenshot van de uitgeklapte melding over links zonder naam.*

### Wat gaat volgens de automatische test al goed?

Desktop heeft 30 geslaagde toegankelijkheidscontroles en mobiel 27. Een paar opvallende controles die op **beide** apparaten slagen:

| Geslaagde controle | Waarom dit helpt / wat ik nog zelf moet beoordelen |
| --- | --- |
| Knoppen hebben een toegankelijke naam | Een schermlezer kan de naam van een knop doorgeven. Of de naam duidelijk is en de knop goed werkt, moet ik nog testen. |
| Formulierelementen hebben bijbehorende labels | Labels helpen om invoervelden te herkennen. De begrijpelijkheid en foutmeldingen moet ik nog bekijken. |
| Afbeeldingen hebben alt-kenmerken | Er is een tekstalternatief aanwezig volgens de controle. Dat zegt nog niet of iedere omschrijving passend is. |
| De pagina heeft een title en een geldig lang-kenmerk | Dit helpt bij het herkennen van de pagina en het kiezen van een uitspraaktaal. |
| De kopvolgorde slaagt en er is een hoofdoriëntatiepunt | Dit geeft een basis voor navigeren met hulptechnologie. De inhoud en indeling van koppen en landmarks beoordeel ik later zelf. |
| Inzoomen wordt niet geblokkeerd door de geteste viewportinstellingen | Gebruikers kunnen vergroten. Of alles daarna leesbaar en bedienbaar blijft, moet nog getest worden. |
| Tikdoelen zijn groot genoeg en hebben voldoende ruimte volgens de controle | Dit helpt bij het aantikken van onderdelen. Het gebruik in de praktijk is nog niet handmatig getest. |
| Er zijn geen tabindex-waarden groter dan 0 | De automatische test vindt geen positieve tabindex. Dit bewijst nog niet dat de hele tabvolgorde logisch is. |

Dat afbeeldingen slagen voor alt-kenmerken en sommige links toch geen naam hebben, kan tegelijk voorkomen. Een aanwezige alt kan bijvoorbeeld leeg zijn. De link moet zelf een bruikbare naam krijgen.

### Wat neem ik hiervan mee?

Op desktop en mobiel komen dezelfde twee soorten problemen terug: tekstcontrast en links zonder herkenbare naam. De voorbeelden verschillen per weergave. Alleen uit het verschil tussen 94 en 93 kan ik niet afleiden welk specifiek element dat ene punt veroorzaakt.

Voor mijn eigen website neem ik mee dat ik ook kleine teksten, voorraadmeldingen en links met alleen een afbeelding moet controleren. Een pagina kan er duidelijk uitzien, maar voor iemand met slecht zicht of een schermlezer toch lastig zijn.

## 2. Handmatige tests – nog uitvoeren

Deze onderdelen zijn **nog niet uitgevoerd**. Er staan daarom nog geen bevindingen of conclusies bij. Ik voer ze later zelf uit.

| Test | Status | Mijn bevindingen en bewijs |
| --- | --- | --- |
| Toetsenbord: bereikbaarheid, zichtbare focus, tabvolgorde en nergens vastlopen | Nog uitvoeren | Later invullen |
| Schermlezer: namen van links, knoppen, afbeeldingen en invoervelden | Nog uitvoeren | Later invullen |
| Interactieve elementen: doel, toestand en bediening van menu's en andere onderdelen | Nog uitvoeren | Later invullen |
| Koppen en landmarks: logische indeling en navigatie | Nog uitvoeren | Later invullen |

Lighthouse noemt daarnaast tien punten om handmatig te controleren. Daaronder vallen bijvoorbeeld focus bij nieuwe inhoud, de volgorde van inhoud en het verbergen van inhoud buiten beeld voor hulptechnologie. Die meldingen zijn geen afgeronde tests.

## Bronnen

- [Opdracht WCAG audit](https://github.com/fdnd-task/wcag-audit/wiki)
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/)
- [The A11Y Project](https://www.a11yproject.com/)
- [The A11Y Project checklist](https://www.a11yproject.com/checklist/)
- [Uitleg van de Lighthouse-score](https://developer.chrome.com/docs/lighthouse/accessibility/scoring)
