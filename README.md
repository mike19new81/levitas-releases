# Neutrino Next – Versionen für die Dreambox DM920

Hier liegen nur die fertigen Versionen von **Neutrino Next**, einer eigenen Oberfläche für die Dreambox DM920.
Der Quellcode ist nicht öffentlich.

Die Box holt neue Versionen selbst: **Menü › Einstellungen › System › Software › Online nach Updates suchen**
(oder in der Weboberfläche unter Software). Sie sieht auch einmal am Tag von selbst nach.

## Was in einem Release liegt

| Datei | Inhalt |
|---|---|
| `ui` | das Programm (ARM, 32 Bit) |
| `latest.json` | Version, Datum, Größe, SHA-256 und was neu ist |
| `latest.json.sig` | Ed25519-Signatur über `latest.json` (Base64) |
| `LICENSES.txt` | Lizenzen der eingebauten Bibliotheken |

Die Box spielt nur ein, was mit dem Schlüssel von Neutrino Next signiert ist und dessen Prüfsumme stimmt.
Die bisherige Version bleibt erhalten; startet eine neue Version nicht, holt die Box die vorige von selbst zurück.

## Lizenzen

Neutrino Next nutzt freie Rust-Bibliotheken (MIT, Apache-2.0, BSD-3-Clause, Zlib, ISC u. a.).
Die Liste mit allen Lizenztexten steht in [LICENSES.txt](LICENSES.txt) und liegt jedem Release bei.
