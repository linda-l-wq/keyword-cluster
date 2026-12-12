# KI Keyword-Clustering Tool (Google Colab)

Mit diesem Tool sortierst du große Keyword-Listen automatisch in thematisch passende Gruppen (Cluster) – komplett ohne Programmierkenntnisse über ein einfaches Eingabefenster. Am Ende erhältst du eine fertige **Excel-Tabelle** zum Herunterladen.

## Was das Tool für dich übernimmt

- **Einfaches Eingabefenster:** Kein Suchen oder Ändern im Code nötig. Kopiere deine Keywords (mit oder ohne Suchvolumen) einfach direkt in das Textfeld.
- **Automatisches Aufräumen:** Doppelte Keywords werden entfernt (das höchste Suchvolumen bleibt erhalten) und Zahlenformate wie `1.2k` oder `10-50` werden automatisch umgerechnet.
- **Stoppwort-Filter:** Begriffe, die du nicht brauchst (z. B. *kostenlos*, *jobs*, *praktikum*), kannst du vorab mit einem Klick herausfiltern.
- **KI-Gruppierung:** Ein Sprachmodell erkennt, welche Suchbegriffe inhaltlich zusammengehören, und fasst sie zu sinnvollen Themenblöcken zusammen.
- **Suchintention erkennen:** Jedem Keyword wird automatisch eine Suchabsicht zugeordnet (*Informational*, *Commercial*, *Transactional* oder *Navigational*).

## So nutzt du es (Schritt für Schritt)

1. Öffne das Skript in **Google Colab** (du benötigst nur ein normales Google-Konto).
2. Klicke oben links neben dem Code auf den **Play-Button (Ausführen)**.
3. Kurz warten: Unter dem Code öffnet sich nun automatisch das **Bedienfeld**.
4. Fülle die Felder nach Bedarf aus:
   - **Dateiname:** Wie deine fertige Excel-Datei heißen soll.
   - **Stoppwörter *(optional)*:** Wörter mit Komma getrennt eintragen, falls bestimmte Keywords ignoriert werden sollen.
   - **Cluster-Größe:** Schieberegler für die Feinheit der Gruppen *(kleinerer Wert = viele kleine Gruppen | größerer Wert = weniger, größere Gruppen | Standard: `1.5`)*.
   - **Keywords:** Deine Liste hineinkopieren – z. B. direkt aus Excel, Google Sheets oder deinem SEO-Tool (ein Keyword pro Zeile, optional mit Suchvolumen dahinter).
5. Klicke auf den grünen Button **„🚀 Clustering starten & Excel herunterladen“**.

Sobald die Berechnung durchgelaufen ist, lädt dein Browser die fertige `.xlsx`-Datei automatisch herunter.

## Aufbau der fertigen Excel-Tabelle

| Spalte | Bedeutung |
| :--- | :--- |
| **Cluster_ID** | Fortlaufende Nummer der Gruppe |
| **Cluster_Name** | Name des Themas (automatisch benannt nach dem stärksten Keyword der Gruppe) |
| **Suchintention** | Was der Nutzer vorhat (z. B. informieren, vergleichen oder kaufen) |
| **Keyword** | Der einzelne Suchbegriff |
| **Suchvolumen** | Monatliche Suchanfragen als saubere Zahl |

## Gut zu wissen

- **Schnelle Anpassung:** Wenn dir die Gruppen beim ersten Versuch zu grob oder zu klein sind, verschiebe einfach den Regler bei **Cluster-Größe** und klicke erneut auf Start. Du musst den Code dafür nicht neu laden.
- **Erster Durchlauf:** Beim allerersten Klick auf Start lädt Google Colab im Hintergrund einmalig das KI-Sprachmodell herunter (dauert ca. 10–20 Sekunden). Jeder weitere Klick geht danach deutlich schneller.
