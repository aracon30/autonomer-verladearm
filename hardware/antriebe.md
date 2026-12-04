# Antriebe Verladearm HETA (Stand Zeichnung / Datenblätter)

Je Achse: Motor, Getriebe, Geber, Bremse, Ansteuerung. Offene Punkte sind mit **offen** markiert.

> Steuerung seit 09.11.2026: **TwinCAT 3 auf Beckhoff-IPC** (Feldbus PROFINET oder EtherCAT, Antwort
> SEW offen). Hinweise unten zur S7-1500 stammen aus der früheren Auswertung.

In der Simulation hinterlegt: `vision/config/anlagen/heta_prototyp.yaml`, Abschnitt `drives`
(Geschwindigkeit, Rampen, Getriebespiel; Fahrzeiten in der Inbetriebnahmeprüfung).

## J3 – Ausleger heben/senken (Schwenkantrieb Pos. 4, Motor Pos. 11)

> Zuordnung zu J3 durch den Schwenkantrieb bestätigt (Schwenkwinkel 90° = ±45°).
> **Praxistest 30.09.2026:** Handbetrieb am Prototyp mit Getriebemotor, Schwenkantrieb und
> Bremse ohne Befund (Heben, Senken, Halten). Prototyp derzeit **ohne Drehgeber**; Gebertyp bei
> SEW angefragt.

| | Wert |
|---|---|
| Getriebemotor | SEW-Eurodrive **RF47 DRN80M4/BE05/TF** (Stirnrad-Getriebemotor, Flanschausführung) |
| Typenschild | Sach-/Seriennr. **01.8693812401.0001.26**, Baujahr 2026, IM M1, Inverter duty VPWM, IP55, −20 … +40 °C, CLP 220 Mineralöl 0,65 l, 230/400 V Δ/Y 3,05/1,75 A, cos φ 0,74 – Motor steht nicht mehr zur Verfügung, Ersatz mit Geber bei SEW angefragt |
| Motor | Drehstrom-Asynchronmotor 4-polig, 0,75 kW, IE3, 230/400 V Δ/Y, 1,75 A (400 V), S1 |
| Drehzahl | 1440 → **34 1/min** am Getriebeabtrieb, i = 42,87 |
| Abtriebsmoment | 215 Nm (Ma max 300 Nm), Betriebsfaktor 1,40 |
| Bremse | BE05, 230 V AC, **1,8 Nm** (motorseitig), Gleichrichter BG1.5 |
| Temperaturschutz | TF (Kaltleiter) |
| Geber | **Motorgeber von SEW wird nachgerüstet** (Typ **offen**: Absolutwert multiturn empfohlen, z. B. AK0H; inkremental z. B. EI7C nur mit Referenzfahrt) |
| Schutzart | IP55, −20 … +40 °C, **kein Ex-Schutz** |
| Gewicht | 31,3 kg |
| Schwenkantrieb Pos. 4 | **IMO WD-E 0223/3** (Schneckengetriebe), IMO-Projekt 10000481356, Technical Notes 10.12.2025 |
| Md max (dynamisch, inkl. Stöße) | **9 500 Nm** |
| Mh max (statisch, Halten) | **11 000 Nm** |
| Auslegung (Lastfälle HETA) | Betriebs-/Haltemoment 3,52 kNm und 2,24 kNm, Kippmoment 0,657 kNm, Radiallast 2 kN, je 50 % ED |
| Abtriebsdrehzahl max | **1 1/min** (= 6 °/s) |
| Einschaltdauer | max. 58 % bzw. 69 % Schwenkzeit je Minute |
| Lebensdauer (Auslegung) | 480 h Schwenkzeit gesamt |
| Selbsthemmung | **nicht zugesichert** (theoretisch bei Wirkungsgrad < 50 %), am gelieferten Antrieb prüfen → Bremse nötig |
| Motoranbindung | Adapterwelle: max. 1 200 Nm (1 1/4"-Keilwelle) bzw. 600 Nm (Ø 25 Passfeder / 1"-Keilwelle) |
| Einbau | Antriebswelle **nicht oben**; Grundierung reicht außen nicht (Deckanstrich, Dichtungen nicht überstreichen); kein Hochdruckreiniger; −20 … +70 °C |
| Verzahnung | Modul 4,5 mm, Schnecke **2-gängig**, **i_S = 34**, 1 Antrieb |
| Lager | radial und Kippspiel 0 (vorgespannt) |
| Verzahnungsspiel | **offen** |
| Beschichtung / Fett | Einschichtlack RAL 9005; Fett DIN 51502 KPF 1 R-20 |

| Umrichter | SEW **MOVITRAC classic MCC91A-0032-5E3-4-…** (Typenschild), 3 × 200–500 V, 1,1 kW ASM, Ausgang 3,2 A (max. 4,8 A), 0–599 Hz, −10 … +40 °C; Gateway laut Typenschild vermutlich CFX11A (PROFINET) – **bestätigen** |

### Bewertung

- **Kein Servomotor**, sondern Asynchron-Getriebemotor mit Bremse. Sanftes Anfahren/Bremsen
  über einen **Frequenzumrichter** mit Rampen (z. B. SEW MOVITRAC/MOVIDRIVE oder Siemens
  SINAMICS G120, PROFINET). TF und Bremse am Umrichter anschließen.
- **Geber am Motor (SEW)** statt am Gelenk. Gelenkwinkel = Motorwinkel ÷ (42,87 × i_S);
  Auflösung am Gelenk sehr fein. Das Getriebespiel wird nicht gemessen – bei J3 unkritisch, weil
  das Gewicht des Auslegers die Zahnflanken immer in dieselbe Richtung andrückt (Spiel ist
  vorgespannt). Restfehler gleicht Job 2 (Nachmessen) aus. Ein Gelenkgeber an J3 entfällt.
- **Entscheidung 30.09.2026: Weg 1** – SEW-Umrichter mit Geberauswertung und Positionierung
  (z. B. MOVITRAC advanced oder MOVIDRIVE) + SEW-Motorgeber (Absolutwert multiturn). Anfrage an
  SEW läuft. Offen: Positionierung im Umrichter (SPS gibt Ziel und Geschwindigkeit je Stützpunkt
  vor) oder als Positionierachse in der S7-1500 (PROFIdrive) – mit SEW und SPS-Programmierer
  festlegen; für die synchrone Fahrt der drei Achsen muss die SPS je Stützpunkt die
  Geschwindigkeiten so skalieren, dass alle Achsen gleichzeitig ankommen.
