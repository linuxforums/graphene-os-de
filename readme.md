# GrapheneOS Hardening Guide

## Einführung

Dieser Leitfaden beschreibt die sichere Einrichtung von GrapheneOS auf kompatiblen Pixel-Geräten. GrapheneOS bietet erweiterte Sicherheitsfunktionen und verbesserten Datenschutz gegenüber Standard-Android.

## Empfohlene Hardware

### Unterstützte Geräte
- **Google Pixel 6a** oder neuer (vollständige Liste: [GrapheneOS Devices](https://grapheneos.org/faq#supported-devices))
- **iPhone** (nur neueste Modelle ohne FaceID, 16-Zeichen-Passwort, iCloud-Backup deaktiviert)

### Bezugsquellen
- Gebrauchtgeräte über **KLAZ** oder ähnliche Plattformen
- Niemals SIM-Karten verwenden, die auf Sie registriert sind

## Vor der Installation

### Benötigte Komponenten
- Kompatibles Pixel-Gerät
- Windows-Laptop
- USB-C-Kabel
- Internetverbindung
- Vorbereitete APK-Dateien

### Optional (erhöht Sicherheit)
- E-SIM-Funktionalität

## GrapheneOS Vorteile

- **Keine Google-Dienste** - Entfernung potenzieller Backdoors
- **Schnellere Sicherheitsupdates** - Mehr 0-Day-Patches
- **Hardware-Sicherheit** - Verstärkter Bootloader
- **Automatische Sicherheit** - Auto-Reboot-Funktion
- **Moderne Konnektivität** - Verbesserte E-SIM-Unterstützung

## Installationsprozess

### Vorbereitung

1. **Platform-Tools herunterladen:**
   ```bash
   https://developer.android.com/studio/releases/platform-tools
   ```

2. **Entwickleroptionen aktivieren:**
   - Einstellungen → Über das Telefon
   - Build-Nummer 7x antippen
   - Entwickleroptionen → USB-Debugging + OEM-Entsperrung aktivieren

### Web-Installer (Chrome/Chromium erforderlich)

1. **Bootloader entsperren**
   - "Unlock Bootloader" auswählen
   - Gerät bestätigt mit Neustart
   - Bestätigung über Lautstärketasten

2. **ROM flashen**
   - "Download Release" starten
   - "Flash Release" nach vollständigem Download
   - Gerät rebootet automatisch mehrfach

3. **Bootloader sperren**
   - "Lock Bootloader" ausführen
   - **Kritischer Schritt für Systemsicherheit**

## Systemkonfiguration

### Grundlegende Einstellungen
- **Keine Biometrie** verwenden
- **16-stelliges Passwort** festlegen
- Standard-Einrichtung ohne Google-Dienste

### Sicherheitsoptimierungen

#### Entwickleroptionen
- **Sensoren deaktivieren** - Kamera, Mikrofone, Bewegungssensoren
- **WLAN-Auto-Off** - 1-3 Stunden Timeout
- **Bluetooth-Timeout** - 15 Sekunden
- **Auto-Reboot** - 30 Minuten Intervall
- **Native Code Debugging** deaktivieren

## Essentielle Apps

### Hauptprofil Installation
- **F-Droid Store** - Open-Source-App-Repository
- **Aurora Store** - Anonymer Play Store Client
- **Sentry** - Gerätesicherheit (Device Owner Permission)
- **Wasted** - Remote-Wipe-Funktionalität
- **LockUp** - UFED-Angriffserkennung

### Profil-Management
- Google-Dienste nur in separaten Profilen
- Mehrfach-Profil-Unterstützung durch GrapheneOS

## Betriebssicherheit

### SIM-Management
- **Keine realname-registrierten SIMs**
- **E-SIMs bevorzugen** - Physische Entfernung unmöglich
- **Regelmäßiger E-SIM-Wechsel**

### Nutzungsverhalten
- **Gerät ausschalten** beim Transport
- **Nicht über Nacht eingeschaltet** lassen
- **VPN-Verwendung** trotz AnonymSIM
- **Ländliche Umgebung** - Nicht am Wohnort nutzen

### App-Berechtigungen
- Minimal notwendige Rechte vergeben
- Netzwerkzugriff bei Nicht-Nutzung entziehen

## Erweiterte Sicherheitsmaßnahmen

### Fail2Ban mit Termux
```bash
pkg install fail2ban openssh
echo -e "[sshd]\nenabled=true\nport=8022\nlogpath=/data/data/com.termux/files/usr/var/log/sshd.log\nfindtime=600\nmaxretry=4\nbantime=28800" > $PREFIX/etc/fail2ban/jail.local
sv-enable fail2ban
```

### Brute-Force Schutz
```kotlin
class BruteForceGuard : DeviceAdminReceiver() {
    override fun onEnabled(context: Context, intent: Intent) {
        val dpm = context.getSystemService(DevicePolicyManager::class.java)
        dpm.setMaximumFailedPasswordsForWipe(componentName, 10)
    }
}
```

### ADB-over-Wi-Fi Management
```bash
#!/data/data/com.termux/files/usr/bin/bash
timeout=${1:-300}
adb tcpip 5555
echo "[*] ADB-Wi-Fi aktiv für $timeout Sekunden"
sleep "$timeout"
adb kill-server
echo "[*] ADB-Wi-Fi deaktiviert"
```

## Wichtige Hinweise

### Zu vermeiden
- **Root-Zugriff** - Kompromittiert Systemsicherheit
- **Offener Bootloader** - Kritische Sicherheitslücke
- **Fingerabdruck-Sensor** - Biometrie umgehbar

### Kritische Funktionen
- **Auto-Reboot** verhindert RAM-Analyse
- **Bootloader-Lock** essentielle Systemsicherheit
- **Remote-Wipe** via Wasted und E-SIM

## Quellen & Weiterführende Informationen

- [Android Security Bulletins](https://source.android.com/docs/security/bulletin)
- [GrapheneOS Features](https://grapheneos.org/features)
- [Wireless ADB Debugging](https://9to5google.com/2020/03/18/android-11-dp2-wireless-adb-debugging/)

