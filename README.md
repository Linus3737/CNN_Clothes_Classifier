# CNN Clothes Classifier

CNN zur Klassifikation von Kleidungsfotos in 5 Klassen (Einführung in Deep Learning, THM, WiSe 26/27).

## Datensatz (`data/`)

Gemeinsamer Kursdatensatz (alle Uploads aus `2627_WiSe.zip`), bereinigt:

- Klassenordner vereinheitlicht: `t-shirt`, `long_sleeved`, `pants`, `shorts`, `socks`
- doppelte Uploads und doppelte Bilder (auch verkleinerte Kopien) entfernt – jeweils höchste Auflösung behalten
- HEIC in JPG umgewandelt, EXIF-Drehung angewendet
- auf max. 256 px (längste Seite) verkleinert

| t-shirt | long_sleeved | pants | shorts | socks | gesamt |
|---|---|---|---|---|---|
| 571 | 544 | 561 | 555 | 543 | 2774 |

`labels.csv`: `filepath, label, source_upload, original_filename` (Pfad relativ zu `data/`).

Laden, z. B. mit Keras:

```python
train_ds, val_ds = keras.utils.image_dataset_from_directory(
    "data", validation_split=0.2, subset="both", seed=42,
    image_size=(224, 224), batch_size=32)
```
