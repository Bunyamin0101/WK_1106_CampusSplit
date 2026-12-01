# D1 - Datenmodell

D1 beschreibt das fachliche Datenmodell von CampusSplit. Es legt fest, welche Informationen das System verarbeitet und wie sie fachlich zusammenhängen. Es beschreibt keine Datenbank. Tabellen, Spaltentypen und technische Speicherung stehen in der Architektur.

Im Mittelpunkt stehen Benutzer, Gruppen, Mitgliedschaften, Ausgaben, Kostenanteile und Rückzahlungen. Salden und Ausgleichsvorschläge werden daraus berechnet und nicht gespeichert (siehe [D1.3](#d13-abgeleitete-informationen)).

## D1.1 Überblick

CampusSplit verwaltet gemeinsame Ausgaben in Gruppen. Ein Benutzer kann in mehreren Gruppen Mitglied sein. Jede Gruppe hat eine feste Gruppenwährung. In einer Gruppe werden Ausgaben erfasst, auch in einer anderen Währung als der Gruppenwährung. Dann wird der Betrag mit einem Wechselkurs in die Gruppenwährung umgerechnet (siehe [S1](S1_Nachbarsysteme.md)). Jede Ausgabe hat einen Zahler und wird in Kostenanteile für die Beteiligten aufgeteilt. Wer einem anderen Geld zurückgibt, erfasst eine Rückzahlung.

Das Modell hat drei fachliche Komponenten:

| Komponente | Entitäten |
| ---------- | --------- |
| Benutzer und Gruppen | [User](#user), [Group](#group), [Membership](#membership) |
| Ausgaben | [Expense](#expense), [ExpenseShare](#expenseshare), [Category](#category), [Receipt](#receipt), [ExpenseChange](#expensechange) |
| Rückzahlungen | [Repayment](#repayment) |

```mermaid
erDiagram
    USER ||--o{ MEMBERSHIP : hat
    GROUP ||--o{ MEMBERSHIP : enthaelt
    USER ||--o{ GROUP : erstellt
    GROUP ||--o{ EXPENSE : enthaelt
    USER ||--o{ EXPENSE : bezahlt
    USER ||--o{ EXPENSE : erfasst
    CATEGORY |o--o{ EXPENSE : ordnet_ein
    EXPENSE ||--|{ EXPENSE_SHARE : besteht_aus
    USER ||--o{ EXPENSE_SHARE : schuldet
    EXPENSE ||--o{ RECEIPT : hat
    USER ||--o{ RECEIPT : laedt_hoch
    EXPENSE ||--o{ EXPENSE_CHANGE : protokolliert
    GROUP ||--o{ REPAYMENT : enthaelt
    USER ||--o{ REPAYMENT : sendet
    USER ||--o{ REPAYMENT : empfaengt
    EXPENSE |o--o{ REPAYMENT : wird_zugeordnet

    USER {
        Identifier id
        Text name
        Email email
        Text passwort_optional
        Text googleKennung_optional
        Timestamp createdAt
        Timestamp updatedAt
    }

    GROUP {
        Identifier id
        Text name
        Text description_optional
        CurrencyCodeDT currency
        Timestamp archivedAt_optional
        Timestamp createdAt
        Timestamp updatedAt
    }

    MEMBERSHIP {
        Identifier id
        MembershipRoleDT role
        Timestamp joinedAt
    }

    EXPENSE {
        Identifier id
        Text description
        MoneyAmountDT originalAmount
        MoneyAmountDT settlementAmount
        ExchangeRateDT exchangeRate_optional
        SplitMethodDT splitMethod
        Date expenseDate
        Timestamp createdAt
        Timestamp updatedAt
    }

    EXPENSE_SHARE {
        Identifier id
        MoneyAmountDT shareAmount
    }

    CATEGORY {
        Identifier id
        Text name
    }

    RECEIPT {
        Identifier id
        Text filename
        Text mediaType
        Timestamp createdAt
    }

    EXPENSE_CHANGE {
        Identifier id
        Text actorName
        Text details
        Timestamp createdAt
    }

    REPAYMENT {
        Identifier id
        MoneyAmountDT amount
        Date paymentDate
        Text requestKey_optional
        Text expenseDescription_optional
        Timestamp cancelledAt_optional
        Text cancellationReason_optional
        Timestamp createdAt
    }
```

## D1.2 CampusSplit-Daten

Jede Entität hat eine Kennung ([Identifier](D2_Datentypenverzeichnis.md#d22-identifier)). Für Gruppen, Ausgaben und die übrigen Entitäten gibt es keinen fachlichen Schlüssel, der von selbst eindeutig wäre. Beim Benutzer ist die E-Mail-Adresse eindeutig, sie kann sich aber ändern. Deshalb gibt es die Kennung. Bezüge zwischen Entitäten stehen unter „Beziehungen" und nicht als Attribute.

### User

Ein User ist eine registrierte Person.

| Attribut | Typ | Beschreibung |
| -------- | --- | ------------ |
| id | [Identifier](D2_Datentypenverzeichnis.md#d22-identifier) | Kennung des Benutzers. |
| name | Text | Anzeigename. |
| email | Email | E-Mail-Adresse zur Anmeldung. |
| passwort | Text \[0..1\] | Passwort für die Anmeldung. Bei einem reinen Google-Konto nicht gesetzt. |
| googleKennung | Text \[0..1\] | Kennung des verknüpften Google-Kontos. |
| createdAt | Timestamp | Zeitpunkt der Registrierung. |
| updatedAt | Timestamp | Zeitpunkt der letzten Änderung. |

### Beziehungen

- Ein User kann Mitglied in mehreren Gruppen sein (über [Membership](#membership)).
- Ein User kann Gruppen erstellen, Ausgaben bezahlen und erfassen, Kostenanteile haben, Belege hochladen und Rückzahlungen senden oder empfangen.

### Invarianten

- Das Passwort wird nie im Klartext gespeichert (INV-09).
- Ein Google-Konto gehört höchstens einem User. Gleiche E-Mail-Adressen führen nicht automatisch zur Verknüpfung.

### Group

Eine Group ist eine Gruppe, in der gemeinsame Ausgaben verwaltet werden, zum Beispiel eine Wohngemeinschaft, eine Reisegruppe oder eine Projektgruppe.

| Attribut | Typ | Beschreibung |
| -------- | --- | ------------ |
| id | [Identifier](D2_Datentypenverzeichnis.md#d22-identifier) | Kennung der Gruppe. |
| name | Text | Name der Gruppe. |
| description | Text \[0..1\] | Beschreibung. |
| currency | [CurrencyCodeDT](D2_Datentypenverzeichnis.md#d24-currencycodedt) | Gruppenwährung. In ihr werden Salden und Ausgleichsvorschläge berechnet. |
| archivedAt | Timestamp \[0..1\] | Zeitpunkt der Archivierung. Nicht gesetzt, solange die Gruppe aktiv ist. |
| createdAt | Timestamp | Zeitpunkt der Erstellung. |
| updatedAt | Timestamp | Zeitpunkt der letzten Änderung. |

### Beziehungen

- Eine Group hat genau einen Ersteller (User) und mindestens eine [Membership](#membership).
- Eine Group enthält beliebig viele [Expense](#expense) und [Repayment](#repayment).

### Invarianten

- Der Name ist nicht leer.
- Die Gruppenwährung wird bei der Erstellung festgelegt und ändert sich nicht.
- Der Ersteller ist Mitglied und hat die Rolle ADMIN.
- Eine archivierte Gruppe bleibt einsehbar. Ausgaben und Rückzahlungen können weiter korrigiert werden. Archivieren ist kein Löschen.

### Membership

Eine Membership ist die Mitgliedschaft eines Users in einer Group. Sie löst die n:m-Beziehung zwischen beiden auf und trägt die Rolle.

| Attribut | Typ | Beschreibung |
| -------- | --- | ------------ |
| id | [Identifier](D2_Datentypenverzeichnis.md#d22-identifier) | Kennung der Mitgliedschaft. |
| role | [MembershipRoleDT](D2_Datentypenverzeichnis.md#d25-membershiproledt) | Rolle in dieser Gruppe. |
| joinedAt | Timestamp | Zeitpunkt des Beitritts. |

### Beziehungen

- Eine Membership gehört genau zu einem User und genau zu einer Group.

### Invarianten

- Ein User hat in einer Group höchstens eine Membership.
- Die Rolle gilt nur in dieser Group. Was die Rolle erlaubt, steht in [D2.5](D2_Datentypenverzeichnis.md#d25-membershiproledt).

### Expense

Eine Expense ist eine gemeinsame Ausgabe in einer Group, zum Beispiel ein Einkauf, eine Unterkunft oder eine Fahrt. Sie kann in einer anderen Währung als der Gruppenwährung erfasst werden.

| Attribut | Typ | Beschreibung |
| -------- | --- | ------------ |
| id | [Identifier](D2_Datentypenverzeichnis.md#d22-identifier) | Kennung der Ausgabe. |
| description | Text | Beschreibung. |
| originalAmount | [MoneyAmountDT](D2_Datentypenverzeichnis.md#d23-moneyamountdt) | Betrag und Währung, wie erfasst. |
| settlementAmount | [MoneyAmountDT](D2_Datentypenverzeichnis.md#d23-moneyamountdt) | Abrechnungsbetrag in Gruppenwährung. |
| exchangeRate | [ExchangeRateDT](D2_Datentypenverzeichnis.md#d24a-exchangeratedt) \[0..1\] | Verwendeter Kurs. Nur bei abweichender Währung. |
| splitMethod | [SplitMethodDT](D2_Datentypenverzeichnis.md#d26-splitmethoddt) | Art der Aufteilung (gleichmäßig oder individuell). |
| expenseDate | Date | Datum der Ausgabe. |
| createdAt | Timestamp | Zeitpunkt der Erfassung. |
| updatedAt | Timestamp | Zeitpunkt der letzten Änderung. |

### Beziehungen

- Eine Expense gehört zu genau einer Group.
- Eine Expense hat genau einen Zahler und genau einen erfassenden Benutzer (beide User).
- Eine Expense hat mindestens einen [ExpenseShare](#expenseshare).
- Eine Expense kann eine [Category](#category) haben, [Receipt](#receipt) (höchstens 5) und [ExpenseChange](#expensechange).

### Invarianten

- Sind Originalwährung und Gruppenwährung gleich, ist settlementAmount gleich originalAmount und exchangeRate nicht gesetzt.
- Sind sie verschieden, gibt es einen exchangeRate, und settlementAmount ist originalAmount mal Kurs (siehe [AF-05](F3-anwendungsfunktionen.md#af-05--fremdwährungsbetrag-umrechnen)).
- Weitere Regeln: INV-03, INV-05.

### ExpenseShare

Ein ExpenseShare ist der Kostenanteil eines Mitglieds an einer Expense, immer in Gruppenwährung. Eine Ausgabe kann auf alle oder auf einzelne Mitglieder aufgeteilt werden.

| Attribut | Typ | Beschreibung |
| -------- | --- | ------------ |
| id | [Identifier](D2_Datentypenverzeichnis.md#d22-identifier) | Kennung des Kostenanteils. |
| shareAmount | [MoneyAmountDT](D2_Datentypenverzeichnis.md#d23-moneyamountdt) | Anteil in Gruppenwährung. |

### Beziehungen

- Ein ExpenseShare gehört zu genau einer Expense und genau einem User.

### Invarianten

- Pro Ausgabe hat ein User höchstens einen Kostenanteil.
- Ein Kostenanteil ist keine Zahlung, sondern ein fachlicher Anteil.
- Weitere Regeln: INV-04, INV-05.

### Category

Eine Category ordnet Ausgaben fachlich ein. Die Kategorien sind vorgegeben: Lebensmittel, Unterkunft, Fahrtkosten, Freizeit, Haushalt und Sonstiges. Kein Use Case legt Kategorien an oder ändert sie.

| Attribut | Typ | Beschreibung |
| -------- | --- | ------------ |
| id | [Identifier](D2_Datentypenverzeichnis.md#d22-identifier) | Kennung der Kategorie. |
| name | Text | Name der Kategorie. |

### Beziehungen

- Eine Category kann vielen Ausgaben zugeordnet sein. Eine Expense hat höchstens eine Category.

### Invarianten

- Der Name ist nicht leer.
- Kategorien ändern weder die Aufteilung noch die Salden.

### Receipt

Ein Receipt ist ein Beleg zu einer Ausgabe, zum Beispiel ein Foto oder PDF eines Kassenbons.

| Attribut | Typ | Beschreibung |
| -------- | --- | ------------ |
| id | [Identifier](D2_Datentypenverzeichnis.md#d22-identifier) | Kennung des Belegs. |
| filename | Text | Name der Datei. |
| mediaType | Text | Dateiart: JPEG, PNG oder PDF. |
| createdAt | Timestamp | Zeitpunkt des Hochladens. |

Ein Beleg hat kein eigenes Datum und keinen Aussteller. Es gilt das Datum der Ausgabe.

### Beziehungen

- Ein Receipt gehört zu genau einer Expense und wurde von genau einem User (Mitglied der Gruppe) hochgeladen.

### Invarianten

- Erlaubt sind JPEG, PNG und PDF, höchstens 10 MB je Datei und höchstens 5 Belege je Ausgabe.
- Mit der Ausgabe wird auch ihr Beleg gelöscht.

### ExpenseChange

Ein ExpenseChange hält fest, wer an einer Ausgabe oder ihren Belegen etwas geändert hat. Daraus entsteht die Änderungshistorie einer Gruppe.

| Attribut | Typ | Beschreibung |
| -------- | --- | ------------ |
| id | [Identifier](D2_Datentypenverzeichnis.md#d22-identifier) | Kennung des Eintrags. |
| actorName | Text | Name der handelnden Person zum Zeitpunkt der Änderung. |
| details | Text | Art des Vorgangs (Ausgabe angelegt, geändert oder gelöscht, Beleg hinzugefügt oder entfernt) und geänderte Felder. |
| createdAt | Timestamp | Zeitpunkt der Änderung. |

### Beziehungen

- Ein ExpenseChange gehört zu einer Group, bezieht sich auf eine Ausgabe und nennt die handelnde Person.
- Die Ausgabe und die Person sind nur als Kennung festgehalten, nicht als abhängige Beziehung.

### Invarianten

- Ein Eintrag wird nie geändert.
- Er bleibt erhalten, auch wenn die Ausgabe gelöscht wird.

### Repayment

Ein Repayment ist eine Rückzahlung zwischen zwei Mitgliedern einer Group. CampusSplit führt keine Zahlung aus. Die Rückzahlung hält nur fest, dass sie außerhalb stattgefunden hat.

| Attribut | Typ | Beschreibung |
| -------- | --- | ------------ |
| id | [Identifier](D2_Datentypenverzeichnis.md#d22-identifier) | Kennung der Rückzahlung. |
| amount | [MoneyAmountDT](D2_Datentypenverzeichnis.md#d23-moneyamountdt) | Betrag in Gruppenwährung. |
| paymentDate | Date | Datum der Rückzahlung. |
| requestKey | Text \[0..1\] | Kennung des Vorgangs, damit ein doppelt abgeschicktes Formular nur einmal gebucht wird. |
| expenseDescription | Text \[0..1\] | Beschreibung der zugeordneten Ausgabe zum Zeitpunkt der Rückzahlung. |
| cancelledAt | Timestamp \[0..1\] | Zeitpunkt der Stornierung. |
| cancellationReason | Text \[0..1\] | Grund der Stornierung. |
| createdAt | Timestamp | Zeitpunkt der Erfassung. |

Eine Rückzahlung ist aktiv oder storniert. Sie ist storniert, sobald cancelledAt gesetzt ist.

### Beziehungen

- Ein Repayment gehört zu einer Group. Es hat einen Sender, einen Empfänger und eine erfassende Person (alle User).
- Es kann einer Expense zugeordnet sein. Die Zuordnung ist nur ein Verweis, keine Abhängigkeit. Sie bleibt, wenn die Ausgabe geändert oder gelöscht wird.
- Wer storniert, wird festgehalten (User).

### Invarianten

- Sender und Empfänger sind verschieden und beide Mitglieder der Gruppe.
- Der Betrag ist größer als 0.00 und höchstens so hoch wie der offene Ausgleich (siehe [AF-06](F3-anwendungsfunktionen.md#af-06--rückzahlung-validieren-und-ausgabe-zuordnen)).
- Eine aktive Rückzahlung verringert den Saldo des Empfängers und erhöht den des Senders.
- Eine stornierte Rückzahlung bleibt gespeichert, ändert aber keinen Saldo mehr.
- Die Zuordnung zu einer Ausgabe verringert die Schuld nicht ein zweites Mal.

## D1.3 Abgeleitete Informationen

Diese Informationen werden nicht gespeichert, sondern aus Ausgaben, Kostenanteilen und aktiven Rückzahlungen berechnet:

| Information | Bedeutung | Berechnung |
| ----------- | --------- | ---------- |
| Saldo | Was ein Mitglied bekommt (positiv) oder schuldet (negativ), in Gruppenwährung | [AF-02](F3-anwendungsfunktionen.md#af-02--gruppensalden-berechnen) |
| Ausgleichsvorschlag | Welche Zahlung zwischen zwei Mitgliedern die Salden ausgleicht. Er ist keine Zahlung. | [AF-03](F3-anwendungsfunktionen.md#af-03--ausgleichsvorschläge-berechnen) |
| Exportdokument | Erzeugte Übersicht als PDF oder CSV. Sie wird nicht gespeichert. | [AF-04](F3-anwendungsfunktionen.md#af-04--exportdaten-aufbereiten) |

## D1.4 Kardinalitäten

| Beziehung | Kardinalität | Beschreibung |
| --------- | ------------ | ------------ |
| User - Membership | 1:n | Ein Benutzer kann in mehreren Gruppen Mitglied sein. |
| Group - Membership | 1:n | Eine Gruppe hat mindestens ein Mitglied. |
| User - Group | n:m | Verbunden über Membership. |
| User - Group als Ersteller | 1:n | Ein Benutzer kann mehrere Gruppen erstellen. |
| Group - Expense | 1:n | Eine Gruppe enthält beliebig viele Ausgaben. |
| User - Expense als Zahler | 1:n | Ein Benutzer kann mehrere Ausgaben bezahlen. |
| User - Expense als Ersteller | 1:n | Ein Benutzer kann mehrere Ausgaben erfassen. |
| Expense - ExpenseShare | 1:n | Eine Ausgabe hat einen oder mehrere Kostenanteile. |
| User - ExpenseShare | 1:n | Ein Benutzer kann an mehreren Ausgaben beteiligt sein. |
| Category - Expense | 1:n | Eine Kategorie kann vielen Ausgaben zugeordnet sein. Eine Ausgabe hat höchstens eine. |
| Expense - Receipt | 1:0..5 | Eine Ausgabe hat bis zu 5 Belege. |
| Expense - ExpenseChange | 1:n | Zu einer Ausgabe gibt es beliebig viele Änderungseinträge. |
| Group - Repayment | 1:n | Eine Gruppe enthält beliebig viele Rückzahlungen. |
| User - Repayment als Sender | 1:n | Ein Benutzer kann mehrere Rückzahlungen senden. |
| User - Repayment als Empfänger | 1:n | Ein Benutzer kann mehrere Rückzahlungen empfangen. |
| Expense - Repayment | 0..1:n | Eine Rückzahlung kann einer Ausgabe zugeordnet sein. |

## D1.5 Datenmodell-Invarianten

Diese Regeln gelten über mehrere Entitäten. Die Entitäten oben verweisen darauf.

| ID | Invariante |
| -- | ---------- |
| INV-01 | Ein Benutzer sieht eine Gruppe und ihre Daten nur, wenn er Mitglied ist. |
| INV-02 | Ein Benutzer sieht eine Ausgabe nur, wenn er Mitglied der zugehörigen Gruppe ist. |
| INV-03 | Zahler und erfassender Benutzer einer Ausgabe sind Mitglieder der zugehörigen Gruppe. |
| INV-04 | Jeder Kostenanteil gehört einem Mitglied der zugehörigen Gruppe. |
| INV-05 | Die Summe der Kostenanteile einer Ausgabe ist genau der settlementAmount der Ausgabe. |
| INV-06 | Die Summe aller Salden einer Gruppe ist 0.00. |
| INV-07 | Jede Gruppe hat mindestens einen Administrator. |
| INV-08 | Jede E-Mail-Adresse gehört höchstens einem Benutzerkonto. |
| INV-09 | Passwörter werden nie im Klartext gespeichert. |
| INV-10 | CampusSplit verarbeitet keine echten Zahlungen. |
| INV-11 | Weicht die Originalwährung einer Ausgabe von der Gruppenwährung ab, gibt es einen exchangeRate. |
| INV-12 | Salden und Ausgleichsvorschläge gibt es nur in der Gruppenwährung. |
| INV-13 | Sender und Empfänger einer Rückzahlung sind verschiedene Mitglieder derselben Gruppe. |
| INV-14 | Stornierte Rückzahlungen bleiben gespeichert und wirken nicht auf Salden. |
| INV-15 | Änderungseinträge werden nie geändert und bleiben nach dem Löschen der Ausgabe erhalten. |

## D1.6 Nicht Bestandteil von D1

| Thema | Begründung |
| ----- | ---------- |
| Datenbankschema und technische Speicherung | Gehört zur Architektur. |
| Sitzungen und Tokens | Gehören zu den Querschnittskonzepten ([N2](N2_Querschnittskonzepte.md)). |
| Echte Zahlungen, Bankdaten, Zahlungsanbieter | CampusSplit berechnet offene Beträge, bewegt aber kein Geld. |
| Bestätigung einer Rückzahlung durch den Empfänger | Eine Rückzahlung gilt ab der Erfassung. Sie kann storniert werden. |
| Gespeicherte Exportdateien | Exporte werden erzeugt und heruntergeladen, nicht aufbewahrt. |
| Eigene Kategorien | Die Kategorien sind vorgegeben. |

## D1.7 Querverweise

| Baustein | Bezug zu D1 |
| -------- | ----------- |
| [P1](P1_Ziele_und_Rahmenbedingungen.md) | Ziele, Umfang und Nichtziele. |
| [F1](F1-geschaeftsprozesse.md) | Die Aktivitäten erzeugen und nutzen Ausgaben, Kostenanteile, Salden und Rückzahlungen. |
| [F2](F2-anwendungsfälle.md) | Die Use Cases lesen und schreiben die Entitäten (siehe [D1.8](#d18-use-cases-und-entitäten)). |
| [F3](F3-anwendungsfunktionen.md) | Berechnet Kostenanteile, Salden, Ausgleichsvorschläge, Umrechnung und Exportdaten. |
| [D2](D2_Datentypenverzeichnis.md) | Beschreibt die Datentypen der Attribute. |
| [B1](B1_Dialogspezifikation.md) | Die Dialoge zeigen und erfassen diese Daten. |
| [B3](B3_Druckausgaben.md) | Exporte geben Ausgaben, Kostenanteile, Salden und Rückzahlungen aus. |
| [S1](S1_Nachbarsysteme.md) | Der Wechselkursdienst liefert den Kurs für Ausgaben in Fremdwährung. |
| [N1](N1_Nichtfunktionale_Anforderungen.md) | Qualitätsanforderungen an Speicherung und Berechnung. |
| [N2](N2_Querschnittskonzepte.md) | Berechtigungen, Nachvollziehbarkeit und Datenintegrität. |
| [E2](E2_Glossar.md) | Begriffe wie Benutzer, Gruppe, Ausgabe, Kostenanteil, Saldo. |

## D1.8 Use Cases und Entitäten

Die Tabelle zeigt, welcher Use Case welche Entität anlegt (A), liest (L), ändert (Ä) oder löscht (X). Sie dient dem Abgleich zwischen F2 und D1.

| Use Case | User | Group | Membership | Expense | ExpenseShare | Category | Receipt | ExpenseChange | Repayment |
| -------- | :--: | :---: | :--------: | :-----: | :----------: | :------: | :-----: | :-----------: | :-------: |
| UC-01 Registrieren | A | | | | | | | | |
| UC-02 Anmelden | L | | | | | | | | |
| UC-03 Abmelden | | | | | | | | | |
| UC-04 Profil verwalten | Ä | | | | | | | | |
| UC-05 Dashboard anzeigen | | L | L | L | | | | | L |
| UC-06 Gruppe erstellen | L | A | A | | | | | | |
| UC-07 Gruppe anzeigen | | L | L | L | L | L | L | L | L |
| UC-08 Mitglied hinzufügen | L | | A | | | | | | |
| UC-09 Gruppe archivieren oder löschen | | Ä X | X | X | X | | X | X | X |
| UC-10 Ausgabe erfassen | | L | L | A | A | L | | A | |
| UC-11 Ausgabe bearbeiten | | | | Ä | Ä | L | | A | |
| UC-12 Ausgabe löschen | | | | X | X | | X | A | |
| UC-13 Beleg anhängen oder entfernen | | | | L | | | A X | A | |
| UC-14 Salden anzeigen | | L | L | L | L | | | | L |
| UC-15 Rückzahlung erfassen und stornieren | | L | L | L | | | | | A Ä |
| UC-16 Ausgabenübersicht exportieren | | L | L | L | L | L | | | L |

Auffällig: Category wird von keinem Use Case angelegt oder geändert, weil die Kategorien vorgegeben sind (siehe [Category](#category)).
