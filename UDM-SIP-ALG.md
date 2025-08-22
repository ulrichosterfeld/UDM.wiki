# Runbook: SIP ALG in der zonenbasierten Firewall (Policy Engine) der UDM

**Zustand:** UniFi OS 3.0+ mit aktivierter zonbasierter Firewall ("Policy Engine").
**Problem:** Der klassische SIP ALG-Schalter unter "Einstellungen > Internet > Dienste" ist wirkungslos oder nicht sichtbar.
**Lösung:** SIP ALG wird durch eine spezielle Firewall-Regel kontrolliert, die standardmäßig **AKTIV** ist.

---

## 1. Theorie: So funktioniert SIP ALG im neuen Modus

In der zonenbasierten Firewall ist der SIP ALG kein globaler Schalter mehr, sondern eine **Application Layer Gateway**-Funktion, die einer bestimmten Firewall-Regel hinzugefügt wird.

*   Es gibt eine **vordefinierte, unsichtbare Regel**, die standardmäßig alle VoIP-Verbindungen trackt und manipuliert (SIP ALG).
*   Unser Ziel ist es, diese Funktion für den Datenverkehr **Ihrer Siemens-Telefonanlage** zu deaktivieren.

---

## 2. Lösung: Firewall-Regel zum Umgehen des SIP ALG erstellen

Die einzige Möglichkeit, den SIP ALG für bestimmten Verkehr zu deaktivieren, ist, ihn durch eine höherpriorisierte Regel zu umgehen, die den Verkehr *vor* der ALG-Verarbeitung matcht.

### Schritt-für-Schritt-Anleitung:

1.  **Öffnen** Sie die UniFi Network Application.
2.  Gehen Sie zu **Einstellungen > Sicherheit > Firewall > Regeln**.
3.  Klicken Sie auf **Regel erstellen**.
4.  Konfigurieren Sie die neue Regel wie folgt:

| Einstellung | Wert / Aktion |
| :--- | :--- |
| **Beschreibung** | `SIP ALG für Telefonanlage deaktivieren` |
| **Aktion** | `Akzeptieren` |
| **Protokoll** | `TCP/UDP` (oder nur `UDP`, da SIP oft UDP verwendet) |
| **Quelle** | **Wählen Sie die Quelle Ihrer Telefonanlage.** <br> - **Typ:** `Subnetz` <br> - **Subnetz:** `<IP Ihrer Telefonanlage>/32` (z.B. `192.168.1.20/32`) <br> *Dies ist der wichtigste Teil: Die Regel muss genau die IP Ihrer Anlage matchen.* |
| **Destination** | **Typ:** `Subnetz` <br> **Subnetz:** `0.0.0.0/0` <br> **Port:** `5060` (SIP Port) |
| **Erweiterte Optionen** | **Logging:** `AUS` (sonst flutet es Ihre Logs) |
| **Regelplatzierung** | **Position:** `Above existing rules` <br> **Vor der Regel:** Wählen Sie eine der obersten Regeln. **Diese Regel muss VOR der allgemeinen "Internet-LAN"-Regel platziert werden,** die den ALG enthält. |

5.  Klicken Sie auf **Übernehmen**.

### Was diese Regel bewirkt:
*   **Match:** Sie erkennt alle SIP-Pakete (Port 5060), die von der **exakten IP-Adresse Ihrer Telefonanlage** kommen.
*   **Aktion:** Sie lässt diesen Verkehr **unkontrolliert durch** ("Akzeptieren"), ohne ihn der weiteren Firewall-Verarbeitung (und damit dem SIP ALG) zuzuführen.
*   **Priorität:** Da sie oben steht, wird sie *vor* den Regeln mit SIP ALG angewendet.

---

## 3. Verifikation: Testen, ob die Regel wirkt

Da ein SSH-Check nicht möglich ist, ist der beste Test ein **funktionaler Test**.

### Skript: Funktionstest nach Regel-Erstellung

```bash
#!/bin/bash

echo "🧪 Test der SIP-Konnektivität nach Erstellung der Firewall-Regel"
echo "================================================================"
echo ""
echo "1. Stellen Sie sicher, dass die Firewall-Regel aktiv und korrekt platziert ist."
echo "2. Führen Sie auf der Siemens-Telefonanlage einen Neustart der SIP-Registrierung durch."
echo "3. Prüfen Sie den Registrierungsstatus der Anlage:"
echo "   - Ist die Anlage beim Provider (Telekom) registriert?"
echo ""
read -p "Drücken Sie Enter, um fortzufahren, nachdem Sie den Status geprüft haben..."
echo ""
echo "4. Führen Sie Testanrufe durch:"
echo "   - Anruf von einem externen Handy zur Hauptrufnummer der Anlage."
echo "   - Anruf von der Anlage zu einem externen Handy."
echo ""
echo "Waren beide Tests erfolgreich? (Anruf kommt an/geht raus, Audio in beide Richtungen ok?) (j/n)"
read -n 1 -r TEST_ERGEBNIS
echo ""

if [[ $TEST_ERGEBNIS =~ ^[JjYy]$ ]]; then
    echo "✅ ERFOLG: Die Firewall-Regel hat funktioniert. SIP ALG wird umgangen und die Telefonie ist stabil."
    exit 0
else
    echo "❌ PROBLEM: Die Probleme bestehen weiterhin."
    echo ""
    echo "Nächste Schritte zur Fehlersuche:"
    echo "   a) Überprüfen Sie die IP-Adresse in der Quell- und Zieldefinition der Regel."
    echo "   b Setzen Sie die Regel noch weiter nach oben in der Prioritätenliste."
    echo "   c) Stellen Sie sicher, dass der korrekte Port (5060) verwendet wird."
    echo "   d) Prüfen Sie die Portweiterleitungen für den SIP- und RTP-Verkehr erneut."
    exit 1
fi