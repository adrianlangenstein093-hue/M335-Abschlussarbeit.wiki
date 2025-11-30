# PeakLog – Testplan
## 1. Ziel

Überprüfung der zentralen Funktionen der PeakLog App (Login, Datenhaltung, Sensorik, Workflows).
Die Tests validieren, ob die App wie erwartet nutzbar ist und alle Anforderungen des Moduls erfüllt.

## 2. Testumgebung

Android Smartphone

Expo EAS Build (Release APK)

Internetverbindung aktiv

Firebase Projekt eingerichtet

Testnutzer vorhanden

## 3. Testfälle
### ## TC01 – Registrierung

Ablauf

App starten

„Registrieren“ wählen

Username / E-Mail / Passwort eingeben

Absenden

Erwartet

Neuer Account wird erstellt

Nutzer wird automatisch eingeloggt

Home Screen erscheint

Ergebnis
Bestanden.

### TC02 – Login

Ablauf

App starten

E-Mail + Passwort des Testnutzers eingeben

Login drücken

Erwartet

Login erfolgreich

Home Screen sichtbar

Ergebnis
Bestanden.

### TC03 – Passwort ändern

Ablauf

In „Settings“ gehen

Altes Passwort eingeben

Neues Passwort eingeben

Speichern

Erwartet

Reauth funktioniert

Passwort wird aktualisiert

Login mit neuem Passwort möglich

Ergebnis
Bestanden.

### TC04 – Trainingsplan erstellen

Ablauf

Tab „Plan“ öffnen

Neuen Plan anlegen

Übungen eintragen

Speichern

Erwartet

Plan wird in Firestore abgelegt

Daten erscheinen beim erneuten Öffnen

Ergebnis
Bestanden.

### TC05 – Workout starten

Ablauf

Tab „Workout“ öffnen

Plan auswählen

Live Workout starten

Werte erfassen, beenden und speichern

Erwartet

Workout landet in der History

Keine Fehler beim Speichern

Ergebnis
Bestanden.

### TC06 – History

Ablauf

Tab „History“ öffnen

Liste der vergangenen Workouts anzeigen

Einzelnes Workout öffnen

Erwartet

Liste lädt korrekt

Details werden angezeigt

Ergebnis
Bestanden.

### TC07 – Sensor 1: Schrittzähler (Pedometer)

Ablauf

Home Screen öffnen

Tracking Switch aktiv

Gerät bewegen / gehen

Erwartet

Schrittzahl steigt

Bei ausgeschaltetem Tracking bleibt der Wert statisch

Ergebnis
Bestanden.

### TC08 – Sensor 2: Gyroskop

Ablauf

Home Screen öffnen

Tracking einschalten

Gerät drehen

Erwartet

x/y/z-Werte ändern sich

Bei ausgeschaltetem Tracking keine Aktualisierung

Ergebnis
Bestanden.

### TC09 – Logout

Ablauf

Settings → Logout

Bestätigen

Erwartet

User wird abgemeldet

Login Screen erscheint

Ergebnis
Bestanden.

## 4. Zusammenfassung

Alle getesteten Funktionen verhalten sich wie erwartet.
Die App erfüllt die technischen Anforderungen:

Auth vorhanden

Persistenter Speicher vorhanden

Zwei Sensoren eingebaut

Workflows funktionieren

Keine Blocker gefunden