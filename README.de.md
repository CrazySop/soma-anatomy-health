# SOMA · Interaktive 3D-Anatomie & Gesundheit

> **Gemeinsame Beteiligung.** ChatGPT, Grok Build, Devin und Antigravity haben gemeinsam an diesem Projekt mitgewirkt. Die Maintainer setzen die Ziele, prüfen die Ergebnisse und entscheiden, was bleibt. Dies ist ein unabhängiges Projekt und kein offizielles Produkt von OpenAI, xAI, Cognition oder Google.

[English](README.md) | [日本語](README.ja.md) | [简体中文](README.zh-CN.md) | **Deutsch**

**ChatGPT Vibe Coding** · Interaktive WebGL-/Three.js-Plattform für menschliche 3D-Anatomie, muskelverknüpftes Training und Körperkompositions-Vergleich

Von Knochen, Muskeln und Nerven über die direkte Zuordnung zu Trainingsübungen bis hin zum visuellen A/B-Vergleich von Körperfettanteil, Muskelmasse und Kleidungssilhouetten.

Drittanbieter-Modelle und Rendering-Bibliotheken behalten ihre jeweiligen Urheberrechte und Lizenzen (siehe [ASSET-LICENSES.md](ASSET-LICENSES.md)). Kein Medizinprodukt und kein Ersatz für ärztliche Beratung.

![SOMA 3D-Anatomie-Arbeitsbereich](docs/images/anatomy.png)

## Funktionsbereiche

| Arbeitsbereich | Funktionen |
| --- | --- |
| **3D-Anatomie** | Sieben Modellschichten (Skelett, Muskulatur, Nerven, Gefäße, Organe, Lymphsystem, Gelenke/Bänder) mit insgesamt **2.914 anatomischen Strukturen**; Auswahl, Suche, Ausblenden, Isolieren, Transparenz- und Explosionsansicht. |
| **Regional-Atlas** | Synchronisierte Detail-3D-Ansicht und Ganzkörper-Orientierung zum schnellen Auffinden einzelner Strukturen. |
| **Training & Gesundheit** | Vier Übungskarten (Kniebeuge, Liegestütz, Rudern, Curl) mit bidirektionaler Muskelhervorhebung sowie WHO-Referenzen. |
| **Körperkomposition (A/B)** | Synchroner A/B-Vergleich für Körperfettanteil und Skelettmuskelmasse inkl. Haltungs- und Kleidungs-Vorschau sowie JSON-Export. |

![Regional-Atlas](docs/images/atlas.png)

![Körperkomposition A/B-Vergleich](docs/images/body-comparison.png)

## Lokaler Start

Erfordert **Python 3.10+** sowie einen modernen WebGL-Browser (kein Node.js, `npm` oder API-Schlüssel für den Betrieb nötig):

```sh
python start.py --port 8766
```

Anschließend [http://127.0.0.1:8766/](http://127.0.0.1:8766/) im Browser öffnen (Oberfläche unterstützt **Deutsch, English, 简体中文, 繁體中文, 日本語, Русский, Français, Español**).

## Validierung & Lizenzen

```sh
node validate-integration.mjs
node validate-i18n.mjs
node validate-review.mjs
python validate-startup.py
```

- **Anatomische Daten**: **BodyParts3D / DBCLS → Z-Anatomy → Dr. Murat Altun** (**CC BY-SA 4.0**).
- **Körper-Meshes & Kleidung**: MakeHuman Community (**CC0-1.0**).
- **Three.js**: **MIT**. Vollständige Angaben in [ASSET-LICENSES.md](ASSET-LICENSES.md).
