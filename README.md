# Keyword-Clustering & Intent-Mapping (Gemini API + Google Colab)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/linda-l-wq/keyword-cluster/blob/main/Keyword_Cluster.ipynb)

Ein interaktives Tool für **Google Colab**, das Keyword-Listen mithilfe der **Gemini API (`gemini-3.5-flash-lite`)** nach echter SEO-Logik in saubere Themen- oder Landingpage-Cluster gruppiert, die Suchintention bestimmt und das Ergebnis als fertige **Excel-Datei (`.xlsx`)** exportiert.

## Was das Tool kann

- **Einfache Bedienung ohne Code-Kenntnisse:** Nach dem Start öffnet sich direkt im Notebook ein übersichtliches Eingabefenster für deine Keywords.
- **Zwei klare SEO-Modi per Auswahlmenü:**
  - **Einzelne Landingpages (Strikt):** Gruppiert nur Keywords zusammen, die auf derselben URL ranken sollten (z. B. Singular/Plural, Wortstellung, echte Synonyme) und trennt verschiedene Branchen, Produkte oder Systeme sauber voneinander.
  - **Themen- & Blog-Kategorien (Breiter):** Fasst verwandte Unterthemen zu größeren Content-Hubs oder Rubriken zusammen.
- **Automatische Suchintention:** Ordnet jedem Cluster eine Suchintention zu (*Informational*, *Commercial*, *Transactional* oder *Navigational*).
- **Automatisches Aufräumen:** Entfernt doppelte Keywords (behält das höchste Suchvolumen), bereinigt Zahlenformate (z. B. `1.2k` oder `10-50`) und filtert auf Wunsch Stoppwörter heraus.
- **Sicheres API-Key-Handling:** Erkennt hinterlegte **Colab Secrets** (`GEMINI_API_KEY`, `GOOGLE_API_KEY` oder `API_KEY`) automatisch und bietet für Dritte ein maskiertes Passwort-Feld für den eigenen Schlüssel.

## Schnellstart in Google Colab

1. Klicke oben auf den Button **„Open in Colab“**.
2. Führe die Code-Zelle über den **Play-Button** aus (die benötigten Pakete werden automatisch installiert).
3. Gib im erscheinenden Bedienfeld deinen **Gemini API-Key** ein *(falls du ihn nicht bereits in deinen Colab Secrets unter dem Schlüssel-Symbol hinterlegt und für das Notebook freigegeben hast)*.
4. Wähle **Dateiname**, **Ziel-Modus** und optional **Stoppwörter**.
5. Kopiere deine Keywords in das Textfeld – einfach 1 Keyword pro Zeile, optional mit Suchvolumen dahinter (direkt aus Excel, Google Sheets oder SEO-Tools wie Sistrix, Ahrefs, Semrush).
6. Klicke auf **„🚀 Clustering mit Gemini starten“**.

Nach wenigen Sekunden erscheint eine Vorschau der Tabelle und der Download der `.xlsx`-Datei startet automatisch.

## Aufbau der fertigen Excel-Tabelle

| Spalte | Beschreibung |
| :--- | :--- |
| **Cluster_ID** | Fortlaufende Nummer der Gruppe (sortiert nach höchstem Gesamtsuchvolumen) |
| **Cluster_Name** | Haupt-Keyword des Clusters (höchstes Suchvolumen in der Gruppe) |
| **Suchintention** | `Informational`, `Commercial`, `Transactional` oder `Navigational` |
| **Keyword** | Der exakt übernommene Suchbegriff |
| **Suchvolumen** | Bereinigtes monatliches Suchvolumen als Zahl |

## Voraussetzungen

- Ein **Google-Konto** für Google Colab
- Ein eigener **Gemini API-Key** (kostenlos erstellbar über [Google AI Studio](https://aistudio.google.com/))

## Hinweis zum Datenschutz & Teilen

Wenn du das Notebook selbst bearbeitest und auf GitHub speicherst, lösche vor dem Speichern über **Edit → Clear all outputs** alle Ausgaben, damit keine privaten Eingaben oder API-Keys im Notebook-Zustand gespeichert werden.
