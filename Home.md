# JCompass

JCompass ist ein Maven Projekt, dass JRuby, Sass und Compass in einer Jar beinhalte. Somit kann Compass ohne die Installation von Ruby ausgeführt werden und z.B. für das erstellen von CSS Datein anhand von Scss Files. Man kann JCompass auch zum Erstellen von Sprites nutzen. Weitere Infos dazu findet man auf folgender Seite: http://compass-style.org/

## Voraussetzung

Für das bauen der JCompass.jar ist nur Maven erforderlich. Da das Buildwerkzeug alle nötigen Schritte automatisch ausführt ist nur ein **mvn install** Kommando nötig. 
Im Target Verzeichnis vom Projekt wird dann die frisch erstelle JCompass.jar abgelegt.


## Testen der JCompass.jar

java -jar jcompass-{version}.jar -S compass compile --help