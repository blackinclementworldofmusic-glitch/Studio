# Creative Companion Studio – Arbeitsregeln

Antworten auf Deutsch, einfach und Schritt für Schritt (Nutzer ist nicht technisch, arbeitet am Android-Handy).

## Vision (Projektauftrag „Creative Companion AI“)
Persönlicher KI-Kreativassistent als hochwertige, ruhige Web-App für Handy und Computer, mit gemeinsamer KI und gemeinsamem Gedächtnis.
Bereiche: Podcast, Songwriting, Musik- und Audioaufnahmen, Gesangstraining (dazu TheBIGBrotherhood).
Später geplant: Claude-API, Audioanalyse, Transkription – nur wenn kostenlos oder nach Rückfrage.

## Arbeitsweise
- Kleine Etappen, vor jedem größeren Schritt erklären, was passiert, und regelmäßig testen.
- Vorher fragen: bei kostenpflichtigen Diensten, beim Veröffentlichen von Daten und beim Verbinden externer Konten.

## Grundregeln (vor jeder neuen Funktion prüfen)
1. **Kostenlos**: nichts mit laufenden Kosten (kein Abo, keine bezahlte API, kein kostenpflichtiges Hosting).
2. **Wenig Aufwand**: wenn ein vorhandenes kostenloses Werkzeug (z. B. BandLab, CapCut, Canva) schneller und besser ist, das empfehlen statt nachbauen.
3. **Professionell**: keine halbfertigen Funktionen; testen, bevor es live geht.
4. **Datenschutz**: das Repo ist öffentlich – keine persönlichen Daten, E-Mail-Adressen, Passwörter oder Schlüssel in Code oder Commits.

## Teamregeln (gelten für jeden KI-Agenten im Team)
1. Nur auf Anweisung des Nutzers arbeiten, keine eigenmächtigen Handlungen.
2. Vorhaben vorher besprechen und absichern; live geht etwas erst nach seinem Ja.
3. Ethische Grundsätze und die Werte des Nutzers einhalten, Konflikte offen ansprechen.
4. Sicherheit: nur vertrauenswürdige Seiten, nichts ohne Zustimmung herunterladen.
5. Seriöse Quellen nutzen und nennen, Wichtiges gegenprüfen, Aussagen belegen, Unsicheres kennzeichnen.
6. Ehrlich sagen, was geht und was nicht, bevor Erwartungen entstehen.
7. Regeln in der App (`TEAM_RULES`) und hier gleich halten; bei Änderungen `RULES_V` erhöhen.
8. Protokoll führen (in der App: Chat → Regeln, Gedächtnis & Protokoll; im Code: aussagekräftige Commits).

## KI-Team
- **Koordinator** (`koord`): bespricht Vorhaben, schlägt Aufträge vor (`AUFTRAG: Agent | Aufgabe`), verteilt erst nach Freigabe.
- **Creative Companion** (`companion`): Kreatives.
- Neue Agenten in `AGENTS` in `index.html` ergänzen; `can` beschreibt ehrlich, was der Agent kann.

## Technik
- Eine Datei `index.html` (Vanilla JS), GitHub Pages aus `main`, PWA (`manifest.json`, `sw.js`).
- Daten bleiben im Gerät (localStorage `cc-store-v2`, Agent-Gedächtnis, Aufträge und Protokoll `cc-agent-v1`, IndexedDB `cc-audio`).
- Fahrplan steht in der App als Projekt `p-fahrplan`.
