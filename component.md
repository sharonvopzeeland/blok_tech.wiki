# 🔐 Component
## Progressive Enhancement
Als Progressive Enhancement heb ik voor een aantal kleine dingen en een wat grotere gekozen. Ik progressive enhance een klein beetje met mijn gulp file en voor mijn api heb ik ook een kleins stukje enhanced om mijn formulier gewoon te laten werken als JS uit staat. Mijn grotere deel voor mijn PE is dat ik en kan scrollen door een lijst (CSS) als JS uit staat en op knoppen kan klikken als JS aan staat.

### Gulp 
Gulp is een bundler en bundelt bestanden tot 1 bestand. Dat heb ik gedaan voor zowel mijn CSS bestanden als JS bestanden. Ik gebruikte daarnaast nog een cleanCSS package en autoprefixer die voor een klein beetje progressive enhancement zorgen. 

CleanCSS is een minfier. Als alle CSS bestanden gebundled zijn in de `style.min.css` bestand, gaat cleanCSS erover en zet alles achterelkaar. Dan heb je inplaats van 3000 regels code, 1 hele lange. Hierdoor is de render tijd sneller en gebruiksvriendelijker. De pagina zal sneller laden.

Autoprefixer is een package die automatisch regels code toevoegd als `-webkit-box-sizing: border box;`. Dit doet autoprefixer voor meerdere verschillende browsers en versies van die broswers. Daardoor is mijn site veel toegankelijker en draagt dit ook bij aan een stukje progressive enhancement

De gehele gulp code:

```javascript
const gulp = require('gulp');
const concat = require('gulp-concat');
const cleanCSS = require('gulp-clean-css');
const nodemon = require('gulp-nodemon');
const uglify = require('gulp-uglify')
const autoprefixer = require('gulp-autoprefixer')

gulp.task('css', () => (
    gulp.src('./static/styles/*.css')
    .pipe(autoprefixer('last 2 version', 'safari 5', 'ie 8', 'ie 9'))
    .pipe(concat('style.min.css'))
    .pipe(cleanCSS({compatibility: 'ie8'}))
    .pipe(gulp.dest('static/dist'))
))

gulp.task('js', async () => {
    gulp.src('./static/scripts/*.js')
    .pipe(concat('script.min.js'))
    .pipe(uglify())
    .pipe(gulp.dest('static/dist'))
})

gulp.task('watch', async () => (
    gulp.watch('./static/styles/*.css', gulp.parallel('css')),
    gulp.watch('./static/scripts/*.js', gulp.parallel('js'))
))


gulp.task('start', (done) => (
    nodemon({
        script: 'server.js',
        ext: 'css',
        tasks: ['css'],
        ignore: ['static/dist'],
        done: done
    })
))

gulp.task('default', gulp.parallel('css', 'js', 'start', 'watch'))




```

### API / form
Mijn API geeft een lijst van alle steden in een bepaalde provincie van Nederland. Dat hangt af welke provincie de gebruiker selecteerd. Als JS aanstaat zullen deze steden automatisch inladen nadat er een provincie gekozen is. Als JS uitstaat zal de code niet werken en dus zal er niks gebeuren. Om de gebruiker niet te verwarren heb ik ervoor gezorgd dat er een ander invulveld komt als JS uitstaat die gewoon met HTML werkt. Het is een tekst veld waar de gebruiker zelf de stad waarin deze woont kan invullen.

Dat werkt met de volgende code:

**HTML**
```

```

**JS**
```

```

### Slider & buttons
In mijn app toon ik een lijstje met matches, ik heb er eerst voor gezorgd dat je er doorheen kon scrollen maar voor mijn progressive enhancement wilde ik ook dat je met knoppen erdoorheen kon klikken. Ik moest er dan wel voor zorgen dat als JS uitstaat, de knoppen of weggaan of disabled worden. Ik heb gekozen voor dat laatste. Als JS uitstaat worden de knoppen grijs en kan je er niet op klikken. Je kan dan wel nog gewoon scrollen door de lijst. Hiervoor heb ik een `element.classList.add` gebruikt om het scrollen goed werkend te krijgen. Als JS aanstaat kan je natuurlijk gebruik maken van de knoppen.

Dat werkt met de volgende code:

**HTML**
```

```

**CSS**
```

```

**JS**
```

```

## Bronnen
* 
*
*
*
*
*
*
