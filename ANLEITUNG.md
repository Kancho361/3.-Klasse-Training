# Mathe-Training als Android-App

Das ist ein fertiges Android-Projekt. Die Übungsseite steckt komplett in der App (`app/src/main/assets/index.html`), dadurch funktioniert sie auch ohne Internet.

## Weg 1: Ohne Installation, GitHub baut die App (empfohlen)

1. Kostenloses Konto auf github.com anlegen (falls noch keins da ist).
2. Oben rechts auf **+ → New repository** klicken, einen Namen wie `mathe-training` eingeben und **Create repository** wählen.
3. Auf der neuen Seite auf **uploading an existing file** klicken. Den **Inhalt** des entpackten Ordners `MatheTraining` hineinziehen (nicht den Ordner selbst) und auf **Commit changes** klicken.
   - Wichtig: Der versteckte Ordner `.github` muss mit hochgeladen werden. Wenn der Dateimanager ihn nicht anzeigt, mit Strg+H einblenden.
4. Den Reiter **Actions** öffnen. Der Bau „APK bauen“ startet von allein und dauert etwa 3–5 Minuten.
5. Den fertigen Lauf anklicken und unten bei **Artifacts** „Mathe-Training-APK“ herunterladen. Das ist eine ZIP-Datei mit `app-debug.apk` darin.
6. Die APK aufs Handy übertragen und dort antippen. Android fragt einmalig nach der Erlaubnis, „unbekannte Apps“ aus dieser Quelle zu installieren. Diese Erlaubnis erteilen.

## Weg 2: Mit Android Studio am PC

1. Android Studio installieren (unter Zorin z. B. über die Software-App oder developer.android.com).
2. **Open** wählen und den Ordner `MatheTraining` öffnen. Danach warten, bis die Synchronisation fertig ist.
3. **Build → Build App Bundle(s) / APK(s) → Build APK(s)** wählen.
4. Die APK liegt danach unter `app/build/outputs/apk/debug/app-debug.apk`.

## Gut zu wissen

- Die Wochenstatistik wird in der App auf dem Handy gespeichert.
- Wenn die App im Hintergrund ist, hält der 15-Minuten-Timer an.
- Für neue Aufgaben oder Änderungen nur `app/src/main/assets/index.html` austauschen und neu bauen. Bei einem Update am besten `versionCode` in `app/build.gradle` um 1 erhöhen.
