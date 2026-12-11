+++
date = 2026-12-11T08:00:00+00:00
featureImage = "/images/portfolio/geocam-feature.png"
postImage = "/images/portfolio/geocam-feature.png"
title = "Blink-Zeitplan pro Kamera: geht das? (Ja, mit einem Umweg)"
description = "Der Blink-Zeitplan gilt immer für das ganze System. Wie du einzelne Blink-Kameras trotzdem getrennt schaltest: Bewegungserkennung pro Kamera, zweites Sync Module oder Routinen nach Uhrzeit und Standort."
tags = ["smart-home", "blink", "automation", "how-to"]
categories = "blog"
geocamCTA = true
+++

Eine typische Frage zu Blink: "Die Außenkameras sollen immer laufen, die Innenkameras aber nur nachts oder wenn niemand zu Hause ist. Kann ich einen Zeitplan für jede Kamera einzeln anlegen?" Die kurze Antwort: In der Blink-App nicht, mit einem Umweg schon.

## Warum der Blink-Zeitplan nur für das ganze System gilt

Blink schaltet immer ein ganzes **System** scharf oder unscharf, also alle Kameras an einem Sync Module. Auch der Zeitplan in der Blink-App gehört zum System: Er legt fest, wann alle Kameras gemeinsam scharf oder unscharf sind. Einen eigenen Zeitplan für die Wohnzimmerkamera gibt es dort nicht.

Dazu kommt: Der Zeitplan hat Vorrang. Schaltest du von Hand, per Alexa oder über einen anderen Dienst, gilt das nur bis zum nächsten geplanten Wechsel.

## Der Umweg: Bewegungserkennung pro Kamera

Jede Blink-Kamera hat einen eigenen Schalter für die **Bewegungserkennung**. Er entscheidet, ob die Kamera bei scharfem System aufnimmt und dich benachrichtigt. "Nur eine Kamera scharf" heißt bei Blink also: das System scharf schalten und bei den Kameras, die ruhig bleiben sollen, die Bewegungserkennung ausschalten.

In der Blink-App geht das über die Einstellungen der jeweiligen Kamera (Bewegungseinstellungen). Die Einstellung bleibt erhalten, wenn du das System später wieder scharf schaltest. Der Haken: Das ist reine Handarbeit. Die Blink-App schaltet die Bewegungserkennung einer einzelnen Kamera nicht nach Uhrzeit oder Standort um.

## Möglichkeit 1: ein zweites Sync Module

Wer Innen- und Außenkameras wirklich getrennt planen will, kann sie auf zwei Systeme mit je einem Sync Module verteilen. Dann bekommt jedes System seinen eigenen Zeitplan. Das kostet zusätzliche Hardware, und innerhalb eines Systems bleibt es bei "alle oder keine".

## Möglichkeit 2: Routinen pro Kamera mit GeoCam

[GeoCam](https://geocam.matteotomasini.com/) ergänzt, was der Blink-App fehlt. Mit GeoCam Pro schaltet eine Routine die Bewegungserkennung genau der Kameras ein oder aus, die du auswählst:

- **Nach Uhrzeit:** zum Beispiel die Wohnzimmerkamera werktags um 7 Uhr aus und um 22 Uhr wieder an, ohne den Rest des Systems anzufassen.
- **Nach Standort:** zum Beispiel die Innenkameras an, wenn die letzte Person das Haus verlässt, und aus, sobald jemand heimkommt, während die Außenkameras durchgehend laufen.
- **Zusammen mit dem System:** eine Routine kann das System scharf schalten und im selben Schritt bestimmte Kameras einschalten.

Dafür brauchst du kein zweites Sync Module. Kostenlos schaltet GeoCam das ganze System auf einem Telefon scharf, wenn du gehst, und unscharf, wenn du zurückkommst. Routinen pro Kamera, Zeitpläne und die ganze Familie gehören zu Pro: 3,99 € im Monat oder 39,99 € im Jahr für den Haushalt, beim Jahresabo 7 Tage kostenlos testen. Angemeldet wird mit dem bestehenden Blink-Konto, ein eigenes GeoCam-Konto ist nicht nötig.

## Häufige Fragen

**Kann ich in der Blink-App einen Zeitplan für eine einzelne Kamera anlegen?**

Nein. Der Zeitplan der Blink-App gilt für das ganze System. Einzelne Kameras lassen sich nur über ihre Bewegungserkennung von Hand ein- und ausschalten.

**Brauche ich ein zweites Sync Module, um innen und außen zu trennen?**

Nur, wenn du die Kameras als zwei getrennte Systeme in der Blink-App schalten willst. Mit der Bewegungserkennung pro Kamera, von Hand oder automatisch mit GeoCam, erreichst du dasselbe an einem Sync Module.

**Stoppt das Ausschalten der Bewegungserkennung die Live-Ansicht?**

Nein. Die Bewegungserkennung steuert nur Aufnahmen und Benachrichtigungen bei Bewegung. Die Live-Ansicht der Kamera kannst du weiter öffnen.

### Weiterlesen

- [Blink-Kamera automatisch aktivieren und deaktivieren](/de/blog/blink-kamera-automatisch-aktivieren/)
- [How to Set a Blink Schedule for Each Camera](/blog/blink-schedules-vs-geofencing/) (Englisch)
- [Can You Arm Individual Blink Cameras?](/blog/arm-individual-blink-cameras/) (Englisch)
