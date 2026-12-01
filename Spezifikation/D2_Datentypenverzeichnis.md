# D2 - Datentypenverzeichnis

D2 beschreibt die fachlichen Datentypen von CampusSplit, die im Datenmodell [D1](D1_Datenmodell.md) verwendet werden. Jeder Eintrag nennt die Bedeutung des Typs, seinen Wertebereich und die Prüfungen, die für ihn gelten. Eine Prüfung, die zu einem Typ gehört, steht nur hier. Andere Bausteine verweisen darauf.

Einfache Standardtypen werden hier nicht erklärt, sondern in D1 direkt verwendet: Text, Zahl, Ja/Nein, Datum (ein Kalendertag ohne Uhrzeit), Zeitpunkt (Tag mit Uhrzeit) und E-Mail-Adresse. Wie die Typen technisch gespeichert oder umgesetzt werden, steht in der Architektur.

# D2.1 Typenkatalog

| Typ | Art | Bedeutung | Beschrieben in |
| --- | --- | --------- | -------------- |
| Identifier | Kennung | Bezeichnet eine Entität eindeutig | [D2.2](#d22-identifier) |
| MoneyAmountDT | Zusammengesetzter Wert | Geldbetrag mit Währung | [D2.3](#d23-moneyamountdt) |
| CurrencyCodeDT | Aufzählung | Währung eines Geldbetrags | [D2.4](#d24-currencycodedt) |
| ExchangeRateDT | Zusammengesetzter Wert | Wechselkurs zwischen zwei Währungen | [D2.4a](#d24a-exchangeratedt) |
| MembershipRoleDT | Aufzählung | Rolle eines Benutzers in einer Gruppe | [D2.5](#d25-membershiproledt) |
| SplitMethodDT | Aufzählung | Art der Kostenaufteilung | [D2.6](#d26-splitmethoddt) |
| ExportFormatDT | Aufzählung | Format einer Ausgabenübersicht | [D2.7](#d27-exportformatdt) |

# D2.2 Identifier

Ein Identifier ist die Kennung einer Entität in [D1](D1_Datenmodell.md). Jede Entität hat genau einen Identifier, zum Beispiel [User](D1_Datenmodell.md#user), [Group](D1_Datenmodell.md#group) und [Expense](D1_Datenmodell.md#expense).

### Wertebereich

Ein Identifier ist ein Wert ohne fachliche Bedeutung. Man kann aus ihm nichts über Reihenfolge, Art oder Inhalt der Entität ablesen.

### Prüfungen

- Kein Identifier wird innerhalb desselben Entitätstyps zweimal vergeben.
- Der Wert ändert sich nach dem Anlegen nie mehr.
- Nach dem Löschen einer Entität wird ihr Identifier nicht erneut vergeben.

### Gleichheit und Ordnung

Zwei Identifier sind gleich, wenn ihre Werte übereinstimmen. Sortiert wird nie nach Identifier, sondern nach Attributen wie createdAt, expenseDate oder name.

# D2.3 MoneyAmountDT

Ein MoneyAmountDT ist ein Geldbetrag mit Währung. Er wird verwendet für den Originalbetrag und den Abrechnungsbetrag einer [Expense](D1_Datenmodell.md#expense), für [ExpenseShare](D1_Datenmodell.md#expenseshare), für Salden, für Ausgleichsvorschläge und für Rückzahlungen.

### Aufbau

| Bestandteil | Typ | Beschreibung |
| ----------- | --- | ------------ |
| value | Dezimalzahl mit zwei Nachkommastellen | Höhe des Betrags |
| currency | [CurrencyCodeDT](#d24-currencycodedt) | Währung des Betrags |

Betrag und Währung gehören immer zusammen. Ein Betrag ohne Währung kann nicht ausgewertet werden.

### Wertebereich

Der Betrag hat immer genau zwei Nachkommastellen, also centgenau.

| Beispiel | Bedeutung |
| -------- | --------- |
| 0.00 EUR | Kein Betrag |
| 10.00 EUR | Zehn Euro |
| 30.00 USD | Dreißig US-Dollar (Originalbetrag einer Ausgabe in Fremdwährung) |
| -5.00 EUR | Saldo von minus fünf Euro |

### Prüfungen

- Der Betrag einer Ausgabe ist größer als 0.00.
- Der Betrag einer Rückzahlung ist größer als 0.00.
- Ein Kostenanteil ist nie negativ, er darf aber 0.00 sein.
- Ein Saldo darf positiv, negativ oder 0.00 sein. Positiv heißt: Das Mitglied bekommt Geld zurück. Negativ heißt: Das Mitglied schuldet Geld.
- Die Summe der Kostenanteile einer Ausgabe ist genau der Abrechnungsbetrag in Gruppenwährung.
- Die Summe aller Salden einer Gruppe ist immer 0.00.

### Rundung

Lässt sich ein Betrag nicht glatt teilen, bleibt ein Rest von einem oder mehreren Cent. Beispiel: 10.00 EUR auf drei Personen ergeben 3.34, 3.33 und 3.33. Bei gleicher Eingabe entsteht immer dieselbe Verteilung. Die Summe der Teilbeträge ist immer genau der Gesamtbetrag. Wie der Rest verteilt wird, steht in [AF-01](F3-anwendungsfunktionen.md#af-01--kostenanteile-berechnen).

### Gleichheit und Ordnung

Zwei Beträge sind gleich, wenn Betrag und Währung übereinstimmen. Beträge in verschiedenen Währungen sind ohne Umrechnung weder gleich noch vergleichbar (siehe [ExchangeRateDT](#d24a-exchangeratedt)). Beträge in derselben Währung lassen sich der Größe nach ordnen: -5.00 EUR < 0.00 EUR < 10.00 EUR.

# D2.4 CurrencyCodeDT

Ein CurrencyCodeDT bezeichnet die Währung eines Geldbetrags. Er ist Teil von [MoneyAmountDT](#d23-moneyamountdt).

### Wertebereich

| Wert | Bedeutung |
| ---- | --------- |
| EUR | Euro |
| USD | US-Dollar |

Weitere Währungen sind nicht zulässig. Das gilt für Gruppen und für Ausgaben.

### Prüfungen

- Jede Gruppe hat genau eine Gruppenwährung (siehe [Group.currency](D1_Datenmodell.md#group)). Sie ändert sich nicht.
- Eine Ausgabe darf in einer anderen Währung als der Gruppenwährung erfasst werden. Dann wird sie mit einem [ExchangeRateDT](#d24a-exchangeratedt) in die Gruppenwährung umgerechnet.
- Salden und Ausgleichsvorschläge sind immer in der Gruppenwährung. Verschiedene Währungen werden nie gemischt.

### Gleichheit und Ordnung

Zwei Währungscodes sind gleich, wenn der Code übereinstimmt. Eine Ordnung gibt es nicht.

# D2.4a ExchangeRateDT

Ein ExchangeRateDT ist ein Wechselkurs. Er gehört zu einer [Expense](D1_Datenmodell.md#expense), die in einer anderen Währung als der Gruppenwährung erfasst wurde.

### Aufbau

| Bestandteil | Typ | Beschreibung |
| ----------- | --- | ------------ |
| fromCurrency | [CurrencyCodeDT](#d24-currencycodedt) | Währung der Ausgabe |
| toCurrency | [CurrencyCodeDT](#d24-currencycodedt) | Gruppenwährung |
| rate | Dezimalzahl | Faktor von fromCurrency nach toCurrency |
| date | Datum | Tag, für den der Kurs gilt |

### Prüfungen

- Der Kurs ist größer als 0.
- fromCurrency und toCurrency sind verschieden.
- Ein Kurs ist nur nötig, wenn Währung der Ausgabe und Gruppenwährung verschieden sind (siehe [AF-05](F3-anwendungsfunktionen.md#af-05--fremdwährungsbetrag-umrechnen)).
- Der Kurs stammt vom Wechselkursdienst und wird nie geschätzt oder angenommen (siehe [S1.1](S1_Nachbarsysteme.md#s11-ns-01-frankfurter-wechselkursdienst)).
- Das Datum des Kurses liegt nicht nach dem Datum der Ausgabe. Gibt es für den Tag keinen Kurs, gilt der letzte davor.
- Originalbetrag, Originalwährung, Kurs und Kursdatum bleiben an der Ausgabe gespeichert.

### Gleichheit und Ordnung

Zwei Wechselkurse sind gleich, wenn fromCurrency, toCurrency, rate und date übereinstimmen. Eine Ordnung gibt es nicht.

# D2.5 MembershipRoleDT

Ein MembershipRoleDT ist die Rolle eines Benutzers in einer Gruppe. Er wird bei [Membership](D1_Datenmodell.md#membership).role verwendet.

### Wertebereich

| Wert | Bedeutung |
| ---- | --------- |
| ADMIN | Gruppenadministrator mit zusätzlichen Verwaltungsrechten |
| MEMBER | Gruppenmitglied |

### Rechte je Rolle

| Recht | ADMIN | MEMBER |
| ----- | :---: | :----: |
| Gruppendaten und Ausgaben ansehen | Ja | Ja |
| Ausgaben erfassen, bearbeiten, löschen | Ja | Ja |
| Belege zu Ausgaben hinzufügen und entfernen | Ja | Ja |
| Salden anzeigen | Ja | Ja |
| Rückzahlung erfassen | Ja | Nur als Schuldner oder Gläubiger des Vorschlags |
| Rückzahlung stornieren | Ja | Nur als Sender oder Empfänger, solange sie nicht storniert ist |
| Ausgabenübersicht exportieren | Ja | Ja |
| Mitglieder hinzufügen | Ja | Nein |
| Gruppe archivieren und wiederherstellen | Ja | Nein |
| Gruppe löschen | Ja | Nein |

### Prüfungen

- Wer eine Gruppe erstellt, bekommt in ihr die Rolle ADMIN.
- Jede Gruppe hat mindestens einen ADMIN.
- Ein Benutzer hat in einer Gruppe genau eine Rolle.
- Eine Rolle gilt nur in der Gruppe, in der sie vergeben wurde.
- Bei Rückzahlungen zählt zusätzlich, ob die Person am Vorgang beteiligt ist (siehe Tabelle).

### Gleichheit und Ordnung

Zwei Rollen sind gleich, wenn der Wert übereinstimmt. Eine Ordnung gibt es nicht. Was jemand darf, ergibt sich aus der Tabelle oben.

# D2.6 SplitMethodDT

Ein SplitMethodDT legt fest, wie eine [Expense](D1_Datenmodell.md#expense) auf die Beteiligten verteilt wird. Die Aufteilung geschieht in der Gruppenwährung, also nach einer Umrechnung mit [ExchangeRateDT](#d24a-exchangeratedt).

### Wertebereich

| Wert | Bedeutung |
| ---- | --------- |
| EQUAL | Der Betrag wird gleichmäßig auf alle Beteiligten verteilt |
| CUSTOM_AMOUNT | Für jeden Beteiligten wird ein eigener Betrag angegeben |

Beispiel EQUAL: 30.00 EUR auf drei Personen ergeben 10.00, 10.00 und 10.00.

Beispiel CUSTOM_AMOUNT: 30.00 EUR, aufgeteilt in 5.00, 15.00 und 10.00.

### Prüfungen

- Mindestens ein Gruppenmitglied ist beteiligt.
- Alle Beteiligten und der Zahler sind Mitglieder der Gruppe.
- Kein Kostenanteil ist negativ.
- Die Anteile ergeben zusammen genau den Abrechnungsbetrag (siehe [MoneyAmountDT](#d23-moneyamountdt)).

### Gleichheit und Ordnung

Zwei Aufteilungsarten sind gleich, wenn der Wert übereinstimmt. Eine Ordnung gibt es nicht.

### Erweiterung

Eine prozentuale Aufteilung gibt es in der ersten Version nicht. Käme sie dazu, wären [F2](F2-anwendungsfälle.md), [F3](F3-anwendungsfunktionen.md), [D1](D1_Datenmodell.md), D2 und [B1](B1_Dialogspezifikation.md) betroffen.

# D2.7 ExportFormatDT

Ein ExportFormatDT legt das Format einer Ausgabenübersicht fest. Er wird beim Export verwendet (siehe [F2](F2-anwendungsfälle.md)).

### Wertebereich

| Wert | Bedeutung |
| ---- | --------- |
| PDF | Lesbares Dokument |
| CSV | Tabelle zur Weiterverarbeitung |

### Prüfungen

- Ein Export gehört zu genau einer Gruppe.
- Nur Mitglieder dieser Gruppe dürfen exportieren.
- Beträge stehen in der Gruppenwährung. Bei Ausgaben in Fremdwährung stehen zusätzlich Originalbetrag, Originalwährung und Kurs.

Welche Inhalte ein Export hat, steht in [B3](B3_Druckausgaben.md) und [AF-04](F3-anwendungsfunktionen.md#af-04--exportdaten-aufbereiten).

### Gleichheit und Ordnung

Zwei Exportformate sind gleich, wenn der Wert übereinstimmt. Eine Ordnung gibt es nicht.

# D2.8 Notationskonventionen

In D1 und D2 gelten diese Schreibweisen:

| Notation | Bedeutung |
| -------- | --------- |
| T | Genau ein Wert vom Typ T |
| T \[0..1\] | Kein oder ein Wert |
| T \[n..m\] | Zwischen n und m Werte |
| Set&lt;T&gt; | Sammlung ohne Duplikate und ohne Reihenfolge |
| List&lt;T&gt; | Sammlung mit Reihenfolge |

# D2.9 Nicht Bestandteil von D2

| Thema | Wo es steht |
| ----- | ----------- |
| Speicherung und technische Typen | Architektur |
| Eingabefelder und ihre Pflichtangaben | [B1](B1_Dialogspezifikation.md) |
| Passwortregeln | [N2](N2_Querschnittskonzepte.md) |
| Zwischenspeicherung von Wechselkursen | Architektur |
| Echte Zahlungen | Gibt es in CampusSplit nicht |

# D2.10 Querverweise

| Baustein | Bezug zu D2 |
| -------- | ----------- |
| [D1](D1_Datenmodell.md) | Verwendet die Typen in seinen Entitäten |
| [F2](F2-anwendungsfälle.md) | Die Use Cases nutzen die Typen und die Rechte je Rolle |
| [F3](F3-anwendungsfunktionen.md) | Die Funktionen rechnen mit Geldbeträgen, Kursen und Aufteilungsarten |
| [B1](B1_Dialogspezifikation.md) | Eingabefelder und Auswahllisten nutzen die Typen |
| [B3](B3_Druckausgaben.md) | Exporte nutzen ExportFormatDT, MoneyAmountDT und ExchangeRateDT |
| [S1](S1_Nachbarsysteme.md) | Der Wechselkursdienst liefert die Werte für ExchangeRateDT |
| [N1](N1_Nichtfunktionale_Anforderungen.md) | Qualitätsanforderungen zu Genauigkeit und Datenschutz |
| [N2](N2_Querschnittskonzepte.md) | Berechtigungen und Datenintegrität verweisen auf die Prüfungen in D2 |
| [E2](E2_Glossar.md) | Begriffe wie Geldbetrag, Währung, Rolle, Saldo |