- **Umrichter und Geber:** MOVITRAC classic ist laut SEW für Motoren **ohne Geber** gedacht
  (Drehzahlsteuerung mit Rampen). Einen Motorgeber wertet er nach unseren Unterlagen nicht aus
  → mit SEW klären. Wege:
  1. Umrichter mit Geberauswertung/Positionierung (z. B. MOVITRAC advanced oder MOVIDRIVE)
     und SEW-Motorgeber.
  2. MOVITRAC classic behalten (Drehzahl + Rampen über PROFINET) und einen **Absolutwertgeber,
     den die SPS direkt liest** (PROFINET-Geber am Gelenk oder SSI-Motorgeber an einer
     SPS-Zählerbaugruppe); S7-1500 Positionierachse mit Drehzahlsollwert + externem Geber.
- **Bremswiderstand** für das Senken am MOVITRAC prüfen (vorhanden/angeschlossen?).
- **Absolut oder inkremental:** Multiturn-Absolutwertgeber → Position sofort nach dem
  Einschalten. 90° am Gelenk ≈ 0,25 × 42,87 × i_S Motorumdrehungen (bei i_S = 60 ca. 640) –
  innerhalb von 4096 Umdrehungen üblicher Multiturngeber. Inkrementalgeber → nach jedem
  Einschalten Referenzfahrt auf Endschalter/Referenznocken.
- **Ansteuerung:** Geber an einen SEW-Umrichter mit Geberauswertung (z. B. MOVIDRIVE/MOVI-C,
  PROFINET), S7-1500 Positionierachse über PROFIdrive-Telegramm (z. B. 105) oder SEW-Positionier-
  baustein. Bei Umrichtern anderer Hersteller Geberschnittstelle (Hiperface/SSI …) prüfen.
- **Gesamtübersetzung** 42,87 × 34 = **1458**: eine Motorumdrehung = 0,25° am Gelenk,
  90° = 364 Motorumdrehungen (passt in Multiturngeber mit 4096 Umdrehungen).
- **Geschwindigkeit:** 34 1/min ÷ 34 = **1 1/min = 6 °/s** bei 50 Hz – genau die zulässige
  Höchstdrehzahl des Schwenkantriebs. 90° in 15 s. Umrichter auf max. 50 Hz begrenzen,
  Technologieobjekt J3 z. B. 5 °/s Anfahrt, 1–2 °/s beim Eintauchen.
- **Masse (Konstruktion 25.11.2026): ca. 161 kg** leer ab IMO-Drehgelenk (äußerer Ausleger, Fallrohr, Klappe, Anbauten). Moment bei waagerechtem Ausleger = 161 kg × 9,81 × Schwerpunktabstand: 1,5 m → 2,4 kNm, 2,0 m → 3,2 kNm, 2,5 m → 3,9 kNm, 2,8 m → 4,4 kNm; mit Produkt im Rohr (DN 100, ca. 50 kg, beim Nachziehen gefüllt) ca. +1,2 kNm. **Schwerpunkt (Inventor): 2 150 mm** waagerecht ab J3 → **leer 3,40 kNm**, mit Produkt im Rohr (ca. 22 kg im Ausleger bei ~1,35 m, ca. 30 kg im Fallrohr bei ~2,7 m) **ca. 4,5 kNm** (waagerechter Ausleger; eingetaucht bei J3 ≈ −25° ca. 10 % weniger). Antrieb 215 Nm × 34 × η: η 0,5 → 3,7 kNm (kurzzeitig 300 Nm → 5,1 kNm) → leer knapp ausreichend, gefüllt nur kurzzeitig. Bremse 1,8 Nm: nötig 1,16 Nm leer / 1,54 Nm gefüllt (η rückwärts 0,5) → wenig Reserve. Lastfall an IMO (3,4 / 4,5 kNm, mit Sicherheit ca. 5,6 kNm), Optionen: größerer Motor/Übersetzung, Gewichts- bzw. Federausgleich.
- **Getriebemotor J3 (SEW-Angebot 426533683A, Entscheidung 04.12.2026): RF47 DRN90S4/BE2/DI/KD1/TF/AK8Z**,
  1,1 kW, i = 42,87, 34 1/min, Ma max 300 Nm. Betriebsfaktor bezogen auf unsere Last: leer ca. 1,5,
  gefüllt (265 Nm) 1,13, mit Sicherheitsfaktor 1,25 (330 Nm) 0,91 → **Momentengrenze im Umrichter
  so setzen, dass am Abtrieb max. 300 Nm ankommen** (≈ 7,3 Nm am Motor bei η ≈ 0,96, etwa 100 %
  Nennmoment; der Motor könnte kurzzeitig ca. 150 %). Bremse BE2 14 Nm: dynamisch unkritisch
  (Motorträgheit überwiegt die über i ≈ 1 450 reduzierte Auslegerträgheit), von SEW bestätigen lassen.
  IMO-Adaption bleibt RF47 (Flansch 140, Welle 30×60).
- **Moment:** Last laut IMO-Auslegung 3,52 kNm, eigene Schätzung 1,6–2,0 kNm. Verfügbar
  215 Nm × 34 × Wirkungsgrad: bei η = 0,4/0,5/0,6 → 2,9/3,7/4,4 kNm (kurzzeitig mit 300 Nm
  4,1/5,1/6,1 kNm). Für die geschätzte Last reichlich, für 3,52 kNm **knapp** → Lastannahme
  3,52 kNm klären und Wirkungsgrad bei IMO erfragen. Momentbegrenzung im Umrichter auf
  ≤ 300 Nm Getriebeabtrieb (IMO-Hinweis, Adapterwelle ≥ 600 Nm).
- **Senken und Bremswiderstand:** 2-gängige Schnecken sind oft **nicht selbsthemmend**. Beim
  Senken treibt das Gewicht den Motor → Umrichter mit **Bremswiderstand** (bzw. Bremschopper).
- **Haltebremse:** 1,8 Nm × 1458 = 2,6 kNm ohne Reibung; mit Rückwärts-Wirkungsgrad 0,5
  genügen rechnerisch 1,2 Nm für 3,52 kNm. Ausreichend, aber mit wenig Reserve bei
  unbekanntem Wirkungsgrad → bei SEW höheres Bremsmoment der BE05 anfragen; Haltetest bei der
  Inbetriebnahme mit gefülltem Ausleger.
- **Lebensdauer:** 480 h Schwenkzeit; bei ca. 1 min J3-Bewegung je Verladung ≈ 29 000
  Verladungen. Mit der geplanten Verladezahl pro Jahr abgleichen.
