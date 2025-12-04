# Immobilien-Kalkulator – Ein- & Mehrfamilienhaus (Web App)

Diese kleine Web-App hilft dir dabei, den Ankauf eines Ein- oder Mehrfamilienhauses schnell als **Go/No-Go** zu bewerten.  
Im Fokus stehen:

- Gesamtkosten (Kauf + Nebenkosten + Renovierung)
- Jahres-Cashflow vor Steuern
- Zinsbelastung
- optionaler Effekt der **Denkmal-AfA**
- Projekt-Ergebnis **mit** und **ohne** Denkmal-AfA inkl. Deal-Ampel (grün / rot)

> ⚠️ **Hinweis:** Das Tool ersetzt keine Steuer-, Rechts- oder Finanzierungsberatung.
> Es ist ein pragmatischer Projektentwickler-Check für die erste Einschätzung.

---

## 🔧 Funktionen im Überblick

### Eingaben

Folgende Parameter können eingegeben werden:

- **Kaufpreis**  
- **Nebenkosten in %**  
  Grunderwerbsteuer, Notar, Makler etc. (als Prozent vom Kaufpreis)  
- **Renovierungs-/Sanierungskosten**  
  einmalige Capex zum Ankauf  
- **Mieteinnahmen pro Jahr (kalt)**  
- **Bewirtschaftungskosten pro Jahr**  
  z. B. Rücklagen, Verwaltung, Leerstand  
- **Finanzierungszins (%)**  
  Nominalzins des Darlehens; vereinfacht wird nur der Zins auf den Kaufpreis betrachtet  
- **Denkmal-AfA (%) pro Jahr**  
  0 eintragen, falls kein Denkmalobjekt  
- **Haltedauer (Jahre)**  
- **persönlicher Steuersatz (%)**  
  Steuersatz auf Mieteinkünfte

### Berechnungen

Das Tool berechnet u. a.:

1. **Gesamtkosten**

```text
Gesamtkosten = Kaufpreis
             + Kaufpreis * Nebenkosten(%)
             + Renovierungskosten
```

2. **Jahreszinslast** (vereinfachend auf den Kaufpreis)

```text
Zins pro Jahr = Kaufpreis * Zins(%)
```

3. **Jahres-Cashflow vor Steuern**

```text
Cashflow/Jahr = Mieteinnahmen/Jahr
              – Bewirtschaftungskosten/Jahr
              – Zins/Jahr
```

4. **Denkmal-AfA pro Jahr** (vereinfachend auf den Kaufpreis)

```text
AfA/Jahr = Kaufpreis * Denkmal-AfA(%)
```

5. **Steuerersparnis durch Denkmal-AfA**

```text
Steuerersparnis/Jahr = AfA/Jahr * Steuersatz
Steuerersparnis gesamt = Steuerersparnis/Jahr * Haltedauer
```

6. **Projekt-Ergebnis ohne Denkmal-AfA**

```text
Ergebnis ohne AfA = Cashflow/Jahr * Haltedauer – Gesamtkosten
```

7. **Projekt-Ergebnis mit Denkmal-AfA**

```text
Ergebnis mit AfA = Ergebnis ohne AfA + Steuerersparnis gesamt
```

### Deal-Ampel

Für das Projekt-Ergebnis **mit** und **ohne** Denkmal-AfA wird jeweils eine Ampel angezeigt:

- **Grün (positiv)**: Projekt tragfähig  
- **Rot (negativ)**: Projekt kritisch  
- **Neutral**: 0 oder keine Eingaben

---

## 🚀 Nutzung (lokal)

1. Repository klonen oder ZIP herunterladen.
2. Die Datei **`index.html`** lokal im Browser öffnen (Doppelklick reicht).
3. Eingabefelder ausfüllen – die Berechnung erfolgt automatisch (Live-Update) oder per Klick auf **„Berechnen“**.

---

## 🌐 Deployment auf GitHub Pages

1. Neues Repository auf GitHub anlegen (z. B. `immobilien-kalkulator`).
2. Die Datei **`index.html`** in das Repository hochladen (oder committen und pushen).
3. Optional diese Datei als **`README.md`** hinzufügen.
4. In den **Repository Settings** unter **Pages**:
   - **Source**: Branch `main` (oder `master`)
   - **Root** auswählen (Ordner `/`)
5. Speichern – nach ein paar Sekunden/Minuten ist die App unter der angezeigten GitHub-Pages-URL erreichbar.

---

## 🧮 Modell-Annahmen & Vereinfachungen

Zur schnellen Entscheidungsfindung wurden ein paar Dinge bewusst vereinfacht:

- **Keine Tilgung**: Es wird nur die Zinslast auf den Kaufpreis betrachtet, keine Tilgungsanteile.
- **Keine Verkaufssituation (Exit)**: Das Modell betrachtet primär die Haltedauer und laufenden Cashflows, nicht den späteren Verkaufserlös.
- **Denkmal-AfA vereinfacht**: Die AfA wird pauschal auf den Kaufpreis angewendet (in der Realität ist die Bemessungsgrundlage differenzierter).
- **Keine Differenzierung nach Bodenwert / Gebäudewert**, keine Bodenwertverzinsung.
- **Keine detaillierte Steuerlogik**: Pauschaler Steuersatz auf AfA-Effekt.

Für ernsthafte Investitionsentscheidungen sollten zusätzlich u. a. betrachtet werden:

- detaillierter Finanzierungsplan (Tilgungsanteil, Zinsbindung, Restschuld)
- Exit-Szenario (Faktor, Verkaufserlös, IRR / Kapitalwert)
- Mietsteigerung, Kostensteigerung, Instandhaltungszyklen
- genaue steuerliche und rechtliche Rahmenbedingungen

---

## 🔮 Mögliche Erweiterungen

Wenn du das Tool weiter ausbauen möchtest, bieten sich u. a. an:

- **Exit-Szenario hinzufügen**:
  - Eingaben: Verkaufspreis/Faktor, Verkaufsjahr, Verkaufskosten (%)
  - Berechnung: Netto-Verkaufserlös, IRR, Kapitalwert
- **Tilgungsanteil** in die Cashflows integrieren
- **Mehrere Szenarien** (Bestand, Optimierung, Leerstand, Worst Case)
- **Export-Funktion** (z. B. Download als JSON oder CSV)

---

## ⚖️ Haftungsausschluss

Diese Anwendung dient ausschließlich der **groben, unverbindlichen Vorabkalkulation** und ersetzt keine individuelle Beratung durch Steuerberater, Wirtschaftsprüfer, Rechtsanwälte oder Banken.

Nutzung auf eigene Verantwortung.
