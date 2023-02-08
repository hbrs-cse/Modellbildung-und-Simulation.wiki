Im Folgenden sollen Guidelines für das Einbinden von Fremdmaterial sowie Eigenmaterial in Form von Texten, Bildern und Videos dargelegt werden.

# Bilder

Generell soll bei der Verwendung von Bildern und Grafiken auf mögliche Farbfehlsichtigkeiten bei der Ausgestaltung Rücksicht genommen werden.

So ist es beispielsweise ungünstig, mehrere farbige Graphen in einem Diagramm mit einer Legende zu beschriften. Hier sollten besser die Graphen direkt beschriftet werden oder die Graphen nicht durch Farbe unterscheidbar zu machen, sondern bspw. gepunktet oder gestrichelt zu gestalten.

Bilder werden mit dem folgenden Code eingebunden:

````
```{image} images/image.png
:alt: Name of image
:width: 800px
:align: center
```
<div style=\"text-align: right\"> Abbildung x: Beschreibung. </div> <br>
````

In dropdown admonitions funktioniert dies nur, wenn das Bild als figure eingebunden wird:

````
```{figure} images/cool.jpg
---
name: Name_of_image
width: 400px
align: center
```
<div style=\"text-align: right\"> Abbildung x: Beschreibung. </div> <br>
````

## Fremde Bilder

Die Angabe von Bildquellen erfolgt so: "A glass of wine", [Davide Restivo](https://www.flickr.com/photos/43698630@N00), [[CC BY-SA 2.0]](https://creativecommons.org/licenses/by-sa/2.0/legalcode) via [Flickr](https://www.flickr.com/photos/somemixedstuff/3104965989/)

Also: "Bildtitel", Autor:in/Urheber, [Lizenz] via Quellhomepage

Beim Bildtitel ist der von dem/der Autor:in gewählte Bildtitel zu verwenden.

Der/Die Autor:in/Urheber:in wird namentlich erwähnt und das Profil auf der entsprechenden Plattform im Namen gelinkt.  Die Lizenz wird in eckigen Klammern geschrieben und der Inhalt der Lizenz wird im Namen gelinkt. Hierbei geht es um die Creative Commons Lizenzen. Die Quellhomepage/Plattform, von der das Bild stammt, wird namentlich erwähnt und im Namen der Link zu dem Bild gelinkt. Es ist außerdem darauf zu achten, dass das Urheberrecht beachtet wird. Siehe hierfür [](https://github.com/joergbrech/Modellbildung-und-Simulation/wiki#informationen-zum-urheberrecht-).

## Eigene Abbildungen und Bilder

Abbildungen, auf welche später im Text noch einmal referenziert werden, sollen mit "Abbildung 1" bzw. "Abbildung 1: Titel" beschriftet werden. Im Fließtext kann dann abgekürzt mit "Abb. 1" auf die Abbildung verwiesen werden.

# Videos

Videos von YouTube o.ä. Quellen werden mit folgendem Untertitel angegeben:
<div style=\"text-align: left;font-size:80%;color:grey\"> - Hinweis: Dieses Video ist von YouTube aus eingebunden und nicht Teil des frei lizenzierten Materials! - </div> <br>

Die Textgröße ist 80% und in Grau, außerdem links eingerückt.
Das klappt direkt im Jupyter Notebook mit folgendem Code:

```"<div style=\"text-align: left;font-size:80%;color:grey\"> - Hinweis: Dieses Video ist von YouTube aus eingebunden und nicht Teil des frei lizenzierten Materials! - </div> <br>\n",```

# Rechtliches zum Einbinden von Fremdmaterial

Zu diesem Thema gibt es eigens ein Dokument, dass sich mit den lizenzrechtlichen Fragen beschäftigt. Das Dokument steht [hier](https://github.com/hbrs-cse/Modellbildung-und-Simulation/files/8040574/Informationen.zum.Urheberrecht.pdf) zum Download bereit.

Die Angabe von Textquellen erfolgt nach [IEEE Standard](https://libraryguides.vu.edu.au/ieeereferencing/gettingstarted).

# Referenzen innerhalb des Buchs

Referenzen innerhalb des Buchs sollten folgendermaßen gestaltet werden: 
Grundsätzlich, in ganzen Sätzen und und mit dem Hinweis "in dem Kapitel XY" o.ä. auf einen anderen Abschnitt referenzieren. Als Code für wird
 
``` {ref}`content:references:XY` ```

verwendet. Der Name der Referenz lässt sich dem [One Spreadsheet](https://docs.google.com/spreadsheets/d/1VzA6rIrLjV0GJee_7CQShjTJ-w86xugP6vsIzDmNSGs/edit?usp=sharing) unter der ersten Spalte "Referenz" entnehmen.