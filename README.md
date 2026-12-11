# Sigenergy-KI gegen Akkudoktor-EOS: ein Vergleich an einem echten Haus

**Kurzfassung:** Ich habe EOS (das Open-Source-Energiemanagement vom Akkudoktor) einen Monat im Winter und einen
Monat im Sommer gegen die eingebaute KI-Steuerung meines Sigenergy-Speichers rechnen lassen, mit echten Messwerten
aus meinem Haus. Ergebnis: Der Unterschied ist klein. In meinem Aufbau lag EOS 10 bis 17 € im Monat **hinter** der
Sigenergy-KI. Und selbst ein perfekter Planer mit Blick in die Zukunft hätte nur wenige Euro im Monat mehr geholt.

Das ist kein Urteil über EOS. Es ist ein Erfahrungsbericht mit klaren Grenzen (siehe „Was dieser Test nicht kann“).
Ich teile ihn, weil sich viele mit Sigenergy fragen, wie gut die eingebaute Steuerung ist, und weil ich
Verbesserungsvorschläge suche.

Anlass war dieses Video: [Akkudoktor, „Wie ich mich unabhängig gemacht habe“](https://youtu.be/msZFY4F9G9o).

## Mein System

| | |
|---|---|
| Speicher | Sigenergy, 40,3 kWh (genutzt 5–95 %), 12 kW laden, 13 kW entladen |
| Photovoltaik | 9,24 kWp, flach aufgeständert |
| Steuerung heute | Sigenergy-KI-Modus (lädt bei billigem Strom auch aus dem Netz) |
| Tarif | dynamisch, stündlicher Börsenpreis plus Aufschlag, Netz und Abgaben; Einspeisung 80 % vom Börsenpreis |
| Große Verbraucher | Luft-Wärmepumpe (Heizen und Warmwasser), E-Auto an der Wallbox |
| Land | Österreich |
| Messung | Home Assistant, Stundenwerte aller Zähler |

Verbrauch im Winter rund 95 kWh am Tag, Stromkosten dann 20 bis 50 € am Tag.

## Was ich gemacht habe

1. **EOS v0.3.0 lokal installiert** und über die klassische Schnittstelle `POST /optimize` rechnen lassen.
2. **Nichts geschaltet.** EOS steuert einen *gedachten* Akku. Der echte Akku blieb bei der Sigenergy-KI.
3. **Drei Wege über dieselben Stunden verglichen:**
   * **Sigenergy-KI:** was wirklich gemessen wurde (Netzbezug und Einspeisung je Stunde, mit meinem Tarif bepreist)
   * **EOS:** gedachter Akku, gefahren nach dem EOS-Plan
   * **ohne Preissteuerung:** gedachter Akku, der nur Sonnenüberschuss speichert und das Haus versorgt
4. **Zurückgerechnet**, fair: EOS bekam nur, was es damals wissen konnte. Preise für morgen erst ab 14 Uhr.
   Verbrauch und Sonne als Mittel derselben Stunde der Vortage. Neuer Plan alle 3 Stunden.
5. **Obergrenze gerechnet:** ein Optimierer mit perfekter Vorhersage von Verbrauch und Sonne (lineares Programm).
   Besser kann keine Steuerung sein.

Akku-Modell für die gedachten Wege: 95 % Wirkungsgrad je Richtung, kein Ruhestrom.

## Ergebnisse

### EOS gegen Sigenergy-KI

| Zeitraum | Sigenergy-KI (gemessen) | EOS (gedacht) | ohne Preissteuerung (gedacht) | EOS gegen Sigenergy |
|---|---|---|---|---|
| 10.11.–09.12.2026 | 664 € | 681 € | 763 € | 17 € teurer |
| Juli 2026 | 34 € | 44 € | 50 € | 10 € teurer |

Preissteuerung an sich lohnt sich: rund 100 € im Wintermonat gegenüber „nur Eigenverbrauch“. Diesen Vorteil holt
die Sigenergy-KI aber schon. EOS landet in meinem Test knapp dahinter.

### Wie viel wäre überhaupt möglich? (perfekte Vorhersage)

| Zeitraum | Sigenergy-KI | bestmöglich ohne Akku-Verkauf | bestmöglich mit Akku-Verkauf ins Netz |
|---|---|---|---|
| 10.11.–09.12.2026 | 664 € | 685 € | 685 € |
| Juli 2026 | 34 € | 29 € | 22 € |
| ganzes Jahr 10/2025–09/2026 | 2.461 € | 2.356–2.429 € | 2.278–2.362 € |

* **Winter:** Die Sigenergy-KI ist sogar besser als mein „perfekter“ Planer. Das zeigt, dass mein Akku-Modell
  etwas zu pessimistisch ist (echter Wirkungsgrad eher 97 %). Es zeigt aber auch: Da ist keine Luft mehr.
* **Sommer:** höchstens 12 € im Monat, davon rund 7 € durch Verkauf aus dem Akku am Abend.
* **Jahr:** Obergrenze 100 bis 180 €, realistisch mit echten Prognosen etwa die Hälfte.

### Warum bringt der Akku-Verkauf bei mir so wenig?

Im Video ist der Verkauf aus dem Akku zur Abendspitze der große Hebel (Direktvermarktung). Bei mir nicht:

* Ich bekomme 80 % vom Börsenpreis, zahle beim Rückkauf aber Börsenpreis plus Aufschlag, Netz, Abgaben und Steuer.
  Abends verkaufen und nachts zurückkaufen lohnte an 7 von 365 Tagen.
* 9,24 kWp decken im Juli gerade meinen Verbrauch (1.294 kWh Sonne, 1.362 kWh Verbrauch). Es bleibt kaum etwas übrig.

Mit mehr Sonnenfläche oder echter Direktvermarktung sieht das anders aus.

### Und die großen Verbraucher?

EOS kann auch Wärmepumpe und Auto planen. Ich habe ausgerechnet, was das Verschieben in billige Stunden
höchstens gebracht hätte (10.11.–09.12.2026, zum Netzpreis der jeweiligen Stunde, Schnitt aller Stunden 44,5 ct):

| Verbraucher | Strom | bezahlt | Verschieben spart höchstens |
|---|---|---|---|
| Heizen | 494 kWh | 233 € (47,3 ct) | 11 € (um wenige Stunden) bis 18 € (um einen halben Tag) |
| Warmwasser | 70 kWh | 31 € (44,3 ct) | 6 € |
| Wallbox | 377 kWh | 138 € (36,7 ct) | 2 bis 7 € |

Die Wärmepumpe läuft fast durch (549 von 703 Stunden, nie über 1,9 kW), da gibt es wenig zu verschieben.
Die Wallbox lädt schon deutlich unter dem Schnitt. Und der Akku verschiebt einen Teil ohnehin, die Werte darf man
also nicht einfach zusammenzählen. Realistisch bleiben bei mir 10 bis 15 € im Wintermonat.

## Was dieser Test nicht kann

Bitte lest die Zahlen mit diesen Einschränkungen. Das ist genau die Stelle, an der ich mir Kritik wünsche.

* **Nur EOS v0.3.0, klassische Optimierung.** Den neuen Planer der 0.4er-Vorabversionen habe ich nicht getestet.
* **Einfache Prognose.** Verbrauch und Sonne sind Mittelwerte der Vortage. Keine Wetterprognose, keine eigene
  Preisprognose über den Folgetag hinaus. EOS mit guten Prognosen kann besser sein als hier.
* **Nur der Akku.** Wärmepumpe und Auto hat EOS in meinem Test nicht geplant.
* **Kein Verkauf aus dem Akku im EOS-Lauf.** Den habe ich nur als Obergrenze mit einem eigenen Optimierer gerechnet.
* **Der gedachte Akku ist ein Modell.** Kein Ruhestrom (zu gut), 95 % je Richtung (eher zu schlecht).
  Gemessen gegen gerechnet ist nie ganz fair.
* **Stundenwerte.** Viertelstunden habe ich nicht ausgewertet.
* **Neuer Plan nur alle 3 Stunden** in der Rückrechnung (Rechenzeit).
* **Zwei Monate, ein Haus.** 17 Stunden im Winter fehlen wegen Lücken in den Preisdaten.

## Was ich daraus mitnehme

1. Die Sigenergy-KI macht ihre Sache beim Akku gut. Bei meinem Tarif und meiner Anlagengröße ist sie nah am Optimum.
2. Der große Sprung kommt von „gar keine Preissteuerung“ zu „irgendeine vernünftige Preissteuerung“ (rund 440 € im Jahr).
   Zwischen zwei vernünftigen Steuerungen liegen nur noch wenige Euro im Monat.
3. Ob Akku-Verkauf lohnt, entscheidet der Tarif, nicht die Software.
4. Mehr herausholen würde bei mir vor allem mehr Sonnenfläche, nicht eine schlauere Steuerung.
5. Ein Schattentest kostet nichts und nimmt die Unsicherheit: erst mitrechnen lassen, dann entscheiden.

## Die Daten zum Selberrechnen

Das Schönste an so einem Vergleich sind die Daten. Darum liegen hier zwölf Monate Stundenwerte aus meinem Haus:

[`daten/stundenwerte_2025-12_bis_2026-11.csv`](daten/stundenwerte_2025-12_bis_2026-11.csv) · 8.759 Stunden · 01.12.2025 bis 30.11.2026

Jahressummen: 8.773 kWh Sonne, 18.964 kWh Verbrauch, 12.151 kWh Netzbezug, 1.724 kWh Einspeisung.

| Spalte | Bedeutung |
|---|---|
| `zeit_utc`, `zeit_lokal` | Beginn der Stunde (UTC und Wien) |
| `pv_kwh` | Sonnenstrom |
| `netzbezug_kwh`, `einspeisung_kwh` | am Netzanschluss gemessen |
| `akku_laden_kwh`, `akku_entladen_kwh` | Speicher, gleichstromseitig gemessen (Wandlerverluste stecken im Verbrauch) |
| `akku_stand_prozent` | Ladestand, Mittel der Stunde |
| `verbrauch_kwh` | gerechnet: Sonne + Netzbezug + Entladen − Einspeisung − Laden. Enthält Wärmepumpe und Wallbox |
| `boersenpreis_eur_kwh` | Day-Ahead-Preis Österreich, netto |
| `bezugspreis_eur_kwh` | was mich eine kWh aus dem Netz kostet (brutto, mit Aufschlag, Netz, Abgaben) |
| `einspeisepreis_eur_kwh` | was ich für eine kWh bekomme (80 % vom Börsenpreis) |
| `wp_heizen_kwh`, `wp_warmwasser_kwh` | Strom der Wärmepumpe, ab Ende Juni 2026 |
| `wallbox_kwh` | Autoladen, ab September 2026 |

Hinweise:
* Leere Felder heißen „kein Messwert“, nicht null. Bei 171 Stunden fehlt der Preis (vor allem Dezember 2025).
  Die Börsenpreise sind öffentlich und lassen sich nachtragen.
* Eine Stunde fehlt ganz (Zählersprung).
* Der Verlauf von Akku und Netz zeigt, was die Sigenergy-KI wirklich gemacht hat. Wer eine eigene Steuerung testen will,
  nimmt `pv_kwh`, `verbrauch_kwh` und die Preise und lässt den eigenen Akku darüber laufen (40,3 kWh, 5–95 %, 12 kW laden,
  13 kW entladen) und vergleicht mit `netzbezug_kwh` und `einspeisung_kwh`.
* Nutzung frei, auch für KI-Auswertungen. Über einen Hinweis auf dieses Projekt und eure Ergebnisse als Issue freue ich mich.

## Mitreden

Vorschläge und Widerspruch sind ausdrücklich erwünscht, am liebsten als Issue oder Diskussion hier im Projekt:

* Was würdet ihr an EOS anders einstellen, damit der Vergleich fairer wird?
* Hat jemand Sigenergy **und** EOS im echten Betrieb und kann eigene Zahlen beisteuern?
* Wie plant ihr eine Wärmepumpe nach Preis, ohne beim Wirkungsgrad mehr zu verlieren als zu gewinnen?

Der Schattentest läuft bei mir noch bis Anfang Jänner 2027 weiter. Das Ergebnis trage ich hier nach.

---
Stand: 11.12.2026. Alle Beträge brutto, ohne fixe Grundgebühren. Eigene Messung, keine Gewähr.
EOS ist ein Projekt von Andreas Schmitz (Akkudoktor) und vielen Mitwirkenden: <https://github.com/Akkudoktor-EOS/EOS>
