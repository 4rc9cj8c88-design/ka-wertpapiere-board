# KA Wertpapiere Board
Stand: 07.12.2026 · Status: 🚀 aktiv

## 🎯 Ziel
Lern-Pinnwand im TaskCards-Stil für die Klassenarbeit Wertpapiere (LF 8, Herr Brecht): Lernkarten mit Erklärungen, interaktive Übungen aus den Arbeitsblättern und dem Musterbuch, Schwedenrätsel und Karteikarten. Fertig, wenn alle KA-Themen abgedeckt sind und das Board am Handy läuft.

## 📍 Stand
Lern-App im Sparbank-Stil der LF-7-Vorlage aus TaskCards: Seitenleiste, Themenseiten mit „Lernen & Merken“ und „Aufgaben zum Üben“, Fortschrittsplan, Mini-Klassenarbeit mit Note, Merkblatt. 35 Aufgaben inkl. 3 Zufallsaufgaben und Musterbuch. Läuft über GitHub Pages (öffentlich) und als privates Claude-Artifact.

## ✅ Offene Aufgaben
### Jetzt
- [ ] Pfandbrief-Aufgabe (Musterbuch S. 13, Nr. 5) mit Lösungsteil abgleichen (gesetzt: 5)
- [ ] Tageszählung Renditerechnung mit Herrn Brecht abgleichen (Kauf- bis Verkaufsdatum vs. Valuta)
### Danach
- [ ] Weitere Musterbuch-Seiten als Karten ergänzen
### Später / Ideen
- [ ] Die 2 fehlenden Begriffe im Schwedenrätsel finden

## ✔️ Erledigt
- 07.12.2026 – Warm-up „ABC der Aktiengesellschaften“ entfernt (Miko: nicht KA-relevant)
- 07.12.2026 – Quellen bei allen Karten als Dateiname + Seite (eigene Übungen als „Eigene Übung zu …“ gekennzeichnet)
- 07.12.2026 – Paragrafen-Aufgabe ersetzt durch „Welches Recht nutzt der Aktionär?“ (Situationen), § aus Lernkarten, Merkblatt und Karteikarten entfernt
- 07.12.2026 – Umbau auf Sparbank-Stil (Vorlage: „Rechnungswesen LF 7 – Klassenarbeitsvorbereitung“ aus TaskCards), neu: Zufallsaufgaben Bezugsrecht/Rendite/Kursrichtung, Fortschrittsplan, Mini-Klassenarbeit, Merkblatt
- 07.12.2026 – Design an echtes TaskCards-Board angepasst (Inhalt auf den Karten statt Popup), Repo öffentlich + GitHub Pages
- 07.12.2026 – Board gebaut (Aktien, Kapitalerhöhung, Anleihen, Risiken, Rendite, Spiele), Musterbuch S. 13/25/29 eingearbeitet

## 🧭 Entscheidungen
- 07.12.2026 – Paragrafen müssen für die KA nicht gekonnt werden (Miko). Keine Aufgaben, die Paragrafen abfragen; § höchstens als Randinfo.
- 07.12.2026 – Ein einzelnes HTML ohne Bibliotheken, damit es überall läuft (Artifact, GitHub, lokal).
- 07.12.2026 – Repo unter 4rc9cj8c88-design, nicht unter Brüll GmbH/Lumio.
- 07.12.2026 – Repo öffentlich, weil GitHub Pages im kostenlosen Tarif nur mit öffentlichen Repos geht. Musterbuch-Aufgaben bleiben trotzdem drin (Miko: „ist mir egal“). Seite hat noindex.
- 07.12.2026 – Layout wie die LF-7-Lern-App aus TaskCards (Sparbank-Design, Logo von dort übernommen). Der erste TaskCards-Link war der falsche; das TaskCards-Pinnwand-Design ist damit ersetzt.
- 07.12.2026 – Mini-Klassenarbeit mit linearem Notenschlüssel wie in der Vorlage (100 % = 1,0, 0 % = 6,0); Textaufgaben zählen dort nicht.

## ❓ Offene Fragen an Miko

## 🗺️ Wo liegt was
- Ordner: `~/Desktop/Privat/Berufsschule/Schule/KA Wertpapiere Brecht/Wertpapiere-Board`
- `board.html` = Quelle (wird so auch als Claude-Artifact veröffentlicht: https://claude.ai/artifact/P62u1Zm37YZ85yoSuCG9Gy)
- Webseite: https://4rc9cj8c88-design.github.io/ka-wertpapiere-board/
- `index.html` = für GitHub, wird mit `./build.sh` aus `board.html` erzeugt. Nach jeder Änderung an `board.html` neu bauen.
- Unterlagen (PDFs) liegen eine Ebene höher im KA-Ordner, nicht im Repo.
