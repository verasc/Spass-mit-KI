---
title: "Eigene SharePoint-Startseite mit Copilot bauen"
description: "Weg von der vollen Standard-Startseite: Mit Copilot baust du in SharePoint eine eigene HTML-Startseite. Mein Prompt zum Kopieren und die Schritte mit Screenshots."
date: 2026-12-18
updated: 2026-12-18
author: Vera Schiecke
lang: de
image: bilder/nachher.webp
image_alt: "Neue SharePoint-Startseite der Website „Business“: links ein hellblauer Bereich „Ordner“ mit den Karten Kundenakten und Schulungsarchiv, rechts ein hellgrüner Bereich „Listen“ mit den Karten Kunden und Aufträge, jede Karte mit großem Symbol, kurzer Beschreibung und Pfeil"
og_image: bilder/og-bild.jpg
vorschau: bilder/vorschau.webp
vorschau_alt: "Schematische Grafik: hinten eine volle SharePoint-Startseite mit vielen grauen Kästen, davor die aufgeräumte Version mit einem blauen Bereich für Ordner und einem grünen für Listen, daneben der Titel „Eigene SharePoint-Startseite mit Copilot bauen“"
tags: [Copilot, SharePoint]
workshop: ki-einstieg
---

Jede neue Teamwebsite in SharePoint startet mit derselben Startseite: News mit Musterartikeln von Microsoft, ein Aktivitäten-Bereich, Quicklinks zu „Weitere Informationen über eine Teamwebsite“ und irgendwo am Rand die Dokumente. Die meisten lassen das so, weil das Umbauen von Hand mühsam ist.

Mit Copilot geht es schneller. Du beschreibst, wie deine Startseite aussehen soll, und Copilot baut sie dir als HTML-Seite. Die legst du dann als neue Startseite fest.

Kurz gesagt: HTML-Seite mit Copilot erstellen, veröffentlichen, als Startseite festlegen. Den Prompt findest du unten zum Kopieren. Nur den letzten Schritt musst du selbst im Menü erledigen, und den zeige ich dir mit Screenshots.

## Vorher und nachher

So sah die Startseite meiner Website „Business“ vorher aus. Gebraucht habe ich davon fast nichts. Ich will auf einen Blick meine Ordner und meine Listen sehen.

<figure class="bild-breit">
<img src="bilder/vorher.webp" alt="Standard-Startseite einer SharePoint-Teamwebsite „Business“: in der Mitte ein leerer News-Bereich mit dem Knopf „Add News“ und drei Musterartikeln von SharePoint, rechts zwei Quicklinks mit allgemeinen Informationen und die Dokumentbibliothek mit den Ordnern Kundenakten und Schulungsarchiv, darunter der Bereich „Activity“" width="1800" height="941" loading="lazy">
<figcaption>Vorher: die Standard-Startseite mit News, Quicklinks und Aktivitäten</figcaption>
</figure>

Und so sieht sie jetzt aus: links die Ordner, rechts die Listen, jeweils farblich abgesetzt. Jede Karte führt mit einem Klick direkt in den Ordner oder in die Liste.

<figure class="bild-breit">
<img src="bilder/nachher.webp" alt="Neue SharePoint-Startseite der Website „Business“: links ein hellblauer Bereich „Ordner“ mit den Karten Kundenakten und Schulungsarchiv, rechts ein hellgrüner Bereich „Listen“ mit den Karten Kunden und Aufträge, jede Karte mit großem Symbol, kurzer Beschreibung und Pfeil" width="1800" height="941" loading="lazy">
<figcaption>Nachher: eine eigene HTML-Startseite mit Ordnern und Listen</figcaption>
</figure>

## Warum eine HTML-Seite?

