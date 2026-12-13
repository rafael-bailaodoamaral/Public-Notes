# Anleitung: E-Mail mit PHPMailer senden (alles in einer Datei)



## 1. Installation

### Variante A: Composer

```bash
composer require phpmailer/phpmailer
```

### Variante B: Manuell (ohne Composer)

1. PHPMailer von https://github.com/PHPMailer/PHPMailer herunterladen
2. Den Ordner `src/` in dein Projekt kopieren, z. B. nach `phpmailer/src/`

---

## 2. Das komplette Skript: `mail.php`

Ein Skript, das alles zeigt: SMTP, Text- und HTML-Version, Anhang, CC/BCC, Antwortadresse und Fehlerbehandlung.

```php
<?php
// ============ Einstellungen ============
$smtpHost = 'smtp.example.com';
$smtpUser = 'benutzer@example.com';
$smtpPass = 'dein-passwort';
$smtpPort = 587;                       // 587 = STARTTLS, 465 = SSL

$absenderMail = 'benutzer@example.com'; // sollte zur SMTP-Domain passen
$absenderName = 'Mein Name';
$empfaenger   = 'empfaenger@example.com';

// ============ PHPMailer laden ============
// Variante A: Composer
require __DIR__ . '/vendor/autoload.php';

// Variante B: Manuell (stattdessen die drei Zeilen aktivieren)
// require __DIR__ . '/phpmailer/src/Exception.php';
// require __DIR__ . '/phpmailer/src/PHPMailer.php';
// require __DIR__ . '/phpmailer/src/SMTP.php';

// ============ Mail erstellen und senden ============
$mail = new \PHPMailer\PHPMailer\PHPMailer(true);

try {
    // Server
    $mail->isSMTP();
    $mail->Host       = $smtpHost;
    $mail->SMTPAuth   = true;
    $mail->Username   = $smtpUser;
    $mail->Password   = $smtpPass;
    $mail->SMTPSecure = ($smtpPort == 465) ? 'ssl' : 'tls';
    $mail->Port       = $smtpPort;
    $mail->CharSet    = 'UTF-8';
    // $mail->SMTPDebug = 2;           // zum Testen aktivieren

    // Absender und Empfänger
    $mail->setFrom($absenderMail, $absenderName);
    $mail->addAddress($empfaenger, 'Max Mustermann');
    $mail->addReplyTo('antwort@example.com', 'Support');   // optional
    $mail->addCC('kopie@example.com');                     // optional
    $mail->addBCC('blindkopie@example.com');               // optional

    // Anhang (optional)
    // $mail->addAttachment(__DIR__ . '/datei.pdf');

    // Inhalt
    $mail->isHTML(true);
    $mail->Subject = 'Testmail mit PHPMailer';
    $mail->Body    = '<h1>Hallo Max</h1><p>Das ist eine <b>HTML-Mail</b>.</p>';
    $mail->AltBody = "Hallo Max\n\nDas ist die reine Textversion.";

    $mail->send();
    echo 'Nachricht wurde gesendet.';
} catch (\Exception $e) {
    echo 'Fehler beim Senden: ' . $mail->ErrorInfo;
}
```

---

## 3. Ausführen

Auf dem Server oder lokal:

```bash
php mail.php
```

Oder die Datei auf deinen Webserver legen und im Browser aufrufen.

---

## 4. Typische SMTP-Werte

| Anbieter | Host | Port |
|---|---|---|
| Gmail | `smtp.gmail.com` | 587 |
| Microsoft 365 | `smtp.office365.com` | 587 |
| GMX | `mail.gmx.net` | 587 |
| Web.de | `smtp.web.de` | 587 |

> Die Werte können sich ändern. Prüfe sie in der Dokumentation deines Anbieters.
> **Gmail:** Dafür brauchst du ein **App-Passwort** (2-Faktor-Authentifizierung muss aktiv sein), das normale Passwort funktioniert nicht.

---

## 5. Fehlersuche

Setze zum Testen `$mail->SMTPDebug = 2;`. Dann siehst du die komplette Kommunikation mit dem Server.

| Problem | Lösung |
|---|---|
| `SMTP connect() failed` | Host oder Port falsch, oder der Hoster blockiert ausgehende Verbindungen |
| `Could not authenticate` | Benutzername oder Passwort falsch, bei Gmail App-Passwort verwenden |
| `Class "PHPMailer\PHPMailer\PHPMailer" not found` | `require` des Autoloaders bzw. der drei Dateien fehlt oder der Pfad stimmt nicht |
| Umlaute kaputt | `$mail->CharSet = 'UTF-8';` setzen |
| Mail landet im Spam | SPF, DKIM und DMARC für die Absenderdomain einrichten, Absenderadresse passend zur Domain wählen |

---

## 6. Wichtige Hinweise

- Die Zugangsdaten stehen im Skript. Lege die Datei daher **nicht** öffentlich in ein Git-Repository und gib sie nicht weiter.
- Zeige im Livebetrieb keine Debug-Ausgabe (`SMTPDebug` auf `0` lassen).
- Wenn du Formulareingaben verwendest: Die Adresse des Besuchers gehört nur in `addReplyTo()`, nie in `setFrom()`. Eingaben vorher mit `filter_var($mail, FILTER_VALIDATE_EMAIL)` prüfen.

---

## Weiterführende Links

- Repository: https://github.com/PHPMailer/PHPMailer
- Wiki: https://github.com/PHPMailer/PHPMailer/wiki
