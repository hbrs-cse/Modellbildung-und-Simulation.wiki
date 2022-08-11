# Schriften & Fonts

Als **Schriftart** wird je nach System eine andere Schriftart verwendet verwendet. Die Schriftarten sind [hier](https://github.com/joergbrech/Modellbildung-und-Simulation/blob/gh-pages/_static/css/theme.css) einzusehen.

Ebenso lassen sich dort die **Schriftgrößen** nachschauen. Der Fließtext wird in 15px verfasst. Die Überschriften variieren von 36px bis 16px. 

**Aufzählungen** erfolgen durch Aufzählungspunkte. Die einzelnen Unterpunkte müssen nicht mit Kommata getrennt werden, wenn sie kein in sich geschlossener Satz darstellen.

# Farben

Um ein barrierefreies Lesen der Inhalte für Personen mit Farbfehlsichtigkeiten zu unterstützen, sollen folgende Farben eingesetzt werden:

* Blau #0072BD ![blue](https://github.com/joergbrech/Modellbildung-und-Simulation/blob/master/media/blue.png)
* Orange #D95319 ![blue](https://github.com/joergbrech/Modellbildung-und-Simulation/blob/master/media/orange.png)
* Schwarz #000000
* Grau #808080

# Einbinden von Eigen- und Fremdmaterial

Im Folgenden sollen Guidelines für das Einbinden von Fremdmaterial sowie Eigenmaterial in Form von Texten, Bildern und Videos dargelegt werden.

## Textquellen

Die Angabe von Textquellen erfolgt wie????

## Bilder

Generell soll bei der Verwendung von Bildern und Grafiken auf mögliche Farbfehlsichtigkeiten bei der Ausgestaltung Rücksicht genommen werden.

So ist es beispielsweise ungünstig, mehrere farbige Graphen in einem Diagramm mit einer Legende zu beschriften. Hier sollten besser die Graphen direkt beschriftet werden oder die Graphen nicht durch Farbe unterscheidbar zu machen, sondern bspw. gepunktet oder gestrichelt zu gestalten.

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

Zu diesem Thema gibt es eigens ein Dokument, dass sich mit den lizenzrechtlichen Fragen beschäftigt. Das Dokument ist [hier](https://github.com/joergbrech/Modellbildung-und-Simulation/files/8040574/Informationen.zum.Urheberrecht.pdf) zu finden.

# Referenzen innerhalb des Buchs

Referenzen innerhalb des Buchs sollten folgendermaßen gestaltet werden: 
Grundsätzlich, in ganzen Sätzen und und mit dem Hinweis "in dem Kapitel XY" o.ä. auf einen anderen Abschnitt referenzieren. Als Code für wird
 
``` {ref}`content:references:XY` ```

verwendet. Der Name der Referenz lässt sich dem [One Spreadsheet](https://docs.google.com/spreadsheets/d/1VzA6rIrLjV0GJee_7CQShjTJ-w86xugP6vsIzDmNSGs/edit?usp=sharing) unter der ersten Spalte "Referenz" entnehmen.

# Sprachliche Besonderheiten

## Sprache

Wir schreiben die Texte, Abbildungsunterschriften usw. auf Deutsch. 

Die Codes werden ausschließlich auf Englisch formuliert und kommentiert.

## Gendergerechte Sprache

Wir gendern mit :innen. Generell gilt es, wo es möglich ist genderneutral zu schreiben, bspw. mit Studierende anstatt Student:innen. Hierfür bietet sich eine Formulierung im Plural häufig an. Das führt zu einem flüssigen Lesefluss, sodass die genderneutrale Sprache meist gar nicht wahrgenommen wird.

## Abkürzungen

Wir kürzen gängige Begrifflichkeiten aus dem allgemeinen Sprachgebrauch ohne Erklärung ab. Welche das sind, kann [hier ](https://github.com/joergbrech/Modellbildung-und-Simulation/files/8341908/Leitfaden.Wissenschaftliches.Arbeiten.pdf)auf Seite 14 eingesehen werden. 

Andere Begriffe werden zunächst ausgeschrieben mit der Abkürzung in Verbindung gebracht und können später dann uneingeschränkt abgekürzt verwendet werden.

## Schreibkonventionen

* Differential schreiben wir mit t statt mit z.
* Wir schreiben Matlab und nicht MATLAB.
* Punkt als Dezimaltrennzeichen im Fließtext, damit es einheitlich zum Matlab-Code ist.
* Der Leser wird über "Sie" (possesiv "Ihr"), als Einzelperson angeschrieben. Sie also immer groß schreiben. 