+++
date = 2026-12-11T08:00:00+00:00
featureImage = "/images/portfolio/geocam-feature.png"
postImage = "/images/portfolio/geocam-feature.png"
title = "Blink-Kamera automatisch aktivieren und deaktivieren: alle Wege im Vergleich"
description = "Blink-Kameras automatisch scharf schalten, wenn du gehst, und deaktivieren, wenn du heimkommst: Zeitplan, Alexa, iPhone-Kurzbefehle, IFTTT, Home Assistant und Geofencing im Vergleich, auch für Android."
tags = ["smart-home", "blink", "geofencing", "how-to"]
categories = "blog"
geocamCTA = true
+++

Du verlässt das Haus, und erst an der Ampel fällt dir ein, dass die Blink-Kameras noch unscharf sind. Oder du kommst heim, und das Handy meldet dich selbst als Bewegung im Flur. Die Frage dahinter ist immer dieselbe: Wie lässt sich eine Blink-Kamera automatisch aktivieren, wenn niemand zu Hause ist, und wieder deaktivieren, wenn jemand zurückkommt?

**Kurz gesagt:** Die Blink-App selbst weiß nicht, wo du bist. Sie kennt nur feste Zeitpläne für das ganze System. Für alles, was auf deinen Standort reagiert, brauchst du einen zusätzlichen Weg, und auf Android sind es deutlich weniger als auf dem iPhone.

## 1. Der Zeitplan in der Blink-App

In den Systemeinstellungen der Blink-App kannst du für jeden Wochentag Uhrzeiten zum Scharf- und Unscharfschalten festlegen. Das ist kostenlos und läuft ohne Handy.

- **Gut für:** einen festen Wochenrhythmus, etwa "werktags 8 bis 17 Uhr scharf".
- **Grenzen:** Der Zeitplan gilt immer für das ganze System, nicht für einzelne Kameras. Er weiß nicht, ob jemand zu Hause ist, und schaltet an Feiertagen, im Urlaub oder bei Homeoffice genauso wie an jedem anderen Tag. Mehr dazu in [Blink-Zeitplan pro Kamera](/de/blog/blink-zeitplan-pro-kamera/).

## 2. Alexa-Routinen

Da Blink zu Amazon gehört, lässt sich das System mit Alexa steuern. Eine Routine mit Standort-Auslöser kann Blink **scharf schalten**, wenn dein Handy das Haus verlässt.

Das Deaktivieren klappt so nicht: Laut Blink-Support lässt sich das System mit Alexa-Routinen nicht unscharf schalten. Per Sprachbefehl geht es nur mit dem Alexa-Sprachcode. Beim Heimkommen bleibt also Handarbeit.

## 3. Kurzbefehle auf dem iPhone

Auf dem iPhone bietet die Blink-App Kurzbefehle zum Scharf- und Unscharfschalten. Diese lassen sich in der Kurzbefehle-App an eine persönliche Automation mit "Ankommen" und "Verlassen" hängen. Für eine Person mit iPhone ist das ein kostenloser Weg.

- **Grenzen:** Jede Automation läuft auf einem einzigen Telefon und weiß nichts von den anderen in der Familie. Nutzer berichten außerdem, dass solche Automationen nach Updates zeitweise nicht mehr auslösen. Auf Android gibt es nichts Vergleichbares.

## 4. IFTTT

IFTTT hat einen Blink-Dienst mit den Aktionen "Arm system" und "Disarm system". Zusammen mit dem Standort-Dienst von IFTTT ergeben zwei Applets einen einfachen Geofence: scharf beim Verlassen, unscharf beim Ankommen.

Seit dem 28. Oktober 2026 rechnet IFTTT mit Guthaben ab. Die Zahl der Applets ist nicht mehr begrenzt, aber jede Ausführung verbraucht Credits aus einem monatlichen Kontingent: 1.000 im kostenlosen Plan, 5.000 im Starter-Plan für 4,99 $ im Monat. Wie viele Credits eine Ausführung kostet, steht auf der Preisseite von IFTTT nicht. Auch hier gilt: Jedes Applet folgt einem einzigen Telefon. Den ausführlichen Vergleich gibt es auf Englisch: [GeoCam vs IFTTT for Blink](/blog/geocam-vs-ifttt-blink/).

## 5. Home Assistant

Wer einen Home-Assistant-Server betreibt, kann über die Blink-Integration und die Anwesenheit der Handys eigene Automationen bauen. Das ist flexibel, setzt aber einen eigenen Server und Pflege voraus.

## 6. Geofencing mit GeoCam

[GeoCam](https://geocam.matteotomasini.com/) ist eine App nur für diese Aufgabe: Sie schaltet dein Blink-System scharf, wenn du den Bereich um dein Zuhause verlässt, und unscharf, wenn du zurückkommst. Sie nutzt das Geofencing des Telefons selbst und läuft im Hintergrund, auch wenn du die App tagelang nicht öffnest.

- **Kostenlos:** automatisches Aktivieren und Deaktivieren auf einem Telefon und für ein Blink-System, ohne Werbung.
- **Pro:** die ganze Familie zählt mit. Das System wird erst scharf, wenn die letzte Person gegangen ist, und unscharf, sobald die erste zurückkommt. Dazu kommen Zeitpläne und Routinen für einzelne Kameras. 3,99 € im Monat oder 39,99 € im Jahr für den ganzen Haushalt, beim Jahresabo 7 Tage kostenlos testen.

### So richtest du es ein

1. GeoCam aus dem [App Store](https://apps.apple.com/app/id6447012622) oder von [Google Play](https://play.google.com/store/apps/details?id=com.matteotomasini.geoblink) installieren.
2. Mit deinem **Blink-Konto** anmelden, also mit derselben E-Mail und demselben Passwort wie in der Blink-App. Ein eigenes GeoCam-Konto brauchst du nicht.
3. Den Bereich um dein Zuhause auf der Karte festlegen.
4. Den Standortzugriff auf "Immer" stellen, damit der Geofence auch im Hintergrund auslöst.

## Und auf Android?

Auf Android ist die Auswahl kleiner: Kurzbefehle wie auf dem iPhone gibt es nicht, Blink ist nicht in Google Home eingebunden, und Alexa-Routinen können nur scharf schalten. Übrig bleiben IFTTT mit seinem Guthaben, Home Assistant mit eigenem Server oder eine App wie GeoCam.

## Häufige Fragen

**Kann die Blink-App die Kameras nach Standort aktivieren?**

Nein. Die Blink-App bietet Zeitpläne und manuelles Scharf- und Unscharfschalten, aber kein Geofencing.

**Kann Alexa Blink automatisch deaktivieren, wenn ich heimkomme?**

Nicht mit einer Routine. Blink erlaubt das Unscharfschalten über Alexa nur per Sprachbefehl mit Sprachcode.

**Funktioniert das auch für die ganze Familie?**

Mit Kurzbefehlen, Alexa oder IFTTT reagiert jede Automation auf ein einzelnes Telefon. GeoCam Pro wertet alle Telefone des Haushalts zusammen aus und schaltet erst scharf, wenn niemand mehr zu Hause ist.

**Brauche ich ein neues Konto für GeoCam?**

Nein. Du meldest dich mit deinem bestehenden Blink-Konto an.

### Weiterlesen

- [Blink-Zeitplan pro Kamera: geht das?](/de/blog/blink-zeitplan-pro-kamera/)
- [Blink Geofencing on Android](/blog/blink-geofencing-android/) (Englisch)
- [How to Arm Blink Only When the Last Person Leaves](/blog/arm-blink-when-last-person-leaves/) (Englisch)
