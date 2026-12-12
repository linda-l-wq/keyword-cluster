# keyword-cluster
Schnelle Unterstützung zum clustern einer Keyword-Liste
# Semantisches Keyword-Clustering & Search-Intent-Mapping (Google Colab)

Ein Python-Skript für **Google Colab**, das Keyword-Listen inklusive Suchvolumen bereinigt, dedupliciert, per Sentence-Transformer (`paraphrase-multilingual-MiniLM-L12-v2`) und agglomerativem Clustering (`AgglomerativeClustering`) in thematische Gruppen clustert, Suchintentionen zuweist und das Ergebnis als **Excel-Datei (`.xlsx`)** exportiert sowie herunterlädt.

## Features

- **Flexible Eingabe & Suchvolumen-Bereinigung:** Liest tab-, semikolon- oder kommaseparierte `Keyword + Volumen`-Zeilen aus `ROHDATEN` ein, normalisiert Bereiche (z. B. `10-50`) sowie `k`/`m`-Angaben (z. B. `1.2k`) und behält bei Duplikaten das höchste Suchvolumen.
- **Optionale Filter-Logik:** Unterstützt eine `STOPPWÖRTER`-Liste in `ist_3mag_relevant()`, um unerwünschte Begriffe vor dem Clustering auszuschließen.
- **Semantisches KI-Clustering:** Erzeugt Embeddings mit `SentenceTransformer("paraphrase-multilingual-MiniLM-L12-v2")` und gruppiert Keywords mittels `AgglomerativeClustering` (`distance_threshold=1.5`, `linkage="ward"`).
- **Automatische Cluster-Benennung & Sortierung:** Sortiert Cluster nach Gesamtsuchvolumen (`Cluster_Total_Vol`) absteigend und wählt pro Cluster ein eindeutiges Leit-Keyword als `Cluster_Name`.
- **Search-Intent-Zuordnung:** Klassifiziert anhand von Signalwörtern in `Transactional`, `Commercial`, `Navigational` oder `Informational`.
- **Excel-Export & Colab-Download:** Speichert die Ergebnisse unter `Keyword_Cluster_3mag_Zittau.xlsx`, triggert `google.colab.files.download()` und zeigt die Tabelle direkt im Notebook an.

## Voraussetzungen

- **Google Colab** (empfohlen wegen `google.colab.drive` / `google.colab.files` und Modell-Embeddings)
- Installierte Pakete:
  - `sentence-transformers`
  - `pandas`
  - `scikit-learn`
  - `openpyxl`

## Schnellstart in Google Colab

1. Code in ein **Google Colab Notebook** einfügen.
2. Abhängigkeiten installieren (im Code bereits enthalten):
   ```bash
   !pip install sentence-transformers pandas scikit-learn openpyxl -q
