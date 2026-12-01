# Hamburger, Real-Encyclopädie für Bibel und Talmud – digitale Ausgabe

<p align="center">
  <img src="portraits/hamburger.jpg" alt="Jacob Hamburger" title="Jacob Hamburger" height="180">
  <br>
  <sub>Jacob Hamburger</sub>
</p>

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24465434.svg)](https://doi.org/10.5281/zenodo.24465434)

[English](README.md) · **Deutsch**

Jacob Hamburger (1826–1911), Landrabbiner von Mecklenburg-Strelitz, schrieb die erste jüdische Enzyklopädie in deutscher Sprache. Dieses Repository enthält eine Transkription des Werks als strukturierte Daten und als DSL-Wörterbücher:

| Teil | Artikel | Anmerkungen |
| --- | ---: | ---: |
| Abtheilung I, *Die biblischen Artikel* (Bd. 1, 2. Aufl. 1884) | 1.900 | 21.996 |
| Abtheilung II, *Die talmudischen Artikel* (Bd. 2, 1883) | 853 | 15.890 |
| Supplementbände I–VI (1886–1901): Bibel und Talmud; Nachtalmudisches bis auf Moses Mendelssohn | 273 | 6.041 |
| **Zusammen** | **3.026** | **43.927** |

Die Fußnoten stehen an ihrer Stelle im Text. Hebräische Formen der Stichwörter sind als weitere Stichwörter aufgenommen. Abkürzungen sind erklärt, Stellen aus Bibel, Mischna, Tosefta, Talmud und Midrasch aufgelöst, und Verweise *s.* führen auf den genannten Artikel. Das Gesamtregister (Supplementband III) fehlt noch.

Die Daten entstanden für die freie Desktop-Bibliothek [Safran](https://github.com/mitkin89/Safran). Dort sind die drei Teile als Wörterbücher enthalten.

Aufbau und Auszeichnung sind in der [englischen Fassung](README.md#contents) beschrieben.

## Methode und Verlässlichkeit

- Die Seiten wurden mit Claude (Anthropic, 2026) nach den Seitenbildern in eScriptorium transkribiert: Digitalisate der Bayerischen Staatsbibliothek (Bd. 1 `bsb11604377`, Bd. 2 `bsb11604378`, Supplementbände) und für die Supplementbände V und VI der Scan des Internet Archive. Abkürzungen, Stellen und Verweise wurden per Skript ausgezeichnet.
- Das ist eine Arbeitstranskription, **keine kritische Edition**, und nicht vollständig gegen den Druck Korrektur gelesen. Das Hebräische in den kleinen Fußnoten der Supplementbände ist nicht Korrektur gelesen. Fehler bitte als Issue melden, mit Stichwort.

## Änderungen in 1.3.0 (1. 12. 2026)

- Jalkut-Schimoni-Stellen nach Remes („Jalkut I. § 165“, „Jalkut zu 1 M. §. 61“, „Jalkut Abschn. Emor Nr. 631“) sind jetzt verlinkt (280). Jede Nummer wird gegen den Remes-Bereich des genannten Buches oder Wochenabschnitts geprüft; „Jalkut zu Ps. 90“ (Kapitel, nicht Remes) bleibt unverlinkt.

## Änderungen in 1.2.0 (1. 12. 2026)

- Mischna-Stellen ohne vorangestelltes „M“, auch in Hamburgers Schreibung mit Punkt („Aboth 3. 15“, „Pea 2. 4“), sind jetzt verlinkt (173).
- Jeruschalmi-Stellen nach Kapitel und Halacha („Jeruschalmi Pea 8. 9“, „Jerus. Taanith IV. 8“) sind verlinkt (146).

## Änderungen in 1.1.0 (30. 11. 2026)

- Jeruschalmi-Stellen verweisen jetzt genauer als auf das Kapitel, wo Hamburger mehr angibt: die Halacha hinter dem Link („Pesachim 10. 5.“ → 10:5; 315 Stellen) oder Blatt und Spalte („S. 4 β“ → genaue Stelle über die Konkordanz Venedig/Krotoschin; 26).
- Neu verlinkt: Sifre nach Piska (28) und Midrasch Tehillim / Schocher Tob nach Psalm (13).

## Lizenz

- Jacob Hamburger (†1911): Das gedruckte Werk ist **gemeinfrei**.
- Transkription, strukturierte Daten, DSL-Dateien und die Abkürzungsliste: **[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.de)**, siehe [LICENSE.md](LICENSE.md).

## Zitieren

Itkin, Igor Mendel (Hg.): *Hamburger, Real-Encyclopädie für Bibel und Talmud – digital edition*, Version 1.3.0, 2026. https://doi.org/10.5281/zenodo.24465434

Siehe [CITATION.cff](CITATION.cff). Jede Version wird auf Zenodo mit eigener DOI archiviert.
