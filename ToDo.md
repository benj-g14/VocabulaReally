# ToDo

## Gedanken
- Keine Web-App — direkt mit Android-App-Development starten, um App-Entwicklung zu üben (30.11.2026)
- Die App soll sprachunabhängig sein — das Grundkonzept der Vokabeln, die man wirklich braucht, soll auf alle Sprachen übertragbar sein (30.11.2026)
- Später eine Community aufbauen, wie bei KnowUnity oder Quizlet (30.11.2026)
- Die App braucht ein Maskottchen, wie bei Duolingo (30.11.2026)
- Es soll ein Allrounder werden — nicht zu kompliziert aufgebaut, aber auf viele Bedürfnisse angepasst (30.11.2026)
- Tagliche Aufgaben (dailies), wie bei Chess.com (30.11.2026)
- Kein echter KI-Chatbot, sondern ein Algorithmus, der aktuelle Themen benutzt, um Vokabeln zu erstellen, die auf den Benutzer angepasst sind (30.11.2026)
- Best-Practices von Tech-Influencern — anwendbar auf die App (30.11.2026):
  - Mikrointeraktionen: Swipe Actions (Karteikarten: rechts = richtig, links = falsch), Particle Feedback (Feier-Moment nach Lerneinheit), Progress Indicators, Empty States (keine eigenen Vokabeln), Input Feedback, Skeleton Loading, Theme Switching, Hold to Confirm (beim Löschen)
  - Zeigarnik-Effekt: App öffnet direkt beim ungeschafften Lernstatus, konkretes Benennen des Ungeschafften, pro Session eine Sache abschließen, offene Schleife als Cliffhanger
  - Formulare: Buttons während des Sendens deaktivieren, Validierung erst nach Verlassen des Feldes, klare Button-Beschriftungen, nur notwendige Daten
  - Layout: Touch Targets groß genug, Dark Mode flackerfrei (Theme vor Render), Aspect Ratio für Bilder, Fehlerzustand mit Retry-Button
  - Barrierefreiheit: Content Descriptions, Farbkontrast, Tastatur/Fokus
  - Performance: LazyColumn für Vokabel-Listen, Bilder komprimieren, Caching (später Room), bewusste Bibliotheksauswahl
  - Page Transitions: im Prototyp einfach und tastenfreundlich, später üppigere Choreografie
  - Typografie: Aloe-Font als Open-Source-Vorschlag prüfen
- Zwei Lernmodi, die Nutzer wählen können (30.11.2026):
  - Modus „unterwegs ohne Tippen" — schnelle Antworten ohne Tastatur (z.B. Multiple-Choice / Swipe)
  - Modus „zu Hause mit Tippen" — ausführlicheres Lernen mit Tippaktivitäten
  - Grund: Verteilung der Arbeit und Beibehaltung des Abrufcharakters
- Lerninhalte sollen mehr als nur das Wort bieten: Bilder, Beispielsätze und Kontext (30.11.2026)

## Entschieden
- Vokabelquellen: Mix (kuratierte Basislisten + KI-Vorschläge aus aktuellen Themen + eigene Einträge)
- Lernmethode: Mix aus Spaced Repetition (Lernkern) + Gamification (Punkte, Streaks)
- Plattform: Android (erstmal nur Android, keine Web-App)
- Sprache: Kotlin
- UI-Framework: Jetpack Compose
- Sprachunabhängig: Datenmodell wird für beliebige Sprachenpaare gebaut
- App-Größe: max. 10 MB Download-Größe als Limit (Barrierefreiheit/Zugang)

## Noch zu klären
- KI/Algorithmus-Anbindung: wie genau der Algorithmus Vokabeln aus aktuellen Themen erzeugt und wie die Kosten/Technik aussehen (erst später, für Prototyp nicht nötig)
- Prototyp-Umfang festlegen

## Prototyp (Vorschlag — noch nicht bauen)
- ~50–100 kuratierte Alltags-Vokabeln (Supermarkt, Arzt, Alltag …)
- Karteikarten + Multiple-Choice-Quiz
- Einfaches SRS (Wörter kommen in Abständen wieder)
- Punkte/Streak für Motivation
- Eigene Wörter hinzufügen
- Fortschritt lokal auf dem Gerät (Android-Datenbank, z.B. Room)

## Später / Ideen
- Algorithmus erzeugt Vokabeln aus aktuellen Themen, angepasst auf den Benutzer
- Community aufbauen (KnowUnity/Quizlet-Style)
- Maskottchen als Markenbotschafter und Motivationshilfe
- Allrounder-Konzept: für viele Bedürfnisse anpassbar, trotzdem einfach aufgebaut
- Tagliche Aufgaben (dailies) wie bei Chess.com
- Backend + Benutzerkonten statt lokale Daten
- Audio/Aussprache (Text-to-Speech)
- Import aus Anki / CSV
