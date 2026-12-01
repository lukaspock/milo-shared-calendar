# Handoff: Maskottchen für die Milo-Calendar-App

Stand: 2026-12-01, ca. 17:25 (Europe/Vienna)

## Auftrag
Chef (Software-Engineer/Schüler an der HTL Pinkafeld, schreibt Deutsch) wollte mehrere Maskottchen für seine **Milo Calendar App** (persönlicher geteilter Kalender, Flutter + Bun/TypeScript) per **Higgsfield MCP** erzeugen. Pro Maskottchen zwei Versionen. Ziel: ein bis zwei wirklich gute finden.

Er hat nur einen Screenshot mit sechs Textvorschlägen geschickt (keine Bild-Vorlagen). Die Vorschläge waren:

1. **Zeitgeist** (kurz "Zeit"): kleiner freundlicher Geist, hält Kalenderblatt oder Uhr, schwebt.
2. **Klecks**: weicher, wackeliger Blob mit riesigen Augen.
3. **Mochi**: dicke Kalenderkatze, schubst Termine vom Kalender.
4. **Sunny**: kleine Sonne mit Gesicht, Stimmung ändert sich mit der Tageszeit.
5. **Pip**: rundes Küken mit Kalenderblatt als Mützchen.
6. **Spross**: Pflänzchen im Topf, wächst mit jedem Termin, blüht bei Partys.

## Was erledigt ist
Drei Figuren (Zeitgeist, Mochi, Spross) wurden je in zwei Stilen erzeugt, also 6 Bilder. Sie wurden in der Chat-Galerie gezeigt.

- Modell: `nano_banana_2` (laut Higgsfield-Modellliste für neue Cartoon-Figuren vorgesehen), 1:1, 1k
- Version A: flacher Vektor-Sticker mit dicker Outline und Pastellpalette
- Version B: weiches 3D-Clay-Render
- Alle Prompts: ohne Text im Bild, schlichter heller Hintergrund

| Index | Figur | Stil | Job-ID |
|---|---|---|---|
| 0 | Zeitgeist | Vektor | e0c0d5f4-8e56-4783-8924-30ac5b200f1a |
| 1 | Zeitgeist | 3D | 87d6c7a2-99e5-448e-804c-e427d27a25e3 |
| 2 | Mochi | Vektor | e0e35320-9fed-48a9-880b-201f511296a5 |
| 3 | Mochi | 3D | 9c3905d6-9cfb-4b36-b8ba-14ae3fea0387 |
| 4 | Spross | Vektor | dc72fcf1-2ca0-469c-b535-9205b89c48c0 |
| 5 | Spross | 3D | 9ca3dafa-21c4-4867-9c56-ea91f0e81b93 |

Ergebnis-URLs liefert `jobs_wait` oder `show_generation_by_ids` mit diesen IDs (Index 0 bis 5).

## Wichtig / Einschränkungen
- **Ich habe die Bilder nicht selbst angesehen.** Die Qualität ist ungeprüft. Chef beurteilt sie in der Galerie. Der nächste Agent sollte nicht behaupten, sie seien gut oder schlecht, bevor er sie gesehen hat oder Chef Feedback gibt.
- **Credits:** Gratis-Plan, vorher 10 Credits, jetzt ca. **1 Credit**. `nano_banana_2` kostet 1,5 Credits pro Bild. Vor jeder weiteren Generierung `balance` prüfen und Chef fragen, ob er Credits nachlädt.
- Free-Trial-Unlim war nicht nutzbar (`unlim.available: false`).
- Kein Projekt/Ordner in Higgsfield angelegt (`auto_create_project: false`), die Bilder liegen im Standardbereich.
- Es ist kein lokaler Ordner auf Chefs Computer verbunden. Es wurden keine Dateien auf seinen Rechner geschrieben.
- Die Prompts standen nur im Batch-Aufruf. Bei Bedarf Stil-Prompts aus der Tabelle oben ableiten: Vektor-Sticker, dicke Outline, Pastell, zentriert, ohne Text.

## Mögliche nächste Schritte
1. Chef fragen, welche Figur und welcher Stil ihm gefällt (meine Vermutung auf dem Papier: Mochi und Zeitgeist, nicht verifiziert).
2. Gewählte Figur aufbereiten: transparenter Hintergrund (z. B. `remove_background` oder `seedream_5_5` mit `background: transparent`), App-Icon-Zuschnitt, Pose-Set (z. B. Leerzustand, Erfolg, Erinnerung) mit dem gewählten Bild als Referenz (`image_references`), damit die Figur konsistent bleibt.
3. Die drei übrigen Figuren (Klecks, Sunny, Pip) nur auf Wunsch und nach Credit-Check.
4. Für den Einsatz in Flutter: PNG mit Transparenz oder, falls Vektor gewünscht, `gpt_image_2_6` mit `output_format: svg` oder `recraft_v4_1` (Vektor) testen.

## Hinweise zur Zusammenarbeit
- Chef bevorzugt kurze, direkte Antworten auf Deutsch. Notizen und Pläne ebenfalls auf Deutsch.
