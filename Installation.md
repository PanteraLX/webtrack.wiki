### Betriebsystem
Hie weri mini Vorschläg fer an Installation fa webtrack. Alli sache wa wier brüche sind OpenSource, das heisst äs isch alles an bitz pain in the ass mit Windows. Ich hä mal an mit Linux Mint afa entwicklu, bmLP1 und alli annru Ubuntu-Distros gänt aber genauso güot. Wenneder aber uf Windows welled bliibu sellti das öi ga. Abu und wenn jemand nid zfridu isch oder Verbessrigsvorschläg het, eifach mäldu.

###Webserver
Was öi zuma Webapp khert isch an Webserver. Linux het standardmässig an Apache-Server dri. Fer Windows gits no di gäbigu XAMPP-Päcklini. Ich hä miis Arbeistverzeichnis im root-Ordner fam Apache. Unner Linux weri das in /var/www/html/(webtrack) und in windows C:/xampp/htdocs/(webtrack).

###Git

Unner Windows gits as gäbis Tool fa [GitHub](https://windows.github.com/). Das installiert glöibs öi automatisch Git mit. Unner Linux eifach uf [Git-SCM](http://git-scm.com/) ga und downloadu.
Na der Installation fa Git miesseder no ds Repo klonu. Derzüo gäder in ewwers Arbeitsverzeichnis (ufer Konsola oder Git-Konsola) und gäbet das i, bi Windows geit das alles agnehmer mit dum GitHub-Gui.

`git clone https://github.com/PanteraLX/webtrack.git`

Na dem sellti alli Dateie uf ewwum Verzeichnis liggu. Wenneder nacher uf index.html gäd merkeder dass das no scheisse üsgseht. Fer an Preview fa der App miesseder no nodeJS installieru. Ab hie schribi jetz uf hochtitsch... :)

###NodeJS
[NodeJS](http://nodejs.org/) herunterladen und installieren. Mit Hilfe des Node Package Managers (npm) können wir verschiedene benötigte Pakete installieren. Konsole (Linux) oder NodeJS-Konsole (Windows) öffnen und folgende Befehle eingeben

`npm install -g yo bower grunt-cli gulp`

Es fehlen nun noch zwei Ordner, die nicht auf GitHub geladen werden (siehe .gitignore). Das wäre der Ordner mit den Bower-Komponenten. Dieser umfasst die ganzen Framworks und Bibliotheken die wir brauchen. Weitere Komponenten können im bower.json file erfasst werden. Mit dem folgenden Befehl werden nun Angular und Konsorten installiert, ih solltet euch wie immer im Arbeitsverzeichnis befinden.

`cd /(Arbeitsverzeichnis)`

`bower install`

Der andere Ordner beinhaltet die Node-Module. Dieser umfasst vor allem grunt, das ist der Builder der Preview-,Test- und Prod-Apps für uns erstellt.

`npm install`

Nach der Installation der Abhängigkeiten könnt ihr in eurem Arbeitsverzeichnis eine Preview-App starten. Das macht ihr mit

`grunt serve`

Ein neuer Tab im Browser eures Vertrauens sollte sich öffnen mit einer Testapp. Grunt bietet eine Livereload-Funktion an, das heisst solange ihr diesen Tab offen habt, wird jede gespeicherte Änderung automatisch übernommen.

###IDE
Welches ihr wollt... Eclipse bietet in seiner JavaScript-Version ein Plugin für AngularJS an. Eine weitere gute Alternative ist WebStorm, mit der iet-gibb.ch Mailadresse kann man einen gratis Account beantragen