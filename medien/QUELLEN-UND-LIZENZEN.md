# Quellen und Lizenzen der Bilddateien

Diese Datei dokumentiert Herkunft und Lizenz aller Bilder im Kurs.
Die aus Wikimedia Commons stammenden Dateien wurden am 2026-08-19 gegen die
Originale verifiziert (SHA1-Abgleich über die Commons-API); alle fünf sind
bit-für-bit identisch mit der Quelle. Das Python-Logo stammt seit derselben
Prüfung direkt von der Python Software Foundation.

## Verifizierte Bilder

| Datei | Verwendet in | Quelle | Urheber | Lizenz |
|---|---|---|---|---|
| `george-boole.jpg` | lektion-0.1.5 | [File:George_Boole_color.jpg](https://commons.wikimedia.org/wiki/File:George_Boole_color.jpg) | unbekannt (Aufnahme um 1864/65) | Public Domain ([PD-old-100](https://commons.wikimedia.org/wiki/Template:PD-old-100)) |
| `john-von-neumann.gif` | lektion-0.2 | [File:JohnvonNeumann-LosAlamos.gif](https://commons.wikimedia.org/wiki/File:JohnvonNeumann-LosAlamos.gif) | Los Alamos National Laboratory (LANS, LLC) | **Namensnennung erforderlich** ([PD-LosAlamos](https://commons.wikimedia.org/wiki/Template:PD-LosAlamos)) — *nicht* gemeinfrei |
| `lochkarte.jpg` | lektion-0.2 | [File:Hollerith_punched_card.jpg](https://commons.wikimedia.org/wiki/File:Hollerith_punched_card.jpg) | Herman Hollerith, erschienen 1895 in der *Railroad Gazette* | Public Domain ([PD-US](https://commons.wikimedia.org/wiki/Template:PD-US)) |
| `python-logo.svg` | lektion-0.3.6 | [python.org/community/logos](https://www.python.org/community/logos/) (`python-logo-only.svg`) | Python Software Foundation | Marke der PSF, Nutzung gemäß [PSF-Trademark-Policy](https://www.python.org/psf/trademarks/) |
| `guido-van-rossum.jpg` | lektion-0.3.6 | [File:Guido-portrait-2014-drc.jpg](https://commons.wikimedia.org/wiki/File:Guido-portrait-2014-drc.jpg) | Foto: Daniel Stroud; Retusche: Deedub1983, HarJIT | [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/) |
| `LogicGates.svg.png` | lektion-0.1.5 | [File:LogicGates.svg](https://commons.wikimedia.org/wiki/File:LogicGates.svg) | Vaughan Pratt | [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/) |

## Prüfprotokoll

**`john-von-neumann.gif`** — korrigiert am 2026-08-19. Die Datei war als „gemeinfrei,
US-Behördenwerk" geführt. Das ist falsch in beiden Teilen. Commons taggt sie mit
`{{PD-LosAlamos}}`, und diese Vorlage ist trotz ihres Namens **keine
Public-Domain-Freigabe**: Sie nutzt das `Copyrighted-Layout`, meldet über die API
`LicenseShortName: Attribution` und formuliert die Nutzung als Erlaubnis unter
Bedingung — „LANL allowed anyone to use it for any purpose, *provided that* the
copyright holder is properly attributed". Auch die Begründung trug nicht: Das Los
Alamos National Laboratory wurde von *Los Alamos National Security, LLC* betrieben,
einem privaten Auftragnehmer — gerade deshalb greift 17 USC §105 (Gemeinfreiheit für
Werke der US-Bundesbehörden) hier nicht. LANL verlangt zusätzlich einen bestimmten
Hinweistext; er steht jetzt aufklappbar in der Bildunterschrift der Lektion und
unten in diesem Dokument.

**`python-logo.png` → `python-logo.svg`** — ersetzt am 2026-08-19. Die bisherige
Datei war ein 3840×3840-Rasterrendering der Wikimedia-Datei `Python-logo-notext.svg`
(110×110). Genau davon rät die PSF auf der Commons-Dateiseite ausdrücklich ab:

> The image on Wikimedia uses lower precision in its SVG coordinates than the
> original image […] The rendering of this image to raster PNGs may distort elements
> of the logo shape in ways that do not permit general use. For a reproducible
> version, please use the original SVG and raster renderings available from the
> python.org link given.

Hinzu kam, dass Commons die Datei unter `{{GPL}} {{Trademarked}}` führt — die
GPL-Seite war in der Dokumentation gar nicht abgebildet. Beides entfällt mit dem
Wechsel auf das offizielle `python-logo-only.svg` der PSF. Dessen alleinige
Verwendung ist ausdrücklich gedeckt: „Use of the ‚two snakes' logo element alone
(the logo device), without the accompanying wordmark is permitted on the same terms
as the combined logo."

Die Datei liegt **unverändert** so im Repository, wie die PSF sie ausliefert
(SHA1 `4b320c65481ee7630795330f6d288779c785ecdf`, 9605 Bytes). Sie trägt keine
`viewBox`; das ist unkritisch, da Browser SVG in `<img>` auch ohne sie korrekt
skalieren — gegengeprüft. Deshalb wurde bewusst auch keine ergänzt.

**`guido-van-rossum.jpg`** — geklärt. Die Datei ist **bit-für-bit identisch** mit dem
Commons-Original (SHA1 `05ed47a9601848b0eba73d11f473dc29ce227b32`, 1500×1000).
Der JPEG-Kommentar „Created with GIMP" hatte einen Fremdursprung nahegelegt, stammt
aber aus dem Retusche-Workflow auf Commons selbst: Die Datei ist eine
Dynamikkompression von `Guido-portrait-2014-curvves.jpg`. Die Lizenzangabe CC BY-SA 4.0
war korrekt, die Nennung jedoch unvollständig — Commons führt neben dem Fotografen
zwei Retuscheure als Urheber. Die Bildunterschrift nennt jetzt alle drei.

**`LogicGates.svg.png`** — geklärt. Die Datei ist **bit-für-bit identisch** mit dem
1920px-PNG-Rendering, das Commons aus `LogicGates.svg` erzeugt
(SHA1 `44f70149b0eacb13b4078f1a6faa4817e84cdcbe`). Die Angabe „freie Lizenz" war zu
unbestimmt: Das Werk steht unter **CC BY 3.0** und verlangt damit eine Namensnennung.
Urheber ist Vaughan Pratt (Commons-Upload vom 27.01.2008). Bildunterschrift ergänzt.

**`lochkarte.jpg`** — Anmerkung. `{{PD-US}}` ist ein rein US-bezogener Tag. Für die
Verwendung in Deutschland trägt die Gemeinfreiheit unabhängig davon: Herman Hollerith
starb 1929, die Schutzfrist von 70 Jahren *post mortem auctoris* ist 1999 abgelaufen.

## Selbst erstellte Grafiken

Kapitel-Banner, Kursbild und Status-Grafiken in `medien/banner/` sowie die
UML-Diagramme in den Kapiteln 10 und 11 sind selbst erstellt. Die Abbildungen in
lektion-1.1 (VS Code als Lernumgebung) sind HTML/CSS-Nachbauten der Oberfläche und
benötigen keine Bilddateien.

## Hinweis zur Weiterverwendung

Drei Bilder tragen Copyleft- bzw. Namensnennungspflichten, die bei jeder Weitergabe
des Kurses mitwandern:

- **CC BY-SA 4.0** (`guido-van-rossum.jpg`) — Namensnennung, Lizenzangabe, Hinweis auf
  Bearbeitungen; Bearbeitungen *dieses Bildes* nur unter gleicher Lizenz.
- **CC BY 3.0** (`LogicGates.svg.png`) — Namensnennung und Lizenzangabe.
- **PD-LosAlamos** (`john-von-neumann.gif`) — Namensnennung des Los Alamos National
  Laboratory sowie Wiedergabe des unten stehenden Hinweistextes auf allen Kopien.

Alle Angaben stehen in der jeweiligen `figcaption` der Lektion und müssen dort
erhalten bleiben.

### Von LANL geforderter Hinweistext zu `john-von-neumann.gif`

> Unless otherwise indicated, this information has been authored by an employee or
> employees of the Los Alamos National Security, LLC (LANS), operator of the Los
> Alamos National Laboratory under Contract No. DE-AC52-06NA25396 with the U.S.
> Department of Energy. The U.S. Government has rights to use, reproduce, and
> distribute this information. The public may copy and use this information without
> charge, provided that this Notice and any statement of authorship are reproduced on
> all copies. Neither the Government nor LANS makes any warranty, express or implied,
> or assumes any liability or responsibility for the use of this information.