- **IMO-Angebot 20023835 (04.11.2026):** Kit mit Motor AK8Z, Motorvariante **400 V Stern, 50 Hz**
  (1,75 A, passt zu MCX91A-0025; 230 V Dreieck/87 Hz bräuchte 3,05 A und bringt keine nutzbare
  Mehrdrehzahl, da IMO max. 1 1/min). **Achtung Auslass 3,7 m (03.11.):** Moment an J3 steigt über
  die bisherige Lastannahme 3,52 kNm (grob 3,5–4,5 kNm statisch, Massen aus der Konstruktion
  nachrechnen) → Lastfall bei IMO aktualisieren, Antrieb (215 Nm × 34 × η) und Bremse prüfen.
  BASF-Betrieb (50–60 Lkw/Tag) ≈ 300–500 h Schwenkzeit pro Jahr → 480 h reichen nur für den
  Prototyp; Lebensdauer für den Serienbetrieb bei IMO anfragen.
- **Ex-Schutz:** IP55 ohne Ex-Kennzeichnung. Liegt der Arm in einer Ex-Zone, ist ein Motor in
  ATEX-Ausführung nötig (Zoneneinteilung klären, Lastenheft N-06).

## J1 und J2 – Drehen am Haltepunkt / am Fallrohr

SEW-Angebot **426368452A** vom 18.09.2026 (Version A, Getriebe P5KG31), je Achse 1 Stück,
1.620,78 € netto, Lieferzeit ca. 4–6 Wochen.

| | Wert |
|---|---|
| Typ | **P5KG31-0004/N/S/0 MD071A CM3C71S-20A-D/PK/RH1M/SM1** |
| Planetengetriebe | P5KG31, **i = 4**, Ma_N 81 Nm, Ma_pk 132 Nm, **Verdrehspiel 5′**, IP65, Welle 22 × 36 mit Passfeder |
| Servomotor | CM3C71S (Synchron-Servo), nN 2000 1/min, **M0 6,5 Nm**, Mpk 19,5 Nm, I0 3,5 A, Imax 12,2 A, 400 V, IP65, S9 |
| Geber | **RH1M Resolver** (2-polig) – **kein Absolutwert** über mehrere Umdrehungen |
| Bremse | **keine** (kein /B.. in der Typenbezeichnung) |
| Temperatur | PK (PT1000) |
| Anschluss | SM1-Steckverbinder (SpeedTec) |
| Gewicht | 9,9 kg |

### Bewertung

- **Zahnradstufe (Angabe HETA):** Ritzel auf der Getriebeabtriebswelle, großer Zahnkranz um die
  Rohrleitung, **kein Schneckengetriebe**. Übersetzung i_Z = Zähne Zahnkranz ÷ Zähne Ritzel
  **offen**. Gesamtübersetzung = 4 × i_Z.
- **Zahnradstufe laut Zeichnung (30100-002 u. a.):** Ritzel Modul 2, **z = 48** (Ø 96, Bohrung
  22 E8, Passfeder 6 P9 – passt auf P5KG31-Welle), Zahnkranz Modul 2, **z = 127** (Ø 254,
  Breite 20, geteilt/offen mit 135 mm Öffnung). **i_Z = 2,65**, Gesamtübersetzung **10,6**.
- **Bewertung mit i_gesamt = 10,6 (kritisch):**
  - Moment am Gelenk nur ca. **63 Nm dauernd / 190 Nm Spitze**. Beschleunigen des Arms (J1
    grob 1 700 kg·m²) braucht bei 6 °/s in 2 s bereits ca. 90 Nm; Reibung der Drehgelenke und
    Wind kommen dazu.
  - **Trägheitsverhältnis** Last/Motor bei J1 grob 25 000–50 000 : 1 (J2 ca. 7 000–15 000 : 1,
    Rotorträgheit CM3C71S laut Datenblatt prüfen). Für eine stabile Servoregelung üblich ≤ ca.
    10–100 : 1 → Regelung praktisch nicht beherrschbar, Spiel verstärkt das Problem.
  - Motor läuft bei 6 °/s am Gelenk nur mit ca. 11 1/min.
  - Zahnkranz Modul 2 × 20 mm: bei 1 kNm Last grob 500 MPa Zahnfußspannung → für Windlasten
    zu schwach (genaue Nachrechnung nach DIN 3990 nötig).
  - Verzahnter Bereich ca. 296° (Öffnung ca. 64°) → **Verfahrbereich J1/J2 auf den verzahnten
    Bereich begrenzen** (J2 bisher ±170° = 340° → nicht möglich).
  → **Empfehlung:** Lastannahme J1/J2 festlegen und mit SEW neu auslegen: deutlich höhere
  Gesamtübersetzung (Richtwert ≥ 200, z. B. mehrstufiges Planetengetriebe größerer Baugröße)
  oder Schwenkantrieb wie bei J3; Zahnkranz festigkeitsmäßig nachrechnen bzw. größeres Modul.
- **Nicht selbsthemmend** (Stirnradstufe) → **Haltebremse am Servo notwendig**.
- **Moment:** 6,5 Nm × 4 × i_Z × ~0,92 → bei i_Z = 5/8/10: ca. 120/190/240 Nm dauernd,
  Spitze (Motor 19,5 Nm × 4 = 78 Nm am Getriebe) ca. 380/600/760 Nm. Für ca. 1 kNm Dauerlast (Wind, Reibung der
  Drehgelenke) wäre eine Gesamtübersetzung von ca. 170 nötig → mit bekanntem i_Z prüfen, ggf.
  Planetengetriebe mit größerer Übersetzung bei SEW anfragen (dreht der Motor dann auch näher
  an seiner Nenndrehzahl statt bei wenigen 100 1/min).
- **Spiel:** Ritzel/Zahnkranz hat Flankenspiel; ohne Schwerkraft-Vorspannung wirkt es in beide
  Richtungen → Ziel immer aus derselben Richtung anfahren oder verspanntes Ritzel; Rest gleicht
  Job 2 aus. Gelenkgeber am Zahnkranz würde das Spiel mitmessen.
- **Moment am Gelenk** = 6,5 Nm × 4 × 0,95 × i_S × Wirkungsgrad Schnecke. Bei i_S = 34:
  ca. 340–420 Nm dauernd, 1,0–1,3 kNm Spitze. Last: Beschleunigen gering (Trägheit J1 grob
  1 700 kg·m² → ca. 90 Nm für 6 °/s in 2 s), aber **Wind** (ca. 0,9 kNm bei 20 m/s, 1 m²,
  3 m Hebel) und **Reibung der Rohrdrehgelenke** unter Druck. → Lastannahme J1/J2 festlegen
  (wie 3,52 kNm für J3 an IMO) und nachrechnen.
