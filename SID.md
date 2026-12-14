# Neue SID zuweisen - Windows
## Voraussetzung
- Ein noch nie benutzet konto

# Schritt 1: 
Sysprep-Blocker (spopk.dll & AppxSysprep.dll) entfernen und neue SID generieren
<br>
Auf der Client-VM die PowerShell als Administrator öffnen und folgenden Blöcke ausführen:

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
 
# Schritt 2: Neues Admin-Konto anlegen & Netzwerk wiederherstellen
>Falls nach dem Neustart unter dem alten Konto `vmadmin` der Bildschirm schwarz bleibt, weil das alte Benutzerprofil durch Sysprep beschädigt wurde.
>1. Mit Strg + Umschalt + Esc den Task-Manager öffnen.
>2. Auf Neuen Task ausführen klicken, `cmd` eingeben und ausführen.

### Überprüfen ob der Benutzer eine neue SID hat
```cmd
whoami /user
```
danach abmelden
```cmd
logoff
```
### Neu anmelden
und mit einem noch nie angemeldeten Konto Anmelden, wenn Gui bevorzogen.

### IP-Adresse für Internetverbindung setzen
Nun folgende CMD Befehle ausführen um eine neue IP-Adresse zu setzen. 
```cmd
netsh interface ip set address "Ethernet0" static 192.168.110.11 255.255.255.0
```
```cmd
powershell -Command "Get-NetConnectionProfile | Set-NetConnectionProfile -NetworkCategory Private"
```
### Neuen Admin-Benutzer erstellen
```cmd
net user vmadminneu sml12345 /add
```
```cmd
net localgroup Administratoren vmadminneu /add
```
### Aus dem Konto abmelden und im neuen Admin-Konto anmelden
```cmd
logoff
```
