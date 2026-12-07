# KA Wertpapiere Board
Stand: 07.12.2026 · Status: 🚀 aktiv

## 🎯 Ziel
Lern-Pinnwand im TaskCards-Stil für die Klassenarbeit Wertpapiere (LF 8, Herr Brecht): Lernkarten mit Erklärungen, interaktive Übungen aus den Arbeitsblättern und dem Musterbuch, Schwedenrätsel und Karteikarten. Fertig, wenn alle KA-Themen abgedeckt sind und das Board am Handy läuft.

## 📍 Stand
48 Karten in 6 Themenspalten, Fortschritt wird im Browser gespeichert. Läuft als privates Claude-Artifact und über GitHub.

## ✅ Offene Aufgaben
### Jetzt
- [ ] Pfandbrief-Aufgabe (Musterbuch S. 13, Nr. 5) mit Lösungsteil abgleichen (gesetzt: 5)
- [ ] Tageszählung Renditerechnung mit Herrn Brecht abgleichen (Kauf- bis Verkaufsdatum vs. Valuta)
### Danach
- [ ] Weitere Musterbuch-Seiten als Karten ergänzen
### Später / Ideen
- [ ] Die 2 fehlenden Begriffe im Schwedenrätsel finden

## ✔️ Erledigt
- 07.12.2026 – Board gebaut (Aktien, Kapitalerhöhung, Anleihen, Risiken, Rendite, Spiele), Musterbuch S. 13/25/29 eingearbeitet

## 🧭 Entscheidungen
- 07.12.2026 – Ein einzelnes HTML ohne Bibliotheken, damit es überall läuft (Artifact, GitHub, lokal).
- 07.12.2026 – Repo unter 4rc9cj8c88-design (privat), nicht unter Brüll GmbH/Lumio.

## ❓ Offene Fragen an Miko

## 🗺️ Wo liegt was
- Ordner: `~/Desktop/Privat/Berufsschule/Schule/KA Wertpapiere Brecht/Wertpapiere-Board`
- `board.html` = Quelle (wird so auch als Claude-Artifact veröffentlicht: https://claude.ai/artifact/P62u1Zm37YZ85yoSuCG9Gy)
- `index.html` = für GitHub, wird mit `./build.sh` aus `board.html` erzeugt. Nach jeder Änderung an `board.html` neu bauen.
- Unterlagen (PDFs) liegen eine Ebene höher im KA-Ordner, nicht im Repo.