- **Servo braucht Servoumrichter** (z. B. MOVIDRIVE, MOVI-C) – MOVITRAC classic kann ihn nicht
  betreiben. Passt zu Weg 1 (alle Achsen SEW mit Geberauswertung).
- **Resolver = nur inkremental über Umdrehungen:** nach jedem Einschalten **Referenzfahrt**
  (Endschalter/Referenznocken). Besser: bei SEW **Multiturn-Absolutwertgeber** statt RH1M
  anfragen, oder Absolutwertgeber am Gelenk als zweiten Geber am Umrichter.
- **Keine Bremse:** J1/J2 drehen um (fast) senkrechte Achsen, Schwerkraft wirkt kaum. Ohne
  Bremse kann Wind den Arm aber bei abgeschaltetem Antrieb (Not-Halt/STO) verdrehen, und die
  Schnecke hält nicht sicher → **Haltebremse** empfohlen, sofern der Schwenkantrieb nicht
  sicher selbsthemmend ist.
- **Spiel:** Planetengetriebe 5′ (am Gelenk ÷ i_S vernachlässigbar); Spiel des Schwenkantriebs
  zählt. Anders als bei J3 drückt keine Schwerkraft das Spiel auf eine Seite → Job 2
  (Nachmessen) gleicht aus.
- **Ex-Schutz:** IP65, kein Ex – wie bei J3 klären.

### Auslegungsvorschlag J1/J2 (Überschlag, Annahmen markiert)

**Anforderungen** (Annahmen **fett**, mit Konstruktion/Betreiber bestätigen):

| | J1 | J2 |
|---|---|---|
| Trägheit um die Achse | **ca. 1 700 kg·m²** | **ca. 500 kg·m²** |
| Geschwindigkeit / Beschleunigung | 6 °/s in 2 s → ca. 90 Nm | 6 °/s in 2 s → ca. 25 Nm |
| Reibung Rohrdrehgelenk unter Druck | **150 Nm** | **100 Nm** |
| Wind im Betrieb (15 m/s, cf 1,2) | ca. 0,5 kNm (**1,2 m², Hebel 2,6 m**) | ca. 0,2 kNm (**0,7 m², 1,6 m**) |
| Wind 20 m/s | ca. 0,9 kNm | ca. 0,3 kNm |
| **Auslegung Betrieb** (Summe × 1,5, Wind 15 m/s) | **ca. 1,15 kNm** | **ca. 0,5 kNm** |
| Halten bei Sturm 30 m/s × 1,5 (Parkstellung, Bremse) | ca. 3,2 kNm | ca. 1,1 kNm |

**Variante A (empfohlen): Schneckenschwenkantrieb wie J3 + Servo**
IMO WD-E (Größe von IMO bestätigen, Rohr/Drehgelenk durch die Hohlwelle wie bei J3) i_S = 34,
Servo CM3C71S mit Planetengetriebe P5KG31 **i = 10** statt 4, **mit Bremse**, Multiturn-
Absolutgeber. Gesamt i = 340: Motor 340 1/min bei 6 °/s, ca. 0,95 kNm dauernd / 2,0 kNm
Spitze am Gelenk, Trägheitsverhältnis J1 ca. 40 : 1, J2 ca. 10 : 1. Für J2 reichlich; für J1
bei 15 m/s knapp → Servo eine Baugröße größer oder Betrieb bis max. ca. 12–15 m/s Wind.
Halten im Sturm: IMO Mh max 11 kNm (bei WD-E 0223) reicht, Schnecke nahe Selbsthemmung + Bremse.
Vorteile: gleiche Bauteile wie J3 (Ersatzteile), hohe Übersetzung, verträgt Wind, geringes Spiel
durch vorgespannte Lager. Kippmoment (J1: ganzer Arm, J2: äußerer Teil) von IMO prüfen lassen
bzw. über die vorhandene Säulenlagerung (Pos. 28) abfangen.

**Variante B: Zahnkranz beibehalten**
Planetengetriebe i ≈ 70–100 (Gesamt 185–265) und Baugröße mit ≥ ca. 400 Nm am Abtrieb
(P5KG31 hat 81 Nm), Zahnkranz/Ritzel auf ≥ 1 kNm neu auslegen (Modul 3–4, breiter),
Bremse zwingend, Zahnspiel in beide Richtungen, Drehbereich durch die Öffnung auf ca. 296°
begrenzt. Mehr Konstruktionsaufwand bei schlechterem Ergebnis.

### Entscheidung 30.09.2026: Zahnkranz-Lösung der Konstruktion (kein IMO an J1/J2)

Auslegung innerhalb dieser Konstruktion (Ritzel z 48 / Zahnkranz z 127, Modul 2, SEW-Servo):

1. **Planetengetriebe mit größerer Übersetzung**, gleiche Baugröße P5KG31 (Anbau, Welle 22 mm
   bleiben): **i_P ≈ 40–50** (zweistufig, bei SEW verfügbare Übersetzung erfragen). Gesamt
   106–132. Trägheitsverhältnis J1 ca. 240–380 : 1, J2 ca. 70–110 : 1 (mit i_P = 4: 25 000 :
   1). Regelbarkeit mit SEW anhand der Trägheiten bestätigen lassen.
2. **Momentgrenze durch das Getriebe:** P5KG31 81 Nm / 132 Nm → am Gelenk ca. **210 Nm dauernd,
   340 Nm Spitze**. Zahnkranz dabei ca. 170 MPa Zahnfuß (Überschlag) – Momentgrenze im Umrichter
   auf diese Werte setzen, schützt Getriebe und Zahnkranz.
3. **Lastbudget J1 (ca. 210 Nm):** Beschleunigen mit sanfter Rampe (6 °/s in 4 s) ca. 45 Nm
   → für Reibung der Drehgelenke + Wind bleiben ca. 165 Nm. **Reibmoment am Prototyp messen**
   (Losbrech- und Drehmoment mit Drehmomentschlüssel/Federwaage am Hebel, mit Betriebsdruck).
   Wind: je nach Reibung nur leichter Wind zulässig → **Windgrenze für den Automatikbetrieb**
   festlegen (Windmesser, Verladung bei Überschreitung stoppen) oder Station windgeschützt.
4. **Haltebremse** am Servo (Zahnradstufe nicht selbsthemmend) und **Sturmsicherung** in der
   Parkstellung (Bolzen/Arretierung): Sturmlasten nicht über Bremse und Zahnkranz abstützen.
5. **Multiturn-Absolutgeber** statt Resolver (keine Referenzfahrt).
6. **Drehbereich** auf den verzahnten Bereich (ca. 296°) mit Abstand zur Öffnung begrenzen,
   Endschalter entsprechend; Grenzen in der Anlagendatei.
