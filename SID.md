# Neue SID zuweisen - Windows

## Voraussetzung
- Ein noch nie benutztes Konto

# Schritt 1:
Sysprep-Blocker (spopk.dll & AppxSysprep.dll) entfernen und neue SID generieren
<br>
Auf der Client-VM die PowerShell als Administrator öffnen und folgende Blöcke ausführen:

## 1. Besitz und Vollzugriff auf die Sysprep-Konfigurationsdateien übernehmen
```Powershell
$cleanXml = "C:\Windows\System32\Sysprep\ActionFiles\Cleanup.xml"
$genXml   = "C:\Windows\System32\Sysprep\ActionFiles\Generalize.xml"
takeown /f $cleanXml
takeown /f $genXml
icacls $cleanXml /grant Administratoren:F
icacls $genXml /grant Administratoren:F
```

## 2. Blockierende Prüfmodule (spopk.dll und AppxSysprep.dll) per XML-Parser entfernen
```Powershell
[xml]$xml1 = Get-Content $cleanXml
$xml1.SelectNodes("//*[local-name()='imaging'][.//*[contains(@moduleName, 'spopk.dll')]]") | ForEach-Object { [void]$_.ParentNode.RemoveChild($_) }
$xml1.Save($cleanXml)
```
```Powershell
[xml]$xml2 = Get-Content $genXml
$xml2.SelectNodes("//*[local-name()='imaging'][.//*[contains(@moduleName, 'AppxSysprep.dll')]]") | ForEach-Object { [void]$_.ParentNode.RemoveChild($_) }
$xml2.Save($genXml)
```
## 3. Sysprep mit Generalisierung (erzeugt neue SID) und Neustart ausführen
```PowerShell
C:\Windows\System32\Sysprep\sysprep.exe /oobe /generalize /reboot
```

# Schritt 2: 2 Fälle (bitte beachten)
Neues Admin-Konto anlegen & Netzwerk wiederherstellen

> [!IMPORTANT]
> Durch `/generalize` wird der Netzwerkadapter oft als neues Gerät erkannt. Der Name kann sich ändern (z. B. `Ethernet0` → `Ethernet1` oder `Ethernet 2`). Bevor du die IP setzt, immer zuerst den **tatsächlichen Adapternamen** prüfen:
> ```cmd
> netsh interface show interface
> ```
> In den folgenden Befehlen `"Ethernet0"` ggf. durch den ermittelten Namen ersetzen.

> [!NOTE]
> Falls nach dem Neustart unter dem alten Konto vmadmin der Bildschirm schwarz bleibt, weil das alte Benutzerprofil durch Sysprep beschädigt wurde.
> 1. Mit Strg + Shift + Esc den Task-Manager öffnen.
> 2. Auf Neuen Task ausführen klicken, `explorer.exe` eingeben und ausführen.
>
> ### Überprüfen ob der Benutzer eine neue SID hat
> ```cmd
> whoami /user
> ```
>
> ### IP-Adresse, Gateway und DNS für Internetverbindung setzen
> Nun folgende CMD-Befehle (als Administrator) ausführen, um IP-Adresse, Gateway und DNS zu setzen.
> Ohne Gateway und DNS funktioniert die Internetverbindung nicht.
> ```cmd
> netsh interface ip set address "Ethernet0" static 192.168.110.11 255.255.255.0 192.168.110.1
> ```
> ```cmd
> netsh interface ip set dns "Ethernet0" static 192.168.110.1
> ```
> ```cmd
> netsh interface ip add dns "Ethernet0" 8.8.8.8 index=2
> ```
> ```cmd
> powershell -Command "Get-NetConnectionProfile | Set-NetConnectionProfile -NetworkCategory Private"
> ```

---

> [!NOTE]
> Falls die normale Desktop-Ansicht (GUI) immer noch nicht funktioniert:
> 1. Mit Strg + Shift + Esc den Task-Manager öffnen.
> 2. Auf Neuen Task ausführen klicken, `cmd` eingeben und ausführen und ohne GUI fortfahren und zweites Konto erstellen.
>
> ### Überprüfen ob der Benutzer eine neue SID hat
> ```cmd
> whoami /user
> ```
> danach abmelden
> ```cmd
> logoff
> ```
>
> ### Neu anmelden
> und mit einem noch nie angemeldeten Konto anmelden, wenn GUI bevorzugt.
>
> ### IP-Adresse, Gateway und DNS für Internetverbindung setzen
> Nun folgende CMD-Befehle (als Administrator) ausführen, um IP-Adresse, Gateway und DNS zu setzen.
> Ohne Gateway und DNS funktioniert die Internetverbindung nicht.
> ```cmd
> netsh interface ip set address "Ethernet0" static 192.168.110.11 255.255.255.0 192.168.110.1
> ```
> ```cmd
> netsh interface ip set dns "Ethernet0" static 192.168.110.1
> ```
> ```cmd
> netsh interface ip add dns "Ethernet0" 8.8.8.8 index=2
> ```
> ```cmd
> powershell -Command "Get-NetConnectionProfile | Set-NetConnectionProfile -NetworkCategory Private"
> ```
>
> ### Neuen Admin-Benutzer erstellen
> ```cmd
> net user vmadminneu sml12345 /add
> ```
> ```cmd
> net localgroup Administratoren vmadminneu /add
> ```

---

# Schritt 3: Verbindung testen

```cmd
ipconfig /all
```
Prüfen, ob IP-Adresse, Standardgateway und DNS-Server eingetragen sind.

```cmd
ping 192.168.110.1
ping 8.8.8.8
ping google.com
```

| Ergebnis | Ursache / Lösung |
|---|---|
| Ping auf Gateway (`192.168.110.1`) schlägt fehl | Adaptername, IP oder VM-Netzwerkeinstellung prüfen (richtiges Netz/VMnet im Hypervisor?) |
| `8.8.8.8` geht, `google.com` nicht | DNS-Problem, DNS-Einträge erneut setzen |
| Alles schlägt fehl | Adapter evtl. deaktiviert, siehe unten |

Adapter aktivieren:
```cmd
netsh interface set interface "Ethernet0" enable
```

## Falls es in einem Account funktioniert und im anderen nicht
Die Netzwerkeinstellungen gelten pro Maschine und nicht pro Benutzerkonto. Unterschiede liegen meist an einem Proxy oder VPN im Benutzerprofil. Proxy prüfen mit:
```cmd
netsh winhttp show proxy
```
