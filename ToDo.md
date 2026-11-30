# ToDo

## Gedanken
- Keine Web-App — direkt mit Android-App-Development starten, um App-Entwicklung zu üben (30.11.2026)
- Die App soll sprachunabhängig sein — das Grundkonzept der Vokabeln, die man wirklich braucht, soll auf alle Sprachen übertragbar sein (30.11.2026)
- Später eine Community aufbauen, wie bei KnowUnity oder Quizlet (30.11.2026)
- Die App braucht ein Maskottchen, wie bei Duolingo (30.11.2026)
- Es soll ein Allrounder werden — nicht zu kompliziert aufgebaut, aber auf viele Bedürfnisse angepasst (30.11.2026)
- Tagliche Aufgaben (dailies), wie bei Chess.com (30.11.2026)
- Kein echter KI-Chatbot, sondern ein Algorithmus, der aktuelle Themen benutzt, um Vokabeln zu erstellen, die auf den Benutzer angepasst sind (30.11.2026)

## Entschieden
- Vokabelquellen: Mix (kuratierte Basislisten + KI-Vorschläge aus aktuellen Themen + eigene Einträge)
- Lernmethode: Mix aus Spaced Repetition (Lernkern) + Gamification (Punkte, Streaks)
- Plattform: Android (erstmal nur Android, keine Web-App)
- Sprache: Kotlin
- Sprachunabhängig: Datenmodell wird für beliebige Sprachenpaare gebaut

## Noch zu klären
- UI-Framework: Jetpack Compose (moderne, empfohlene Android-UI-Bibliothek) — noch nicht endgültig bestätigt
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
