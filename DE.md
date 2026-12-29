# Fotos und Videos wiederherstellen

[English](README.md) · Für [Fototresor mit Passwort von RingPapers](https://play.google.com/store/apps/details?id=com.alexoko.veilberry&hl=de&gl=DE) mit dem Android-Paketnamen `com.alexoko.veilberry`. Je nach installierter Version können einzelne Schaltflächen fehlen.

> **Behalte das alte Handy und die Originaldateien.** Deinstalliere die App nicht, lösche keine App-Daten und setze das Gerät nicht zurück. Überschreibe keine Sicherung. Lass das Handy aufgeladen. Veröffentliche hier niemals Fotos, Bildschirmaufnahmen, Passwörter oder Sicherungsdateien.

## Was ist noch vorhanden?

| Situation | Erster Schritt |
| --- | --- |
| Der Tresor lässt sich öffnen | [Eine getrennte Sicherung anlegen](#sicherung-anlegen). |
| Du hast eine Datei mit der Endung `.vb1` | [Sicherung wiederherstellen](#sicherung-wiederherstellen). Du brauchst das damalige Tresorpasswort. |
| Der Tresor wirkt leer | [Suche und Filter prüfen](#bilder-finden). |
| Das Passwort fehlt | [Verbleibenden Zugang erhalten](#passwort-vergessen). |
| Ein Foto ist beschädigt oder die Wiederherstellung scheitert | [Beide Kopien erhalten](#wenn-die-wiederherstellung-scheitert). |

## Sicherung wiederherstellen

Du brauchst die verschlüsselte `.vb1`-Datei und das Passwort, das beim Erstellen dieser Sicherung galt. Geräte-PIN, Muster oder Fingerabdruck können die Datei allein nicht öffnen.

**Was siehst du auf deinem Handy?**

- [„Sicherung wiederherstellen“ direkt beim ersten Start](#neues-handy)
- [Nur „Tresor erstellen“ beim ersten Start, wie in Version 1.1](#version-11)
- [Eine Anmeldung oder einen bereits geöffneten Tresor](#bestehender-tresor)

Die Bilder zeigen einen Beispieltresor. Tippe auf ein Bild, um es zu vergrößern. Die dunklen App-Ansichten stammen aus Version 1.2. Die Dateiauswahl kann auf deinem Handy anders aussehen.

### Neues Handy

<table>
<tr>
<td width="58%" valign="middle">
<strong>1. Wiederherstellung öffnen</strong>
<p>Tippe auf dem <strong>neuen Handy</strong> unter „Tresor erstellen“ auf <strong>Sicherung wiederherstellen</strong>.</p>
<p>Lass die App und die Bilder auf dem alten Handy unverändert, bis du alles geprüft hast.</p>
</td>
<td width="42%" align="center" valign="middle">
<a href="screenshots/de/welcome.png"><img src="screenshots/de/welcome.png" width="310" alt="Erster Start mit der Schaltfläche Sicherung wiederherstellen unter der Karte Tresor erstellen."></a>
</td>
</tr>
<tr>
<td width="58%" valign="middle">
<strong>2. Die Sicherungsdatei auswählen</strong>
<p>Tippe in der Android-Dateiauswahl auf deine <strong>.vb1-Datei</strong>. Im Beispiel liegt sie in „Downloads“.</p>
<p>Suche bei Bedarf nach <code>Vault-</code> oder <code>.vb1</code>. Prüfe auch „Dokumente“, externe Laufwerke und deinen Cloud-Ordner. Nutze möglichst eine Kopie. Durch Umbenennen wird eine andere Datei nicht zur Sicherung.</p>
</td>
<td width="42%" align="center" valign="middle">
<a href="screenshots/de/choose.png"><img src="screenshots/de/choose.png" width="310" alt="Android zeigt in Downloads die Beispieldatei Vault-2026-12-29.vb1."></a>
</td>
</tr>
<tr>
<td width="58%" valign="middle">
<strong>3. Die drei Felder ausfüllen</strong>
<p>Gib <strong>oben</strong> das Passwort ein, das beim Erstellen der Sicherung galt.</p>
<p><strong>In der Mitte</strong> legst du ein neues Tresorpasswort mit mindestens zehn Zeichen fest. <strong>Unten</strong> wiederholst du dieses neue Passwort.</p>
<p>Tippe auf <strong>Sicherung wiederherstellen</strong>. Für die bisherige Sicherungsdatei gilt weiterhin das alte Passwort.</p>
</td>
<td width="42%" align="center" valign="middle">
<a href="screenshots/de/passwords.png"><img src="screenshots/de/passwords.png" width="310" alt="Eingabefelder für Passwort der Sicherung, neues Tresorpasswort und dessen Wiederholung."></a>
</td>
</tr>
<tr>
<td width="58%" valign="middle">
<strong>4. Bilder auf dem neuen Handy prüfen</strong>
<p>Hier wurden <strong>14 Einträge hinzugefügt</strong>. Deine Zahl kann anders sein. Tippe auf <strong>Zurück</strong>, vergleiche die Anzahl mit dem alten Handy und öffne mehrere Fotos, Videos und Notizen.</p>
<p>Prüfe den lokalen Inhalt über <strong>Tresor prüfen</strong>. Gib das alte Handy erst ab, wenn du deine wichtigen Dateien gefunden und geöffnet hast.</p>
</td>
<td width="42%" align="center" valign="middle">
<a href="screenshots/de/result.png"><img src="screenshots/de/result.png" width="310" alt="Ergebnis einer Wiederherstellung mit 14 hinzugefügten und null unlesbaren Einträgen."></a>
</td>
</tr>
</table>

### Version 1.1

<table>
<tr>
<td width="58%" valign="middle">
<strong>Wenn beim ersten Start nur „Tresor erstellen“ erscheint</strong>
<p>Erstelle <strong>nur auf dem neuen Handy</strong> einen Tresor und merke dir das neue Passwort. Hast du dort bereits einen Tresor, entsperre ihn.</p>
<p>Tippe in der Galerie auf die <strong>Wolke links neben „Hinzufügen“</strong>. Auf der Seite „Schutz“ findest du <strong>Sicherung wiederherstellen</strong> unter „Tresor prüfen“.</p>
<p>Wähle die <code>.vb1</code>-Datei. Entsperre bei Aufforderung zuerst den aktuellen Tresor. Im Fenster „Sicherung wiederherstellen“ gehört in das Feld „Passwort“ das <strong>damalige Passwort der Sicherung</strong>.</p>
<p>Prüfe die Bilder anschließend selbst. Die Anzahl neu hinzugefügter Kopien sagt in dieser Version nichts über die Lesbarkeit bereits vorhandener Bilder aus.</p>
</td>
<td width="42%" align="center" valign="middle">
<a href="screenshots/de/protection-1-1.png"><img src="screenshots/de/protection-1-1.png" width="195" alt="Version 1.1 auf der Seite Schutz. Sicherung wiederherstellen steht unter Tresor prüfen."></a>
</td>
</tr>
</table>

### Bestehender Tresor

Du kannst eine Sicherung in den geöffneten Tresor einlesen. Vorhandene Einträge bleiben erhalten. Für Sicherungen mit Alben brauchst du mindestens Version 1.1. Die folgenden Bilder zeigen Version 1.2.

<table>
<tr>
<td width="58%" valign="middle">
<strong>1. Schutz und Sicherung öffnen</strong>
<p>Entsperre deinen Tresor. Tippe in der Galerie auf das <strong>Schild links neben „Hinzufügen“</strong>. Über das Menü mit den Reglern erreichst du ebenfalls „Schutz und Sicherung“.</p>
</td>
<td width="42%" align="center" valign="middle">
<a href="screenshots/de/toolbar.png"><img src="screenshots/de/toolbar.png" width="310" alt="Die untere Leiste der Galerie zeigt links neben Hinzufügen das Schild."></a>
</td>
</tr>
<tr>
<td width="58%" valign="middle">
<strong>2. Wiederherstellen wählen</strong>
<p>Tippe auf <strong>Sicherung wiederherstellen</strong> und wähle wie oben die <code>.vb1</code>-Datei. Mit „Sicherungsdatei prüfen“ kannst du die Datei vorher lesen lassen, ohne etwas zu importieren.</p>
</td>
<td width="42%" align="center" valign="middle">
<a href="screenshots/de/options.png"><img src="screenshots/de/options.png" width="310" alt="Unter Sicherung speichern folgen Sicherungsdatei prüfen und Sicherung wiederherstellen."></a>
</td>
</tr>
<tr>
<td width="58%" valign="middle">
<strong>3. Falls die Anmeldung erscheint</strong>
<p>Die App sperrt sich, wenn sie in den Hintergrund wechselt. Entsperre hier zuerst den <strong>aktuellen Tresor</strong>. Danach wird die gewählte Aktion fortgesetzt.</p>
</td>
<td width="42%" align="center" valign="middle">
<a href="screenshots/de/unlock.png"><img src="screenshots/de/unlock.png" width="310" alt="Anmeldung zum Entsperren des aktuellen Tresors nach der Dateiauswahl."></a>
</td>
</tr>
<tr>
<td width="58%" valign="middle">
<strong>4. Das Passwort der Sicherung eingeben</strong>
<p>Gib im Fenster „Sicherung wiederherstellen“ das Passwort ein, das beim Speichern der Datei galt. Es kann vom heutigen Tresorpasswort abweichen.</p>
<p>Tippe auf <strong>Sicherung wiederherstellen</strong> und warte auf das Ergebnis.</p>
</td>
<td width="42%" align="center" valign="middle">
<a href="screenshots/de/old-password.png"><img src="screenshots/de/old-password.png" width="310" alt="Das Fenster Sicherung wiederherstellen fragt nach dem Passwort der Sicherung."></a>
</td>
</tr>
<tr>
<td width="58%" valign="middle">
<strong>5. Das Ergebnis lesen</strong>
<p>Hier steht <strong>0 hinzugefügt</strong> und <strong>14 bereits intakt</strong>. Alle 14 Einträge waren schon lesbar vorhanden. Die App hat sie beim erneuten Einlesen übersprungen.</p>
<p>Steht bei „Weiterhin unlesbar“ eine Zahl über null, behalte alle Kopien und probiere eine weitere Sicherung.</p>
</td>
<td width="42%" align="center" valign="middle">
<a href="screenshots/de/intact.png"><img src="screenshots/de/intact.png" width="310" alt="Das Ergebnis zeigt null neue und 14 bereits intakte Einträge."></a>
</td>
</tr>
</table>

### Was bedeuten die vier Zahlen?

Falls deine Version nach dem Einlesen vier Zahlen zeigt, helfen sie dir bei der Kontrolle.

| Meldung | Bedeutung |
| --- | --- |
| Hinzugefügt | Die App hat Einträge aus der Sicherung in den Tresor übernommen. |
| Bereits intakt | Eine passende lokale Kopie ließ sich lesen und überprüfen. Sie bleibt erhalten. |
| Repariert | Eine lokale Kopie fehlte oder war beschädigt. Die App konnte sie aus der Sicherung wiederherstellen. |
| Weiterhin unlesbar | Für diese lokalen Einträge hat die Sicherung keine passende lesbare Kopie geliefert. Hebe alles auf und versuche eine weitere Sicherung. |

Die letzte Zahl bezieht sich auf den lokalen Tresor. Addiere sie nicht zur Zahl der Einträge im Archiv. Auch bei null unlesbaren Einträgen kann ein Foto fehlen, das erst **nach** dem Erstellen der Sicherung hinzugekommen ist.

## Sicherung anlegen

Wenn sich der Tresor auf dem alten Handy noch öffnen lässt, lege dort vor einem Wechsel eine Sicherung an. Nach Änderungen brauchst du eine neue Sicherung. RingPapers erstellt keine automatische Cloud-Kopie.

<table>
<tr>
<td width="58%" valign="middle">
<strong>1. Eine neue Datei speichern</strong>
<p>Öffne in der Galerie über das Schild oder die Wolke die Sicherungsseite. Tippe auf <strong>Sicherung speichern</strong>. Wähle einen neuen Dateinamen in einem eigenen Ordner unter „Dokumente“ oder auf einem externen Laufwerk.</p>
<p>Mit „Sicherungsordner auswählen“ kannst du dir einen Ordner merken lassen. Starte die Sicherung anschließend selbst.</p>
</td>
<td width="42%" align="center" valign="middle">
<a href="screenshots/de/backup.png"><img src="screenshots/de/backup.png" width="310" alt="Schutz und Sicherung mit dem Knopf Sicherung speichern und den Aktionen zum Prüfen und Wiederherstellen."></a>
</td>
</tr>
<tr>
<td width="58%" valign="middle">
<strong>2. Die Bestätigung abwarten</strong>
<p>Entsperre den Tresor erneut, falls die App danach fragt. In Version 1.2 bestätigt diese Meldung, dass die App die gespeicherte Datei erneut gelesen hat.</p>
<p>Sichere die <code>.vb1</code>-Datei zusätzlich auf einem anderen Gerät oder Laufwerk. Verwahre das Passwort getrennt.</p>
</td>
<td width="42%" align="center" valign="middle">
<a href="screenshots/de/saved.png"><img src="screenshots/de/saved.png" width="310" alt="Die App bestätigt, dass die Sicherung gespeichert und erneut gelesen wurde."></a>
</td>
</tr>
<tr>
<td width="58%" valign="middle">
<strong>3. Die zweite Kopie prüfen</strong>
<p>Wähle <strong>Sicherungsdatei prüfen</strong>, öffne die zweite Kopie und gib das damalige Passwort ein. Im Beispiel waren 14 Einträge lesbar.</p>
<p>Eine frühere Prüfung garantiert nicht, dass die Datei heute noch verfügbar ist. Stelle die Kopie möglichst auf einem zweiten Gerät zur Probe wieder her.</p>
</td>
<td width="42%" align="center" valign="middle">
<a href="screenshots/de/verified.png"><img src="screenshots/de/verified.png" width="310" alt="Die ausgewählte Sicherung ist lesbar. Die App hat 14 Einträge geprüft."></a>
</td>
</tr>
</table>

Eine Datei auf demselben Handy kann die Deinstallation überstehen. Bei Verlust oder Zurücksetzen des Geräts kann sie trotzdem verloren gehen. Ein gewählter Speicheranbieter kann Dateien selbst synchronisieren. **Kopie exportieren** erzeugt eine einzelne unverschlüsselte Datei. Für den kompletten Tresor verwende **Sicherung speichern**.

### Was bleibt beim Wechsel des Sicherungsordners erhalten?

Mit **Ordnerauswahl aufheben und Dateien behalten** beendest du den Zugriff der App auf den Ordner. Frühere Sicherungen bleiben dort, bis sie manuell oder durch den Speicheranbieter gelöscht werden. Du kannst sie später wieder über die Android-Dateiauswahl öffnen. Der verschlüsselte Tresor im privaten App-Speicher ist getrennt von diesen Dateien. Nur eine vorher gespeicherte Sicherung lässt sich als `.vb1` einlesen.

## Bilder finden

<table>
<tr>
<td width="58%" valign="middle">
<strong>Filter zurücksetzen</strong>
<p>Tippe bei einer leeren Ansicht auf <strong>Alle Einträge anzeigen</strong>. Falls der Knopf fehlt, lösche den Suchtext und wähle <strong>Alle</strong> und <strong>Alle Alben</strong>.</p>
</td>
<td width="42%" align="center" valign="middle">
<a href="screenshots/de/filter.png"><img src="screenshots/de/filter.png" width="310" alt="Keine Treffer in dieser Ansicht mit der Schaltfläche Alle Einträge anzeigen."></a>
</td>
</tr>
<tr>
<td width="58%" valign="middle">
<strong>Aus dem Papierkorb zurückholen</strong>
<p>Öffne, falls vorhanden, <strong>Schutz und Sicherung → Papierkorb</strong>. Suche den Dateinamen und tippe auf <strong>Eintrag wiederherstellen</strong>.</p>
<p>Nach 30 Tagen entfernt die App den Eintrag beim nächsten Öffnen des Tresors. Eine endgültige Löschung überspringt den Papierkorb. Neue Sicherungen enthalten den Papierkorb nicht. Frühere Sicherungen können das Foto noch enthalten.</p>
</td>
<td width="42%" align="center" valign="middle">
<a href="screenshots/de/trash.png"><img src="screenshots/de/trash.png" width="310" alt="Unter dem Dateinamen und dem Löschdatum steht Eintrag wiederherstellen über Endgültig löschen."></a>
</td>
</tr>
</table>

- Hast du Rechner, Galerie oder Bildschirmlicht gewählt, suche das neue Symbol in der App-Liste. Tippe einmal auf das Schloss, um die Geste nachzusehen. Tippe je nach Einstellung zweimal darauf oder halte es gedrückt und melde dich an. Die Startgalerie zeigt nur separat ausgewählte Fotos vor der Anmeldung. Die privaten Bilder liegen im Tresor.
- Die App verschlüsselt beim Import eine Kopie. Prüfe den ursprünglichen Speicherort, die Handygalerie, deren Papierkorb und deine Fotodienste. Originale können dort weiter sichtbar sein.

## Passwort vergessen

Wenn du die Geräteentsperrung eingerichtet hast und sie noch funktioniert, nutze sie jetzt. Exportiere wichtige Dateien einzeln an einen geschützten Ort und öffne sie dort zur Kontrolle. Die App verschlüsselt diese Exporte nicht. Ändere die Gerätesperre nicht und deaktiviere die Geräteentsperrung nicht, solange das dein einziger Zugang ist. Auch eine über diesen Zugang erstellte Sicherung benötigt zur Wiederherstellung das Tresorpasswort.

RingPapers kann das Passwort nicht zurücksetzen, hat keinen Ersatzschlüssel und kann keine privaten Dateien abrufen. Fehlen sowohl der Tresor als auch jede Sicherung, helfen nur andere vorhandene Kopien. Eine Neuinstallation stellt gelöschten App-Speicher nicht wieder her.

## Wenn die Wiederherstellung scheitert

Bewahre alle Sicherungen und den vorhandenen Tresor auf. Prüfe freien Speicherplatz, Passwort, Verbindung zum Speicheranbieter und Dateigröße. Lade bei Bedarf eine vollständige lokale Kopie herunter. Probiere eine andere geprüfte Sicherung oder ein separates Gerät. In Version 1.1 kann eine defekte lokale Datei dazu führen, dass eine intakte Kopie beim Einlesen übersprungen wird. **Lösche den beschädigten Eintrag nicht, um die Wiederherstellung zu erzwingen.** Versuche die Sicherung möglichst in einem neuen Tresor auf einem zweiten Gerät.

Bei Schreib- oder Prüffehlern behalte die alte Sicherung. Die neue Datei kann unvollständig sein. Wähle einen anderen Speicherort und einen neuen Namen. Prüfe nach einem abgebrochenen Import jede einzelne Kopie, bevor du etwas am Original änderst.

## Vertrauliche Hilfe

Schreibe an [support@ringpapers.com](mailto:support@ringpapers.com). Hilfreich sind die App-Version, die Android-Version, der letzte Schritt und die Fehlermeldung ohne private Angaben. **Schicke niemals Passwörter, Sicherungsdateien oder private Medien.** Dieses Repository bietet keine Wiederherstellungssoftware und keine Dateiannahme.

[Datenschutz](https://ringpapers.com/veilberry/policy-de.html) · [Nutzungsbedingungen](https://ringpapers.com/veilberry/nutzungsbedingungen.html)
