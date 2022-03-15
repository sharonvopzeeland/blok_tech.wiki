# 🦾 Build Tools
In vorige projecten waarbij ik HTML/CSS/JS schreef, had ik vaak lange en onoverzichtelijke css-bestanden. Bij dit project leerden we over build tools. Een voorbeeld van een build tool is een bundler. Een bundler zorgt ervoor dat meerdere bestanden 1 bestand wordt, hierdoor heb je dus meerdere bestanden met minder code. Dat vind ik super fijn werken en krijg ik rust van in mijn hoofd dus heb ik besloten om **gulp** te gaan gebruiken! Ik had hier nog geen ervaring mee maar ik heb hulp gehad van docent Robert en medestudent Bram Tersteeg. Samen zijn we eruit gekomen!

### Het begin
Je begint natuurlijk met het installeren van een aantal packages. Ik heb gulp, gulp-concat, gulp-cleancss en gulp-nodemon geïnstalleerd. Dit in een gulpfile.js bestand.

![Schermafbeelding 2022-03-14 om 7 54 33 PM](https://user-images.githubusercontent.com/94179710/158241407-c94beb80-1d54-415c-889c-3e9f063ae85c.png)

Ik zal wat meer uitleg geven over wat de packages doen. Want ik heb niet alleen gulp geïnstalleerd maar ook packages om mijn uiteindelijke css-bestand niet te groot te maken maar klein houdt.

**gulp:** de basis om te beginnen, hier kan je de `gulp.task` code schrijven

**gulp-concat & gulp-cleancss:** deze packages maken uiteindelijk de 'minified' css-bestand zoals dat heet. Samen met Bram heb ik dit geïnstalleerd en dat ging verbazingwekkend makkelijk. Misschien omdat Robert al had geholpen met een goede code from scratch op te zetten. Wat er gebeurt is dat al mijn .css bestanden gemerged worden tot 1 bestand en alles wordt achter elkaar neergezet. Dat scheelt dus super veel regels code! Daardoor wordt de render tijd sneller.

**gulp-nodemon:** dit werkte helaas niet maar eigenlijk zou ik met nodemon ook gulp.task moeten laten werken. Als ik mijn css bestanden opsloeg, 'restarte' mijn pagina's wel gelijk. Maar met de code `gulp` en cmd + R in de browser was het ook geen probleem en werkte dit ook.

### Probleem met Heroku
Toen ik mijn server live ging zetten op Heroku kwam ik achter een error.. Hij kon mijn gulp-nodemon packages niet vinden terwijl deze gewoon bij mij dependencies stond. Robert heeft een aantal mogelijke oplossingen geprobeerd maar kwam er moeilijk uit. Uiteindelijk is het wel gelukt! Alleen wel met code stukjes die ik niet goed begrijp, maar het werkt :)
