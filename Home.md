# Aufgabe 1 
## a)

Die „Demo Demo“ Gym App soll Nutzer beim Planen und Tracken ihres Workouts unterstützen. Die App besteht aus folgenden Screens:

* Login/Registration Screen (Firebase Auth)

* Dashboard/Home (Übersicht Workouts, Nutzername/Profil)

* Workout Tracking Screen (Trainingseinheit starten, Sensorik für Wiederholungen)

* Workout History Screen (ältere Trainings, gespeichert in Firestore)

* Settings/Profile (Profilbild ändern, Account verwalten)


Alle Funktionalitäten:

* Login/Registrierung (Authentifizierung)

* Trainingsdaten per Sensor (z.B. Schrittzähler, Gyrosensor für Wiederholungen) erfassen

* Workouts speichern und laden (Firestore)

* Historie anzeigen und auswerten

* Accountverwaltung

## b) Technische Anforderungen:

* Persistente Storage: Firebase Firestore zum Speichern der Trainingsdaten

* Authentifizierung: Firebase Auth (Registrierung/Anmeldung)

## c) Testplan (Anwendungsfälle als Testfälle):

* Registrierung/Anmeldung: Nutzer legt Account an, kann sich einloggen.

* Workout starten: Sensor wird erkannt und zählt Wiederholungen korrekt.

* Workout speichern: Training wird in Firestore korrekt abgelegt.

* History anzeigen: Trainings werden aus Firestore geladen und angezeigt.

* Logout: Nutzer wird ausgeloggt und kann sich mit neuem Passwort anmelden.


# Aufgabe 2: Lösungskonzept erarbeiten

## a) Entwicklungsrahmen

* Framework: React Native mit Expo (für einfache Nutzung von Sensoren und Firebase)

* App-Typ: Hybrid-App, als APK und iOS App baubar.

* Wichtige Komponenten:

* AuthScreen (Login/Register)

* MainScreen (Navigation)

* WorkoutScreen (Sensorintegration und Tracking)

* HistoryScreen (Firestore Laden/Anzeige)

* SettingsScreen

## b) Technische Umsetzung:

* Aktor/Sensor: Schrittzähler und Gyrosensor werden über Expo-SDK angesprochen, Events wie Bewegungen/Wiederholungen werden gezählt.

* Persistente Speicherung: Trainingsdaten werden strukturiert als Dokumente in Firebase Firestore gespeichert. Jeder Nutzer hat eigene Workouts.

* Authentifizierung: Nutzerregistrierung und Login laufen über Firebase Auth. Optional Google/Apple Login möglich.

* Local Storage: Für Zwischenspeicherung offline (AsyncStorage von React Native)