7. **Zahnspiel:** Zielposition immer aus derselben Richtung anfahren (Software/SPS), Rest über
   Job 2.

> ~~Entscheidung 30.09.2026: Variante 2 (m 3, b 30, z 18 / 85) wird umgesetzt~~ – **aufgehoben**, siehe unten.

### Stand 30.09.2026 (Konstruktion): Auslegung bleibt wie berechnet

Laut Konstruktion sind Servomotoren und Zahnräder berechnet und werden **vorerst unverändert
beibehalten**: CM3C71S + P5KG31 i = 4 (SEW-Angebot 426368452A, Resolver, ohne Bremse), Ritzel
z 48 / Zahnkranz z 127, Modul 2. Gesamtübersetzung **10,58**, am Gelenk ca. **63 Nm dauernd /
190 Nm Spitze** (Motorgrenze). Die Überschläge und Varianten oben bleiben als Hintergrund stehen.

In Software und Simulation (`vision/config/anlagen/heta_prototyp.yaml`) ist dieser Stand
eingetragen. Bei der Inbetriebnahme am Prototyp prüfen:

- **Rampen:** J1 Rampe 4 s auf 6 °/s (ca. 45 Nm bei grob 1 700 kg·m²), J2 2 s. Schleppfehler und
  Motorstrom beobachten; bei Stromgrenze Rampe verlängern.
- **Reibmoment** der Drehgelenke messen (mit Betriebsdruck) und mit den 63 Nm vergleichen.
- **Regelung:** Reglereinstellung mit SEW (großes Trägheitsverhältnis), Pendeln beim Anhalten
  beobachten.
- **Bremsen J1/J2:** Haltemoment gegen Wind in der Parkstellung prüfen, ggf. Arretierung.
- **Drehbereich** innerhalb des verzahnten Bereichs (ca. 296°).

### Getriebedatenblatt P5KG31-0004/N/S/0 MD071A (SEW, Angebotsposition .100)

| Größe | Wert | Größe | Wert |
|---|---|---|---|
| Übersetzung | i = 4, 1-stufig | Verdrehspiel | ≤ 5′ |
| Nenndrehmoment Ma_N | 81 Nm | Verdrehsteifigkeit | 11,07 Nm/′ |
| Spitzendrehmoment Ma_pk | 132 Nm | Kippsteifigkeit | 45 Nm/′ |
| **Not-Halt-Drehmoment Ma_es** | **185 Nm** | Massenträgheit | 0,883·10⁻⁴ kg·m² |
| Nenndrehzahl / Spitzendrehzahl | 2900 / 7200 1/min | Wirkungsgrad | 0,97 |
| Leerlaufdrehmoment | 1,4 Nm | Lebensdauer | ≥ 20 000 h, ED 60 % |
| Radialkraft Nenn / Spitze | 3650 / 4410 N | Getriebetemperatur max. | 90 °C |
| Axialkraft Spitze | 3510 N | **Umgebungstemperatur** | **−15 … +40 °C** |
| Abtriebswelle | Ø 22 mm, Passfeder | Schutzart / Schmierung | IP65, synth. Öl, lebensdauergeschmiert |

Ergänzend aus dem Angebot (Position .100):

| Getriebe | Wert | Motor CM3C71S-20A-D/PK/RH1M/SM1 | Wert |
|---|---|---|---|
| Zähnezahl | 4/1, Abtriebsdrehzahl max. 1800 1/min | Bemessungsdrehzahl nN | 2000 1/min |
| Bauform | M0 Universalbauform, Anschluss 270° ausrichtbar | M0 / Mpk | 6,5 / 19,5 Nm |
| Öl | SEW GearOil Poly 220 E1 (CLP PG 220) | I0 / Nennstrom / Imax | 3,5 / 3,32 / 12,2 A |
| Abtrieb | Welle 22 × 36 mit Passfeder, Zentrierung Ø 70, Lochkreis 85, 4 × Ø 6,6 | Betriebsart / max. Frequenz | S9 / 133 Hz |
| Dichtungen | FKM (Abtrieb), Premium Sine Seal FKM (Antrieb) | Wärmeklasse / Schutzart | 155 (F) / IP65 |
| Anstrich | RAL 9005 | Temperaturfühler | PK = 1 × PT1000 |
| Eintrieb | MD071A für CM3.71 | Anschluss | SM1-Steckverbinder SpeedTec (1/8-Umdrehung) – **nicht kompatibel mit alten CMP-Kabeln ohne SpeedTec** |
| | | Geber (Angebot) | RH1M Resolver 2-polig, Hohlwelle Ø 14, **ohne Absolutwert**, DC 7 V – Änderung auf Multiturn angefragt |
| | | Bremse (Angebot) | **keine** – Haltebremse angefragt |
| | | Rotorträgheit | **fehlt** – Motordatenblatt anfordern |

**Bewertung (07.10.2026):**
- **Moment:** Der Motor begrenzt, nicht das Getriebe: CM3C71S liefert am Getriebeabtrieb
  25 Nm dauernd / 76 Nm Spitze (Getriebe 81 / 132 Nm). Am Gelenk ca. **67 Nm dauernd /
  200 Nm Spitze** – wie bisher angenommen.
- **Not-Halt:** Beim Einfallen der Motorbremse darf am Getriebeabtrieb höchstens 185 Nm wirken →
  Bremsmoment × 4 < 185 Nm, also **Motorbremse ≤ ca. 45 Nm** (bei der SEW-Bremsenwahl angeben).
- **Ritzelkraft:** Zahnkraft am Ritzel Ø 96 bei 132 Nm ca. 2,9 kN (inkl. Radialanteil) < 3,65 kN
  zulässig – Ritzel möglichst nah am Getriebeflansch setzen (Lastangriffspunkt laut Katalog).
- **Spiel und Steifigkeit:** 5′ Getriebespiel ≙ 0,03° am Gelenk ≙ ca. 3 mm am Auslass; Verdrehung
  bei Spitzenmoment ca. 4 mm. Das Flankenspiel Ritzel/Zahnkranz kommt dazu; Job 2 gleicht aus.
- **Trägheit:** Lastträgheit am Motor J1 ca. 15 kg·m², J2 ca. 4,5 kg·m² – sehr groß gegenüber
  Motor und Getriebe (Getriebe 0,9·10⁻⁴ kg·m²); Rotorträgheit CM3C71S aus dem Motordatenblatt
  nachtragen, Regelbarkeit mit SEW klären (siehe Bewertung oben).
- **Temperatur: −15 °C laut Datenblatt, Anlage −20 °C** → bei SEW nachfragen (Tieftemperaturöl,
  Stillstandsheizung oder Einhausung).

