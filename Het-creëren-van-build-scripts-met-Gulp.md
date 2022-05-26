Zoals ik in mijn artikel over [hoe je een project opzet als Triple](https://github.com/dannyfrelink/weekly-nerd-2122/wiki/Hoe-zet-je-een-project-op-als-Triple%3F) ook al kort had vernoemd, zijn build tools handig voor de performance en snelheid van jouw website. In hetzelfde artikel heb ik het kort over de twee tools: Webpack en Vite. Voor dit artikel ga ik het hebben over de build tool Gulp. Veel van de build tools doen in principe hetzelfde, maar omdat ik eerder al met Gulp heb gewerkt, ga ik deze nu verder uitlichten.

![Gulp Logo](https://github.com/dannyfrelink/weekly-nerd-2122/blob/master/images/gulp.jpeg)

Bij het gebruik van Gulp hoort het schrijven van build-scripts. In deze scripts omschrijf je welke bestanden je allemaal wilt verzamelen: `gulp.src`, hoe je deze eventueel zou willen minimaliseren: bijvoorbeeld `uglify`, hoe het nieuwe bestand moet heten: `concat` en waar je het bewerkte/samengevoegde bestand heen wilt verplaatsen: `gulp.dest`. Deze build-scripts maak je voor alle bestanden die je samen wil voegen. Hieronder is een voorbeeld te zien van hoe zo'n build-script eruit kan zien. Deze betreft alle Javascript bestanden van mijn project die ik samen wil voegen naar één.

```js
const gulp = require('gulp');
const concat = require('gulp-concat');
const uglify = require('gulp-uglify');

gulp.src([
    './src/js/modules/variables.js',
    './src/js/modules/loader.js',
    './src/js/modules/showSection.js',
    './src/js/modules/stopScanner.js',
    './src/js/modules/startScanner.js',
    './src/js/app.js'
])
    .pipe(uglify())
    .pipe(concat('index.js'))
    .pipe(gulp.dest('./static/'))
```

Wanneer je je build-scripts allemaal heb geschreven, is het tijd om deze ook uit te gaan voeren. Voor de allereerste build is het belangrijk om deze scripts gewoon allemaal uit te voeren. Hiervoor schrijf ik in mijn package.json een aantal scripts uit die door middel van `node build-script` de scripts uitvoert. Door de npm package `npm-run-all` te installeren, is het mogelijk om alle build-scripts tegelijk aan te roepen. Aangezien je niet wilt dat je per aanpassing weer opnieuw de build-scripts moet aanroepen, is het handig om ook een `watch` script in je package.json te schrijven. Hierbij maak ik gebruik van de npm package `chokidar` die continu aan het kijken is of een bepaalde file veranderd. Wanneer er een file veranderd, die onder de watch valt, wordt de build script die bij de desbetreffende files hoort, opnieuw uitgevoerd. Zo worden de aanpassingen dus zonder dat je hier iets voor hoeft te doen, aangepast.

```json
{
  "scripts": {
    "build": "npm-run-all build:*",
    "build:css": "node build_scripts/build-css.js",
    "build:js": "node build_scripts/build-js.js",
    "build:assets": "node build_scripts/build-assets.js",
    "watch": "run-p watch:*",
    "watch:css": "chokidar 'src/css/*.css' --command 'npm run build:css'",
    "watch:js": "chokidar 'src/js/**/*.js' --command 'npm run build:js'",
    "watch:assets": "chokidar 'src/**/*.*' --command 'npm run build:assets'",
  },
}
```

## Bronnen:

* Nystudio107. (2017, 15 augustus). A Gulp Workflow for Frontend Development Automation. Geraadpleegd op 26 mei 2022, van https://nystudio107.com/blog/a-gulp-workflow-for-frontend-development-automation