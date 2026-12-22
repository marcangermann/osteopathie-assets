# Osteopathiezentrum Kamenz — Social Media Assets

Öffentliches Asset-Repo für Instagram-/Social-Media-Posts von **Osteopathiezentrum Kamenz**.

Dient ausschließlich als Bild-Hosting für die Meta Graph API (`image_url` muss öffentlich erreichbar sein). Enthält keine sensiblen Praxisdaten — nur fertige, veröffentlichungsreife Post-Grafiken.

## Struktur

```
instagram/
  YYYY-MM/
    YYYY-MM-DD_thema.png
```

Jede Datei entspricht genau einem veröffentlichten oder geplanten Instagram-Post. Dateiname = Post-Datum + Kurzthema.

## Verwendung (Raw-URL für die Graph API)

```
https://raw.githubusercontent.com/marcangermann/osteopathie-assets/main/instagram/YYYY-MM/YYYY-MM-DD_thema.png
```

Diese URL wird als `image_url` beim Erstellen des Media-Containers übergeben:

```
POST https://graph.facebook.com/v19.0/{ig_business_account_id}/media
  image_url=<raw_url>
  caption=<caption>
  access_token=<token>
```

Details zum vollständigen Publish-Workflow (Container erstellen → Status pollen → publishen) siehe Hermes-Skill `instagram-graph-api`.

## Posts (Log)

| Datum | Thema | Pfad | Post-ID |
|-------|-------|------|---------|
| 2026-12-22 | Weihnachtsgruß, Praxis geschlossen bis 03.01.2027 | `instagram/2026-12/2026-12-22_weihnachten.png` | `18143355112634835` |
| 2026-11-21 | OSD Conference Berlin, Osteopathy — What works? | `instagram/2026-11/2026-11-21_osd-conference.png` | `18352866280271759` |
| 2026-11-04 | Expertenseminar Hormone, akana Hormonakademie (Maria Angermann) | `instagram/2026-11/2026-11-04_akana-hormone.png` | `17976987051175331` |
| 2026-10-09 | Praxisurlaub 12.–16.10.2026 | `instagram/2026-10/2026-10-09_praxisurlaub.png` | `18209200564365704` |
| 2026-09-11 | Vortrag Laufsportladen (Maria, Frauenlauf-Auftakt) | `instagram/2026-09/2026-09-11_vortrag-laufsportladen.png` | `17904778821329435` |
| 2026-08-28 | Oststraße Sperrung / Anfahrt | `instagram/2026-08/2026-08-28_oststrasse.png` | `17954548467212125` |
| 2026-08-19 | Casa Asado Weiterbildung (Zweibrücken) | `instagram/2026-08/2026-08-19_casa-asado.png` | `18029988011845005` |
| 2026-08-06 | Neuraltherapie (Maria Angermann) | `instagram/2026-08/2026-08-06_neuraltherapie.png` | `17959103156981360` |
| 2026-08-03 | Praxisurlaub (Rückkehr) | `instagram/2026-08/2026-08-03_praxisurlaub.png` | `18399857725092553` |

## Hinweise

- Nur fertige, freigegebene Grafiken committen — kein Zwischenstand.
- Bildformat: 1080×1080 px (quadratisch), PNG oder JPEG.
- Repo ist **öffentlich**, da die Graph API eine öffentlich erreichbare URL benötigt. Keine privaten/medizinischen Inhalte hier ablegen.
