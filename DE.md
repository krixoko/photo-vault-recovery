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

## Sicherung anlegen

1. Entsperre den Tresor. Öffne in der Galerie neben **Hinzufügen** das Sicherungssymbol. Je nach Version sieht es wie eine Wolke oder ein Schild aus. Neuere Versionen bieten zusätzlich **Schutz und Sicherung** im Menü mit den Reglern.
2. Tippe auf **Sicherung speichern**. Wähle eine **neue Datei** in einem eigenen Ordner unter Dokumente oder auf einem externen Laufwerk. Falls du **Sicherungsordner auswählen** siehst, kannst du einen eigenen Ordner festlegen und anschließend eine neue Sicherung dort speichern. Die Ordnerauswahl allein sichert noch nichts.
3. Falls nach der Android-Dateiauswahl erneut die Anmeldung erscheint, entsperre den Tresor und warte auf das Ergebnis. Eine Datei kann schon sichtbar sein, während sie noch leer oder unvollständig ist.
4. Kopiere die verschlüsselte `.vb1`-Datei auf ein zweites Gerät oder separates Laufwerk. Verwahre das Passwort getrennt. Eine Datei unter Dokumente kann die Deinstallation überstehen. Bei Verlust oder Zurücksetzen des Handys kann sie trotzdem verloren gehen.
5. Falls verfügbar, öffne **Sicherungsdatei prüfen** und prüfe die kopierte Datei mit dem damaligen Passwort. **Tresor prüfen** prüft nur die lokalen Einträge. Eine frühere Prüfung sagt nichts darüber aus, ob die Datei heute noch verfügbar ist. Stelle die Sicherung möglichst auf einem zweiten Gerät wieder her und öffne dort einige Fotos, Videos und Notizen, bevor du das alte Handy abgibst.

Eine Sicherung enthält den Stand zum Zeitpunkt des Speicherns. Erstelle nach Änderungen eine neue Sicherung. RingPapers legt keine automatische Cloud-Kopie an. Ein von dir gewählter Speicheranbieter kann Dateien synchronisieren. **Kopie exportieren** erzeugt eine einzelne unverschlüsselte Datei. Das ist keine verschlüsselte Tresorsicherung.

## Sicherung wiederherstellen

Suche in der Android-Dateiverwaltung nach `.vb1` oder `Vault-`. Prüfe Dokumente, Downloads, externe Laufwerke und die von dir genutzten Cloud-Ordner. Arbeite möglichst mit einer Kopie. Eine andere Datei wird durch Umbenennen nicht zur Sicherung.

- **Neues Handy mit „Sicherung wiederherstellen“ beim Start** – Wähle die Datei. Gib das damalige Passwort der Sicherung ein. Lege dann das Passwort für den neuen Tresor fest und bestätige es. Die alte Sicherungsdatei behält ihr bisheriges Passwort.
- **Neues Handy mit „Tresor erstellen“ als einzigem Einstieg, etwa Version 1.1** – Erstelle auf dem neuen Handy einen Tresor und folge dem nächsten Schritt. Lass den Tresor auf dem alten Handy unverändert.
- **Bestehender Tresor** – Entsperre ihn und öffne das Sicherungssymbol. Tippe auf **Sicherung wiederherstellen**. Wähle die Datei. Entsperre bei Aufforderung zunächst den aktuellen Tresor und gib anschließend das Passwort der Sicherung ein. Vorhandene Einträge bleiben erhalten. Bei Alben brauchst du mindestens Version 1.1.

Vergleiche die Anzahl der Dateien, öffne Stichproben und prüfe den lokalen Tresor. Eine Anzeige von null neuen Einträgen kann bedeuten, dass vorhandene Kopien übersprungen wurden. Das beweist nicht, dass sie lesbar sind. Die Geräte-PIN, das Muster oder der Fingerabdruck ersetzen das Passwort der Sicherung nicht.

### Was bedeuten die vier Zahlen?

Falls deine Version nach dem Einlesen vier Zahlen zeigt, helfen sie dir bei der Kontrolle.

| Meldung | Bedeutung |
| --- | --- |
| Hinzugefügt | Die App hat Einträge aus der Sicherung in den Tresor übernommen. |
| Bereits intakt | Eine passende lokale Kopie ließ sich lesen und überprüfen. Sie bleibt erhalten. |
| Repariert | Eine lokale Kopie fehlte oder war beschädigt. Die App konnte sie aus der Sicherung wiederherstellen. |
| Weiterhin unlesbar | Für diese lokalen Einträge hat die Sicherung keine passende lesbare Kopie geliefert. Hebe alles auf und versuche eine weitere Sicherung. |

Die letzte Zahl bezieht sich auf den lokalen Tresor. Addiere sie nicht zur Zahl der Einträge im Archiv. Auch bei null unlesbaren Einträgen kann ein Foto fehlen, das erst **nach** dem Erstellen der Sicherung hinzugekommen ist.

### Was bleibt beim Wechsel des Sicherungsordners erhalten?

Mit **Ordnerauswahl aufheben und Dateien behalten** beendest du den Zugriff der App auf den Ordner. Frühere Sicherungen bleiben dort, bis sie manuell oder durch den Speicheranbieter gelöscht werden. Du kannst sie später wieder über die Android-Dateiauswahl öffnen. Der verschlüsselte Tresor im privaten App-Speicher ist getrennt von diesen Dateien. Nur eine vorher gespeicherte Sicherung lässt sich als `.vb1` einlesen.

## Bilder finden

- Leere die Suche und wähle **Alle** und **Alle Alben**. Falls vorhanden, tippe auf **Alle Einträge anzeigen**. Ein aktiver Filter kann die Galerie leer erscheinen lassen.
- Falls die App einen **Papierkorb** anbietet, öffne ihn unter **Schutz und Sicherung**. Stelle die gewünschten Einträge möglichst bald wieder her. Nach 30 Tagen entfernt die App sie beim nächsten Öffnen des Tresors. Neue Sicherungen enthalten den Papierkorb nicht. Bei endgültiger Löschung wird der Papierkorb übersprungen. Ältere Sicherungen können das Bild noch enthalten.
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