**Festlegung 30.09.2026 (Geber/Bremse):** J1 und J2 bekommen statt Resolver einen
**Multiturn-Absolutwertgeber** (keine Referenzfahrt) und **beide eine Haltebremse**. J3 (Bestandsmotor mit Bremse BE05) bekommt ebenfalls einen
Multiturn-Absolutwertgeber. Anfrage an SEW: `hardware/anfrage_sew_geber_bremse.md`.

### SEW-Angebot 426368452B vom 12.10.2026 (Geber und Bremse geändert)

| | Pos. 01 – J1 | Pos. 02 – J2 |
|---|---|---|
| Typ | P5KG31-0004/N/S/0 **HN14.01** CM3C71S-20A-N/BK/DI/PK/**AK0Z**/SD1 | P5KG31-0004/N/S/0 **MD071A** CM3C71S-20A-D/BK/DI/PK/**AZ2Z**/SD1 |
| Geber | **AK0Z Multiturn-Sicherheitsgeber**, SIL 2 / PL d (inkrementelle Schnittstelle); absolut Singleturn 12 Bit + Multiturn 12 Bit; sichere Auswertung nur mit SEW-Sicherheitsoption CS..A | **AZ2Z Multiturngeber**, nicht sicherheitsgerichtet; absolut Singleturn 13 Bit + Multiturn 16 Bit |
| Bremse | BK1 Permanentmagnetbremse 24 V DC, **16 Nm**, 0,72 A, BMV5 | wie J1 |
| Anschluss | **Einkabeltechnik MOVILINK DDI**, SD1 M23 Hybridstecker gewinkelt (SpeedTec) | wie J1 |
| Motoradapter | HN14.01 (Klemmring, Welle 24 mm, Flansch 120) | MD071A |
| Verdrehspiel | 4′ | 5′ |
| Gewicht / Lieferzeit | ca. 13 kg / 4–6 Wochen | ca. 11 kg / 4–6 Wochen |
| Preis netto | 2.217,00 € | 2.101,34 € |

**Bewertung:**
- Absolutwertgeber und Haltebremse wie angefragt. Multiturnbereich reicht weit (J1/J2 brauchen
  ca. 9 Motorumdrehungen); Auflösung am Gelenk < 0,005°.
- **Bremse 16 Nm:** × 4 = 64 Nm am Getriebe < Not-Halt-Moment 185 Nm ✓. Haltemoment am Gelenk
  ca. 164 Nm – entspricht Wind von nur ca. 8–9 m/s (Annahme 1 m², 3,7 m) → für Sturm
  **mechanische Arretierung in der Parkstellung** vorsehen.
- **J1 und J2 unterschiedlich** (Sicherheitsgeber und anderer Adapter nur an J1). Sicherheitsgeber
  nützen nur mit sicherer Auswertung (CS..A im Umrichter, PROFIsafe zur F-CPU), z. B. für sichere
  Geschwindigkeit/Position (SLS, SLP). Nach Risikobeurteilung entscheiden: beide gleich (AK0Z oder
  AZ2Z). Maßblätter prüfen, ob Adapter HN14.01 mechanisch zum Ritzel/Anbau J1 passt.
- **MOVILINK DDI** setzt SEW-Umrichter **MOVI-C** voraus; Hybridkabel von SEW (Kabelumfang Peter).
- **Noch offen aus der Anfrage:** J3 (Geber am DRN80M4), Umrichter für drei Achsen, Empfehlung
  Positionierung SPS/Umrichter, Temperatur −20 °C (Getriebe −15 °C), Ex-Schutz, Rotorträgheit
  (Datenblatt), Geberdatenblätter.

**Getriebedatenblätter zu Angebot 426368452B (Pos. .100 J1 / .200 J2):**

| | J1: P5KG31-0004/N/S/0 **HN14.01** | J2: P5KG31-0004/N/S/0 **MD071A** |
|---|---|---|
| Motoranbau | Klemmring-Adapter (HN), Adapterwelle Ø 24, max. Einstecktiefe 50, Flansch 120 □ / Zentrierung 110 / TK 130 / M8 | Direktanbau MD071A für CM3.71, Adapterwelle Ø 22 |
| Motor | CM3C71S-20A-**N** (Welle für Adapter) | CM3C71S-20A-**D** (Direktanbau) |
| Verdrehspiel | **≤ 4′** | ≤ 5′ |
| Verdrehsteifigkeit | 10,94 Nm/′ | 11,07 Nm/′ |
| Massenträgheit Getriebe | 1,775·10⁻⁴ kg·m² | 0,883·10⁻⁴ kg·m² |
| Masse Getriebe / Antrieb gesamt | 4,59 kg / ca. 13 kg | 4,02 kg / ca. 11 kg |
| gleich | Ma_N 81 Nm, Ma_pk 132 Nm, Not-Halt 185 Nm, η 0,97, −15 … +40 °C, IP65, Abtrieb Ø 22 × 36 | |

**Entscheidung 15.10.2026: kein Sicherheitsgeber.** J1 wird wie J2 ausgeführt (AZ2Z, MD071A) – bei SEW angefragt.

Der andere Adapter an J1 hängt vermutlich am Sicherheitsgeber AK0Z (Motorvariante „N“ statt
Direktanbau „D“) – bei SEW bestätigen lassen. Folge: J1-Antrieb ist länger und ca. 2 kg schwerer;
Anbau und Freigängigkeit mit den Maßblättern (Links im Angebot) prüfen.

### SEW-Angebot 426533683 vom 16.10.2026 (J3-Getriebemotor und Umrichter)

| Pos. | Typ | Preis netto | Lieferzeit |
|---|---|---|---|
| 01 J3 | **RF47 DRN80M4/BE05/DI/KD1/TF/AK8Z** – wie Referenzmotor (i 42,87, 215 Nm, IM M1, Flansch 140, Welle 30 × 60, BE05 230 V AC, TF, IP55), neu: **Multiturngeber AK8Z** (16 Bit ST + 16 Bit MT) über MOVILINK DDI, Stecker KD1 M23 (Hybrid), Korrosionsschutz OS2, RAL 7031 | 1.754,14 € | 2–3 Wochen |
| 02 J3 | **MOVITRAC advanced MCX91A-0025-5E3-4-T00/001/DI/CSO/CFN/CMM** – 2,5 A / 0,75 kW, max. 3,75 A | 652,29 € | 1–2 Wochen |
| 03 J1+J2 | 2 × **MCX91A-0040-5E3-4-T00/001/DI/CSO/CFN/CMM** – 4 A / 1,5 kW, max. 6 A | 2 × 766,44 € | 1–2 Wochen |