Copilot kann auch die normale Startseite umbauen. Das habe ich zuerst ausprobiert. Die Seite war danach aufgeräumt, aber gestalterisch war schnell Schluss. Copilot arbeitet dort nur mit den Bausteinen, die SharePoint ohnehin hat, also Abschnitte, Hintergründe und Webparts ([Anleitung von Microsoft](https://support.microsoft.com/en-us/sharepoint/sites-pages/create-pages-with-ai-in-sharepoint)). Größere Kacheln haben bei mir zum Beispiel dazu geführt, dass die Listen auf meinem kleinen Bildschirm unten abgeschnitten waren.

Seit Herbst 2026 gibt es in SharePoint zusätzlich **HTML-Seiten**. Aufbau und Aussehen stecken dabei komplett in einer HTML-Datei. Kopfzeile und Navigation der Website bleiben drumherum erhalten. Damit sind Farben, Symbole und Aufteilung frei wählbar. Und eine solche Seite kann auch die Startseite der Website werden.

## Was brauchst du dafür?

- **Microsoft 365 Copilot (Premium-Lizenz).** Damit Copilot die HTML-Seite für dich erstellen kann. Mit dem kostenlosen Copilot Chat geht es nicht.
- **Bearbeitungsrechte auf der Website.** Du musst Seiten auf der Website anlegen und ändern dürfen.
- **HTML-Seiten müssen erlaubt sein.** Das sind sie standardmäßig. Hat jemand sie für eure Website ausgeschaltet, kann der Websitebesitzer sie wieder einschalten ([Anleitung von Microsoft](https://support.microsoft.com/en-us/sharepoint/create-edit-publish-html-pages)).

## Schritt 1: HTML-Seite mit Copilot erstellen

Öffne deine Website und klick auf **Neu > HTML-Seite**. Alternativ öffnest du Copilot über das bunte Symbol unten rechts auf der Seite. Dann gibst du den Prompt ein.

Diesen Prompt habe ich verwendet. Passe die Namen der Ordner und Listen an deine Website an:

```
Erstelle eine HTML-Seite als neue Startseite für diese Website "Business". Ziel ist ein ablenkungsfreies, aber schönes Design, das nur Ordner und Listen zeigt und die verfügbare Fläche gut nutzt. Keine Begrüßung, keine Bilder, keine weiteren Elemente.

Aufbau:
- Die Seite besteht aus zwei gleich breiten Bereichen nebeneinander, die zusammen die volle Breite und mindestens 75 % der Fensterhöhe füllen. Zwischen den Bereichen 24 px Abstand, beide mit abgerundeten Ecken (20 px).
- Linker Bereich "Ordner": Hintergrund als sanfter Verlauf von #E8EBFF nach #D6DBFF. Oben die Überschrift "Ordner" mit einem Ordner-Symbol, in #101A6B.
- Rechter Bereich "Listen": Hintergrund als sanfter Verlauf von #E3F4EC nach #CDEBDD. Oben die Überschrift "Listen" mit einem Listen-Symbol, in #0B4D36.
- In jedem Bereich zwei Karten untereinander, die zusammen die Höhe des Bereichs ausfüllen:
  - Links: "Kundenakten" (Beschreibung "Alle Unterlagen je Kunde") und "Schulungsarchiv" (Beschreibung "Folien, Prompts und Material"), beide aus der Dokumentbibliothek "Dokumente".
  - Rechts: "Kunden" (Beschreibung "Alle Kundinnen und Kunden") und "Aufträge" (Beschreibung "Laufende und abgeschlossene Aufträge").
- Jede Karte: weiß, abgerundete Ecken (16 px), feiner Schatten, viel Innenabstand. Links ein großes Symbol (48 px) in einem runden Feld: bei den Ordnern Symbol in #3A50E0 auf #E8EBFF, bei den Listen Symbol in #0E7F56 auf #E3F4EC. Passende Symbole: Kundenakten = Ordner mit Person, Schulungsarchiv = Doktorhut, Kunden = Personengruppe, Aufträge = Checkliste. Daneben der Name groß und fett, darunter die Beschreibung in Grau. Rechts in der Karte ein dezenter Pfeil.
- Die ganze Karte ist ein Link direkt zum Ordner oder zur Liste. Beim Darüberfahren hebt sie sich leicht an und der Pfeil bewegt sich ein Stück nach rechts.

Technik und Stil:
- Schriften: Überschriften und Namen in "Space Grotesk", Beschreibungen in "Inter". Falls die Schriften nicht verfügbar sind, als Ersatz Segoe UI verwenden. Lade keine Schriften aus dem Internet.
- Symbole als eingebettetes SVG.
- Alles muss auf einem Bildschirm mit 1366 × 768 Pixeln ohne Scrollen sichtbar sein.
- Auf dem Handy die beiden Bereiche untereinander.
- Alles CSS direkt in der Datei.
```

Der Prompt ist lang, aber jeder Teil hat eine Aufgabe:

- **„Ablenkungsfrei … keine weiteren Elemente“** verhindert, dass Copilot dir Begrüßungen, Bilder oder News dazubaut.
- **Farben als Farbcodes** sorgen dafür, dass die Seite zu deinem Design passt. Tausch sie gegen deine eigenen Markenfarben.
- **„Die ganze Karte ist ein Link“** macht aus der schönen Seite eine praktische. Ein Klick, und du bist im Ordner.
- **„1366 × 768 Pixel ohne Scrollen“** sorgt dafür, dass auch auf einem kleinen Laptop alles auf einen Blick zu sehen ist.
- **„Lade keine Schriften aus dem Internet“** ist wichtig, weil HTML-Seiten in SharePoint keine Schriften von außen laden. Die gewünschten Schriften erscheinen dort, wo sie auf dem Rechner installiert sind. Sonst springt Segoe UI ein.

Copilot speichert die Seite in der Bibliothek **Websiteseiten**. Schau sie dir an und schärf bei Bedarf mit einem weiteren Prompt nach.

## Schritt 2: Seite veröffentlichen

Öffne die neue Seite und veröffentliche sie über den Knopf oben rechts. Das ist wichtig: Eine Seite, die noch nicht veröffentlicht ist, kann nicht zur Startseite werden. Copilot hat bei mir sogar versucht, die Seite gleich selbst als Startseite festzulegen. SharePoint hat das abgelehnt, weil sie noch nicht veröffentlicht war.

## Schritt 3: Als Startseite festlegen

Diesen Schritt machst du selbst im Menü. Er dauert eine Minute.

**1. Websiteinhalte öffnen.** Klick oben rechts auf das **Zahnrad** und dann auf **Websiteinhalte**.

<figure class="bild-breit">
<img src="bilder/schritt-1-websiteinhalte.webp" alt="Geöffnetes Einstellungsmenü in SharePoint: oben rechts ist das Zahnrad markiert, im Menü darunter der Eintrag „Websiteinhalte“" width="1300" height="1118" loading="lazy">
<figcaption>Zahnrad &gt; Websiteinhalte</figcaption>
</figure>

**2. Websiteseiten öffnen.** In der Übersicht findest du die Bibliothek **Websiteseiten**. Dort liegen alle Seiten deiner Website, auch die neue HTML-Seite.

<figure class="bild-breit">
<img src="bilder/schritt-2-websiteseiten.webp" alt="Die Übersicht „Websiteinhalte“ mit einer Liste von Bibliotheken und Listen, unten markiert die Seitenbibliothek „Websiteseiten“" width="1400" height="706" loading="lazy">
<figcaption>In den Websiteinhalten die Bibliothek „Websiteseiten“ öffnen</figcaption>
</figure>

**3. Als Startseite festlegen.** Klick bei deiner HTML-Seite auf die **drei Punkte** und dann auf **Als Startseite festlegen** (in der englischen Oberfläche „Make homepage“).

<figure class="bild-breit">
<img src="bilder/schritt-3-als-startseite.webp" alt="Die Bibliothek „Websiteseiten“ mit der Datei Business-Startseite.html: die drei Punkte neben dem Dateinamen sind markiert, im geöffneten Menü der Eintrag „Make homepage“" width="1600" height="1232" loading="lazy">
<figcaption>Drei Punkte &gt; Als Startseite festlegen</figcaption>
</figure>

Fertig. Wenn du jetzt auf **Start** klickst, erscheint deine neue Seite. Die alte Startseite bleibt übrigens in den Websiteseiten erhalten. Du kannst sie auf demselben Weg jederzeit wieder zur Startseite machen.

## Was du über HTML-Seiten wissen solltest

- **Das Design der Website wird nicht übernommen.** Farben und Schriften kommen komplett aus der HTML-Datei. Deshalb stehen die Farbcodes im Prompt.
- **Schriften und Stylesheets von außen werden nicht geladen.** Alles muss direkt in der Datei stehen.
- **Auf dem Handy kannst du HTML-Seiten nicht bearbeiten.** Anschauen geht, Ändern nur am Rechner ([Anleitung von Microsoft](https://support.microsoft.com/en-us/sharepoint/create-edit-publish-html-pages)).
- **Die Seite aktualisiert sich nicht von selbst.** Kommt ein neuer Ordner dazu, erscheint er nicht automatisch. Dann bittest du Copilot, die Seite zu ergänzen.

## Tipps, damit es klappt

- **Vor dem Festlegen jeden Link anklicken.** Führt jede Karte wirklich zum richtigen Ordner oder zur richtigen Liste?
- **Bei Teamwebsites kurz absprechen.** Die Startseite sehen alle Mitglieder. Was du weglässt, fehlt vielleicht jemand anderem.
- **Lieber weniger als mehr.** Ich habe mich bewusst gegen Begrüßung, Zahlen und Bilder entschieden. Die Seite soll mich schnell ans Ziel bringen, nicht ablenken.
- **Eigene Farben verwenden.** Mit den Farbcodes deiner Marke wirkt die Seite sofort wie aus einem Guss.

**Probier es selbst aus:** Kopier den Prompt, tausch Namen und Farben gegen deine eigenen und mach in drei Schritten deine eigene Startseite daraus.
