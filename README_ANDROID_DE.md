# Anatomie-Fachatlas – Android-Studio-Projekt

Dieses Projekt verpackt die vorhandene HTML-Lern-App in eine native Android-Hülle
(WebView). Lerninhalte und lokale Speicherung laufen innerhalb der App.

## APK in Android Studio erstellen

1. Android Studio installieren und starten.
2. **Open** wählen und den Ordner `AnatomieFachatlasAndroid` öffnen.
3. Warten, bis Gradle synchronisiert ist. Falls Android Studio Komponenten
   anfordert, Android SDK Platform 35 und Build Tools installieren.
4. Ein Android-Gerät per USB-Debugging anschließen oder einen Emulator starten.
5. Für eine direkt installierbare Test-APK:
   **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
6. Android Studio zeigt nach erfolgreichem Build den Speicherort an.
   Üblicher Pfad: `app/build/outputs/apk/debug/app-debug.apk`.

## Eigenschaften

- App-Name: Anatomie-Fachatlas
- Paketkennung: `de.fachatlas.android`
- Mindestversion: Android 6.0 (API 23)
- App-Inhalt: eingebettete `app/src/main/assets/index.html`
- JavaScript und DOM/local storage sind aktiviert, damit die Lernfunktionen
  der Web-App funktionieren.
- Externe http/https Links werden nicht innerhalb der App geöffnet.

## Hinweis

In der Erstellungsumgebung war kein Android SDK, Gradle oder ADB installiert.
Daher wurde hier ein Android-Studio-Projekt vorbereitet, aber keine APK
vorgegeben oder als fertig kompiliert ausgegeben. Die APK wird mit den obigen
Schritten in Android Studio gebaut.
