# KI Keyword-Clustering & Intent-Mapping (Google Colab)

Mit diesem Tool sortierst du große Keyword-Listen automatisch in thematisch passende Gruppen (Cluster) – komplett ohne Programmierkenntnisse über ein einfaches Eingabefenster. Am Ende erhältst du eine fertige, sortierte **Excel-Tabelle** zum Herunterladen.

Das Besondere: Das Tool kombiniert ein modernes KI-Sprachmodell (`multilingual-e5-base`) mit einer deutschen **SEO-Wortstamm-Logik**. Dadurch werden echte Synonyme (z. B. *Arzt* & *Ärzte*) gebündelt, während eigenständige Nischen (z. B. *Zahnarzt* vs. *Arzt* oder *Laufschuhe* vs. *Kinderschuhe*) sauber für eigene Landingpages getrennt bleiben.

## Was das Tool für dich übernimmt

* **Einfaches Bedienfeld:** Kein Suchen oder Ändern im Code nötig. Kopiere deine Keywords (mit oder ohne Suchvolumen) einfach direkt in das Textfeld.
* **Zwei praxisnahe Ziel-Modi:** Wähle per Dropdown zwischen einer strengen Trennung für **einzelne Landingpages** oder einer breiteren Gruppierung für **Themen- & Blog-Kategorien**.
* **Fokus-Schärfung (Grundthema-Filter):** Wenn fast jedes Keyword dasselbe Hauptwort enthält (z. B. *SEO*, *Versicherung* oder *Schuhe*), kannst du dieses Grundrauschen beim Vergleichen ausblenden lassen – die KI trennt die Unterthemen dadurch noch präziser.
* **Automatisches Aufräumen:** Doppelte Keywords werden entfernt (das höchste Suchvolumen bleibt erhalten) und Zahlenformate wie `1.2k` oder `10-50` werden automatisch in saubere Zahlen umgerechnet.
* **Stoppwort-Filter:** Unerwünschte Begriffe (z. B. *kostenlos*, *jobs*, *praktikum*) lassen sich vorab mit einem Klick ausschließen.
* **Suchintention erkennen:** Jedem Keyword wird automatisch eine wahrscheinliche Suchabsicht zugeordnet (*Informational*, *Commercial*, *Transactional* oder *Navigational*).

## So nutzt du es (Schritt für Schritt)

1. Öffne das Skript in **Google Colab** (du benötigst nur ein kostenloses Google-Konto).
2. Klicke oben links neben der Code-Zelle auf den **Play-Button (Ausführen)**.
3. Kurz warten: Unter dem Code öffnet sich automatisch das **Eingabefenster**.
4. Fülle die Felder nach Bedarf aus:
   * **Dateiname:** Name deiner späteren Excel-Datei.
   * **Ziel-Modus:** *Einzelne Landingpages (Strikt)* für konkrete Unterseiten-Planung oder *Themen- & Blog-Kategorien (Breiter)* für grobe Oberthemen.
   * **Grundthema *(optional, empfohlen)*:** Kommagetrennte Hauptwörter eintragen, die in fast jedem deiner Keywords stecken (z. B. `seo, suchmaschinenoptimierung`).
   * **Stoppwörter *(optional)*:** Begriffe kommagetrennt eintragen, die komplett aussortiert werden sollen.
   * **Keywords:** Deine Liste hineinkopieren – z. B. direkt aus Excel, Google Sheets oder deinem SEO-Tool (ein Keyword pro Zeile, optional mit Suchvolumen dahinter).
5. Klicke auf den grünen Button **„Clustering starten & Excel laden“**.

Sobald die Berechnung fertig ist, lädt dein Browser die fertige `.xlsx`-Datei automatisch herunter und zeigt eine Vorschau der Tabelle direkt im Notebook an.

## Aufbau der fertigen Excel-Tabelle

Die Ergebnisse sind automatisch nach dem gesamten Suchvolumen-Potenzial der Gruppen absteigend sortiert:

| Spalte | Bedeutung |
| :--- | :--- |
| **Cluster_ID** | Nummer der zusammengehörigen Keyword-Gruppe |
| **Cluster_Name** | Haupt-Thema der Gruppe (automatisch benannt nach dem stärksten Keyword) |
| **Suchintention** | Geschätzte Absicht hinter der Suche (informieren, vergleichen, kaufen, navigieren) |
| **Keyword** | Der ursprüngliche Suchbegriff |
| **Fokus_Begriff** | Der bereinigte Kernbegriff, den die KI zur Trennung genutzt hat |
| **Suchvolumen** | Monatliche Suchanfragen des einzelnen Keywords |
| **Cluster_Total_Vol** | Aufsummiertes Gesamtsuchvolumen der kompletten Gruppe (hilft bei der Priorisierung) |

## Gut zu wissen

* **Schneller Modus-Wechsel:** Du kannst jederzeit zwischen *Landingpages* und *Themen-Kategorien* wechseln oder Stoppwörter ergänzen und erneut auf den Start-Button klicken – der Code muss dafür nicht neu gestartet werden.
* **Erster Durchlauf:** Beim allerersten Klick auf Start lädt Google Colab einmalig das KI-Sprachmodell im Hintergrund herunter (dauert ca. 15–30 Sekunden). Jeder weitere Durchlauf danach ist in wenigen Sekunden fertig.
* **Verwendete Pakete:** `sentence-transformers`, `scikit-learn`, `pandas`, `numpy`, `openpyxl` und `ipywidgets` (werden beim Start automatisch in Colab installiert).
