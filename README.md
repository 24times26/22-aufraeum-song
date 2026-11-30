# 🎵 Aufräum-Song

**Tür 22** im App-Adventskalender [24times26](https://github.com/24times26/mng-overview) · Dienstag, 22. Dezember 2026 · Lifehelp

> Die Musik läuft, alle räumen auf, bis sie stoppt.

## MVP / PoC

- [x] Dauer 3–10 Min wählen
- [x] Generierte fröhliche Musik (WebAudio-Sequencer)
- [x] Musik stoppt zufällig: alle frieren ein, Runde zählt
- [x] Punkte pro Kind, grosse Knöpfe

**Fertig, wenn** Kinder können damit selbständig eine Aufräumrunde spielen.

## Optionale Ziel-Funktionen

- [ ] Aufgabenkarten («alle Lego»)
- [ ] Eigene Musik
- [ ] Belohnungs-Sticker
- [ ] Vorher/Nachher-Foto

## Rahmen

- Eine einzelne `index.html`, kein Build-Schritt, läuft im Handy-Browser
- Daten nur lokal (localStorage oder URL), kein Login, kein eigener Server
- Max. 2h aktives Prompting · geschätzt 1h
- Technik: web · Risiko: Keine Musik von Streamingdiensten
- Ähnlichster bekannter Titel: 25% Joon (Kinder-Aufgaben-Spiel)

## Bauen

Den Inhalt von [`PROMPT.md`](PROMPT.md) in Claude, ChatGPT oder ein anderes Modell geben und das Ergebnis als `index.html` speichern.

## Log

- Modell(e): Vibe Code (mistral-large-4-0), umgesetzt auf Basis von PROMPT.md
- Aktive Prompting-Zeit: 1 Session
- Von Hand korrigiert: nein
- Bester Prompt: PROMPT.md unverändert
- Link: https://24times26.github.io/22-aufraeum-song/