Alle Umrichter: PROFINET (CFN), MOVILINK DDI, STO (CSO), Speichermodul CMM11A, EMV-Filter C2,
24-V-Netzteil integriert, IP20, −10 … +40 °C, **Applikationslevel 0 mit MOVIKIT „Velocity Drive“**.
SEW-Hinweis: „bitte Zubehör und Funktionalität der Umrichter prüfen“.

**Bewertung:**
- **J3-Motor passt**: gleiche Bauform und Abtrieb wie bisher → passt an die IMO-Adaption 07975 020.
  Damit ist der J3-Motor doppelt angefragt (SEW direkt und IMO) – nur einmal bestellen.
- **Funktion „Velocity Drive“ = Drehzahlregelung.** Die Positionierung muss dann die S7-1500 machen
  (Positionierachse mit Lageistwert vom Umrichter). Zu klären: Liefert der Umrichter mit diesem
  MOVIKIT den Absolutwert des Gebers per PROFINET (PROFIdrive-Telegramm mit Geberistwert), oder ist
  ein höheres Applikationslevel / MOVIKIT (z. B. Positionierung bzw. PROFIdrive) nötig?
- **Strom J1/J2:** Umrichter max. 6 A, Motor bis 12,2 A (Mpk 19,5 Nm). Spitzenmoment damit grob
  halbiert (ca. 11 Nm Motor ≈ 110 Nm am Gelenk statt 200 Nm). Für die Beschleunigung reicht das
  (ca. 45 Nm am Gelenk), die Reserve gegen Wind wird kleiner → größere Leistungsklasse anfragen
  oder bewusst akzeptieren.
- **Offen:** Bremswiderstand (J3 senkt, J1 bremst große Trägheit ab), Ansteuerung der
  230-V-AC-Bremse BE05 an J3, Hybridkabel MOVILINK DDI (SEW-spezifisch) als Option, J1-Servo
  noch mit Sicherheitsgeber angeboten (Änderung auf AZ2Z angefragt).

**Eigene Recherche (16.10.2026, SEW-Dokumentation, nur Suchauszüge):**
- **Velocity Drive (Level 0)** liefert per PROFINET 5 Prozessdaten: Status, Drehzahl, Fehler,
  Moment, Eingänge – **keinen Lageistwert**. Für die Positionierachse in der S7-1500 reicht das nicht.
  **MOVIKIT Positioning Drive** braucht **Applikationslevel 1** und liefert 8 PD mit Istposition.
  → Bei SEW Level 1 / Positioning Drive (oder PROFIdrive mit Geberistwert) nachfordern.
- **Bremschopper ist eingebaut** (Typschlüssel „-4-“ = 4-Quadranten mit Bremschopper).
  Der **Bremswiderstand (BW…) fehlt** im Angebot und muss mitbestellt werden; die Größe legt SEW fest.
- **CSO = nur STO** (PL d). SBC/sichere Bremse gibt es erst mit CSL/CSS (nicht nötig).
- **Bremse BE05 an J3:** Der Umrichter kann Bremsen ansteuern (Anschlussbilder BG/BGE/BMK).
  Laut Angebotsdetails (S. 4–5): neuer Motor mit Gleichrichter **BMKB1.5** im Klemmenkasten, DDI-Code
  DI0E00 = Bremsansteuerung motorextern oder umrichterintegriert, Bremsleitungen im Hybridstecker KD1.
  → Ansteuerung über den Bremsausgang des Umrichters (DB00) möglich, Anschluss nach SEW-Schaltbild
  (Inbetriebnahme/Schaltschrankbauer).
- **Strom J1/J2:** Die eigene Rechnung bleibt gültig (Umrichter 6 A gegenüber Motor 12,2 A).

**Auswertung Handbuch „MOVIKIT Positioning Drive, Velocity Drive“ (33350930/DE, 11/2025):**
- Velocity Drive: 5 PD, nur Drehzahlregelung (Betriebsart 200), **keine Istposition** (Kap. 4.3, 8.2).
- **Positioning Drive: Applikationslevel 1** (Kap. 3.4), 8 PD: PA Steuerwort, v, a, Verzögerung,
  Ausgänge, Modus, Zielposition (32 Bit); PE Status, v, Fehler, Moment, Eingänge, Modus,
  Istposition (32 Bit) in Anwendereinheiten (Kap. 8). Ruckzeit als Zusatz-PD (ms, nur im Stillstand
  ändern, Kap. 7.2.1).
- Betriebsart 400 absolut (Ziel auch während der Fahrt änderbar), 402–404 Modulo, 300/301 Referenz mit
  Offset per Parameter bzw. Feldbus, Software-Endschalter (Fehler E19.02), Bremsausgang DB00,
  Bremsentest FCB 21, TIA-Beispielprojekt im SEW-Online-Support (Suchbegriff „Movikit“).
- Keine Mehrachskoordination im Umrichter → **Synchronfahrt macht die SPS** durch Skalieren von
  v/a/Verzögerung je Achse und gleiche Ruckzeit (siehe `docs/schnittstelle.md`). Das passt zum
  bisherigen Konzept; statt Technologieobjekt „Positionierachse“ steuert die S7 die Umrichter über
  Prozessdaten.
- **Entscheidung:** 3 × Positioning Drive (Level 1) bei SEW nachfordern. Offen bei SEW: nur noch Level 1. Bremswiderstände legt der Schaltschrankbauer aus,
  Anwendereinheiten/Übersetzung in MOVISUITE (Inbetriebnahme).
- **Absolutlage nach Netz-Aus:** Die Multiturngeber zählen die Umdrehungen ohne Batterie, die Lage
  bleibt erhalten. Bereich 16 Bit MT = 65 536 Motorumdrehungen. Bedarf: J1 ±3,5 (±120° · 10,58),
  J2 ±4,1, J3 ±182 Umdrehungen (±45° · 1 457,6) → **kein Überlauf**. Nullpunkt bei der Inbetriebnahme
  einmal per Offset setzen (Betriebsart 301 bzw. Parameter), neu nur nach Motor- oder Geberwechsel
  oder einem Eingriff an Ritzel/Kupplung.

### SEW-Angebot 426368452D vom 16.10.2026 (aktuell, bestellfähig bis auf offene Punkte)

