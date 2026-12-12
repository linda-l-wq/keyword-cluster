# Keyword-Cluster & Suchintention automatisch erstellen (Google Colab)

Dieses Skript für **Google Colab** nimmt eine Liste von Suchbegriffen (Keywords) samt Suchvolumen entgegen, sortiert doppelte Einträge aus, gruppiert ähnliche Keywords mithilfe von KI in thematische Themenblöcke (Cluster), ordnet eine Suchintention zu und erstellt eine fertige **Excel-Tabelle (`.xlsx`)** zum Herunterladen.

## Was das Skript macht

- **Daten einlesen & aufräumen:** Liest Keywords und Suchvolumen aus dem Textblock `ROHDATEN` ein, wandelt Angaben wie `10-50` oder `1.2k` in Zahlen um und entfernt doppelte Keywords (wobei das höchste Suchvolumen erhalten bleibt).
- **Unerwünschte Begriffe filtern:** Über `STOPPWÖRTER` lassen sich bestimmte Wörter vorab ausschließen, die nicht zum Projekt passen.
- **Themen-Cluster mit KI bilden:** Das Skript nutzt ein Sprachmodell (`paraphrase-multilingual-MiniLM-L12-v2`), um die Bedeutung von Keywords zu vergleichen und verwandte Suchbegriffe automatisch in Gruppen zusammenzufassen.
- **Suchintention erkennen:** Anhand bestimmter Signalwörter ordnet das Skript jedem Cluster eine Suchintention zu (`Transactional`, `Commercial`, `Navigational` oder `Informational`) – also grob gesagt: *Will jemand kaufen/buchen, vergleichen/preise prüfen, eine bestimmte Seite/einen Ort finden oder sich einfach informieren?*
- **Excel-Datei erstellen & herunterladen:** Am Ende entsteht eine Excel-Datei (`Keyword_Cluster_3mag_Zittau.xlsx`), die automatisch heruntergeladen und direkt unter dem Code angezeigt wird.

## Voraussetzungen

- Ein **Google-Konto** (für **Google Colab**).
- Die benötigten Python-Pakete (`sentence-transformers`, `pandas`, `scikit-learn`, `openpyxl`) werden beim Ausführen automatisch installiert.

## So startest du das Skript

1. Öffne ein neues **Google Colab Notebook** und füge den Code ein.
2. Trage deine eigenen Keywords und Suchvolumen im Bereich **`ROHDATEN`** ein (z. B. ein Keyword und dahinter durch Tabulator, Semikolon oder Komma getrennt das Suchvolumen).
3. Passe bei Bedarf die Signalwörter in `bestimme_suchintention()` oder deine `STOPPWÖRTER` an dein Thema an.
4. Klicke auf **Ausführen (Play-Button)** und warte, bis der Durchlauf fertig ist. Danach startet der Download der Excel-Datei.

## Was in der Excel-Tabelle steht

Die exportierte Datei enthält diese Spalten:

- `Cluster_ID`: Nummer der jeweiligen Keyword-Gruppe
- `Cluster_Name`: Haupt-Keyword, das für den Namen der Gruppe ausgewählt wurde
- `Suchintention`: Vermutete Suchabsicht (`Transactional`, `Commercial`, `Navigational`, `Informational`)
- `Keyword`: Der einzelne Suchbegriff
- `Suchvolumen`: Das bereinigte Suchvolumen als Zahl

## Gut zu wissen

- **Signalwörter an dein Thema anpassen:** Im Beispiel-Code stehen bei der Suchintention teilweise Wörter aus dem Reise-/Lokal-Bereich (wie *Hotel*, *Ticket*, *Webcam*). Wenn du das Skript für ein anderes Thema nutzt, lohnt es sich, die Wortlisten kurz durchzusehen und anzupassen.
- **Feinheit der Gruppen (`distance_threshold`):** Mit dem Wert `distance_threshold=1.5` kannst du steuern, ob eher viele kleine oder eher weniger, dafür größere Themen-Gruppen entstehen (kleinerer Wert = feiner, größerer Wert = gröber).
- **Erster Start dauert etwas länger:** Beim ersten Lauf muss das KI-Modell einmalig geladen werden; danach läuft das Skript schneller.
