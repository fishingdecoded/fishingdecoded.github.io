---
typ: anleitung
erstellt: 2026-12-15
aktualisiert: 2026-12-15
tags: [fishingdecoded, bio-link, github-pages]
quelle: Claude
---
# Linkseite (GitHub Pages)

Eigene, kostenlose Link-in-Bio-Seite im Kanal-Design. Quelle dieses Ordners (index.html, logo.png, Schriften) wird ins öffentliche Repo **fishingdecoded/fishingdecoded.github.io** kopiert, Adresse **https://fishingdecoded.github.io**.

## Neuer Post (macht das Team per Commit, Kevin muss nichts tun)
Direkt unter `<!-- NEUE POSTS HIER EINFÜGEN ... -->` einen Block einfügen. Farbe = Kategoriefarbe (Mythen-Check #D9772B, Fakten-Check #A9BCA9, Montage Decoded #5A6462, Angel-Recht #A4453B, Tips & Tricks #D8B46A):

```html
<section style="--c:#5A6462">
 <h2>Montage Decoded <span class="d">18.12.2026</span></h2>
 <h3>Titel des Posts</h3>
 <a class="l" href="URL" rel="noopener">Quellentitel<small>Herausgeber</small></a>
</section>
```
Nur geprüfte Links aus dem Upload-Paket („Quellen-Links“). Posts älter als ca. 6 Wochen nach unten verschieben oder entfernen. Block erst am Posting-Tag live schalten.

## Impressum und Datenschutz
`impressum.html` und `datenschutz.html` sind Vorlagen mit Platzhaltern in eckigen Klammern. Kevin trägt seine Angaben selbst direkt hier auf GitHub ein (Datei öffnen → Stift → Platzhalter ersetzen → Commit). Danach die Zeile mit `class="hinweis"` löschen. Diese beiden Dateien werden NUR in diesem Repo gepflegt, nicht im Projekt-Repo gespiegelt (dort bleiben Platzhalter).