| Pos. | Typ | Preis netto |
|---|---|---|
| 01 J1 | P5KG31-0004 MD071A CM3C71S-20A-D/BK/DI/PK/**AZ2Z**/SD1 | 2.101,34 € |
| 02 J2 | wie J1 | 2.101,34 € |
| 03 J3 | RF47 DRN80M4/BE05/DI/KD1/TF/AK8Z | 1.754,14 € |
| 04 J3 | MCX91A-0025-5E3-4-T01/001/DI/CSO/CFN/CMM, Positioning Drive (Level 1) | 731,84 € |
| 05 J1+J2 | 2 × MCX91A-0040-5E3-4-T01/001/DI/CSO/CFN/CMM, Positioning Drive (Level 1) | 1.691,98 € |
| | **Summe** | **8.380,64 €** |

Entspricht der Anfrage (Herr Lay bestätigt Positioning Drive mit Level 1). Nicht enthalten:
Kabel (Längen fehlen), Bremswiderstände (Schaltschrankbauer), IMO-Schwenkantrieb und Adaption J3.

**Vor der Bestellung klären:**
- **Übersetzung J1/J2 (i = 4 × 2,65 = 10,6): angenommen ohne Rückfrage bei SEW (Entscheidung
  P. Schreiber, 26.10.2026).** Risiko bleibt (Trägheitsverhältnis, siehe Bewertung oben): bei der
  Inbetriebnahme Reglereinstellung mit kleinen Rampen beginnen, Schwingen und Überschwingen an den
  Stützpunkten prüfen; Abhilfe notfalls über flachere Rampen bzw. geringere Geschwindigkeit.
- Temperatur (Getriebe −15 °C, Anlage −20 °C): vorerst zurückgestellt (16.10.2026).
- Bremswiderstände und Kabellängen klärt HETA mit dem Schaltschrankbauer.
- **J3-Motor nur einmal bestellen** (auch bei IMO angefragt).

 (alles in einem Angebot)

| Pos. | Typ | Preis netto |
|---|---|---|
| 01 J1 | P5KG31-0004 **HN14.01** CM3C71S-20A-N/BK/DI/PK/**AK0Z**/SD1 (Sicherheitsgeber, Verdrehspiel 4′) | 2.217,00 € |
| 02 J2 | P5KG31-0004 **MD071A** CM3C71S-20A-D/BK/DI/PK/**AZ2Z**/SD1 (Verdrehspiel 5′) | 2.101,34 € |
| 03 J3 | RF47 DRN80M4/BE05/DI/KD1/TF/AK8Z | 1.754,14 € |
| 04 J3 | MCX91A-0025-5E3-4-**T01**/001/DI/CSO/CFN/CMM mit **Applikationslevel 1** (Positioning Drive) | 731,84 € |
| 05 J1+J2 | MCX91A-0040-5E3-4-T01/001/DI/CSO/CFN/CMM mit Applikationslevel 1 – **nur 1 Stück** | 845,99 € |
| | **Summe** | **7.650,31 €** |

Lieferzeit Servos 4–6 Wochen, J3 2–3 Wochen, Umrichter 1–2 Wochen. Bremsen J1/J2 mit Gleichrichter
BMV5, J3 BMKB1.5. Kabel bietet SEW an, sobald die Längen bekannt sind.

**Prüfung:**
- **Pos. 05: nur 1 Umrichter** für J1 und J2 – es werden **2** gebraucht (je Achse einer).
- **J1 noch mit Sicherheitsgeber AK0Z und Adapter HN14.01.** Herr Lay schreibt, AZ2Z gebe es nicht als
  Sicherheitsgeber und DDI mit MD071A sei nicht realisierbar – Missverständnis: Wir wollen J1
  **ohne** Sicherheitsgeber, also genau wie Pos. 02 (die mit MD071A, DDI und AZ2Z angeboten ist).
- Positioning Drive: Applikationslevel 1 ist enthalten, im Datenfeld steht weiterhin „MOVIKIT 001 –
  Velocity Drive 5PD“ → bestätigen lassen, dass Positioning Drive freigeschaltet ist.
- Mit beiden Korrekturen: 2 × 2.101,34 + 1.754,14 + 731,84 + 2 × 845,99 ≈ **8.380,64 €** netto.

 (Überschlag, Zahnfuß vereinfacht nach Lewis/ISO 6336, YFa·YSa)

| Variante | Modul / Breite | Ritzel / Kranz | i_Z | Achsabstand | Gelenk dauernd / Spitze (P5KG31 81/132 Nm) | Zahnfuß Ritzel dauernd / Spitze |
|---|---|---|---|---|---|---|
| Ist | m 2 / 20 | z 48 / 127 | 2,65 | 175 | 210 / 340 Nm | ca. 165 / 270 MPa |
| 1: nur Ritzel kleiner | m 2 / 20 | z 24 / 127 | 5,29 | 151 | Zahnkranz begrenzt auf ca. 200–250 Nm | bei vollem Moment ca. 350 / 570 MPa – zu hoch |
| **2: beide neu (Empfehlung)** | **m 3 / 30** | **z 18 / 85** | **4,72** | **154,5** | **370 / 605 Nm** | **ca. 145 / 235 MPa** |

- Variante 2: Kranz Ø 255 (Kopfkreis ca. 261, wie bisher), Ritzel Ø 54 auf Welle 22 mm mit
  Passfeder (Rand über Nut ca. 9 mm), z 18 ohne Unterschnitt. Ritzel 42CrMo4 vergütet,
  Kranz C45/42CrMo4 vergütet. Motorkonsole für Achsabstand 154,5 mm mit Langlöchern zum
  Einstellen des Flankenspiels.
- Planetengetriebe dann **i_P ≈ 20–25** (Gesamt ca. 95–118).
- Endgültige Nachrechnung (Zahnfuß, Flanke, statisch) durch die Konstruktion nach ISO 6336 /
  DIN 3990, z. B. mit KISSsoft.

**Maße Variante 2 (Startwerte für die Konstruktion):**

| | Zahnkranz | Ritzel |
|---|---|---|
| Modul / Zähne | 3 / 85 | 3 / 18 |
| Teilkreis / Kopfkreis / Fußkreis | 255 / 261 / 247,5 mm | 54 / 60 / 46,5 mm |
| Zahnbreite | 30 mm | 35 mm (etwas breiter als der Kranz) |
| Innenkontur | wie bisher: Öffnung 135 mm, R 67,5, Lochkreis R 74,5, Bohrungen Ø 11 | Bohrung 22 E8, Nut 6 P9, 13,8 +0,1 |
| verzahnter Bereich | ca. 294° (Lücke ca. 66°) | – |
| Achsabstand | 154,5 mm (Langlöcher für Flankenspiel ca. 0,1–0,2 mm) | |
| Werkstoff | C45 oder 42CrMo4 vergütet | 42CrMo4 vergütet |
| Verzahnungsqualität | DIN 3962 Q8–9 reicht (langsam) | |
