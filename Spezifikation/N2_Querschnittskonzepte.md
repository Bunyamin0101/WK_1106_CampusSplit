# N2 - Querschnittskonzepte

Ein Querschnittskonzept ist eine fachliche Regel, die an vielen Stellen im System gilt und deshalb nur einmal festgelegt wird. Use Cases, Dialoge und Funktionen verweisen auf die Regel und wiederholen sie nicht.

N2 legt fest, was gelten soll. Wie es technisch umgesetzt wird, steht in der Architektur (Kapitel 8). Technische Themen wie Logging, Fehlerbehandlung und Sitzungsverwaltung gehören deshalb nicht in N2.

Jede Regel hat eine Nummer (QK-01 bis QK-16). Andere Bausteine nennen diese Nummer, wenn die Regel dort wirkt.

## N2.1 Berechtigungen

Berechtigungen legen fest, wer CampusSplit nutzen darf und wer innerhalb einer Gruppe was tun darf. Die Rechte je Rolle stehen in [D2.5](D2_Datentypenverzeichnis.md#d25-membershiproledt).

| ID | Regel | Wirkt in |
| -- | ----- | -------- |
| QK-01 | Ohne Anmeldung sind nur Registrierung und Anmeldung möglich. Wer einen geschützten Dialog aufruft, landet auf der Anmeldung (DLG-02). Nach der Abmeldung ist kein geschützter Dialog mehr erreichbar. | UC-01 bis UC-16 |
| QK-02 | Wer eine Aktion ohne das nötige Recht ausführt, wird abgelehnt. Das gilt für Nichtmitglieder einer Gruppe und für Mitglieder, deren Rolle nicht reicht. Es wird nichts geändert, und es erscheint die Fehlerseite (DLG-09). | UC-07 bis UC-16 |
| QK-03 | Die Rolle bestimmt, was jemand in einer Gruppe darf (siehe D2.5). Wer eine Gruppe erstellt, ist dort ADMIN. Jede Gruppe hat mindestens einen ADMIN. Eine Rolle gilt nur in ihrer Gruppe. | UC-06 bis UC-16 |

## N2.2 Nachvollziehbarkeit

Eine Gruppe soll später nachvollziehen können, wer wann was geändert hat. Das stützt das Ziel Z-03 in [P1](P1_Ziele_und_Rahmenbedingungen.md). Die Daten dazu stehen in [ExpenseChange](D1_Datenmodell.md#expensechange) und [Repayment](D1_Datenmodell.md#repayment).

| ID | Regel | Wirkt in |
| -- | ----- | -------- |
| QK-04 | Jede Änderung an einer Ausgabe oder ihren Belegen wird mit Person, Zeitpunkt, Art und geänderten Werten festgehalten. Das gilt für Anlegen, Bearbeiten, Löschen, Beleg hinzufügen und Beleg entfernen. Rückzahlungen erscheinen als eigene Einträge im selben Verlauf. | UC-10 bis UC-13, UC-15 |
| QK-05 | Ein Eintrag im Verlauf wird nie geändert. Er bleibt erhalten, auch wenn die Ausgabe gelöscht wird. Die Person steht mit dem Namen, den sie zum Zeitpunkt der Änderung hatte. | UC-07, UC-12 |
| QK-06 | Eine Rückzahlung wird nicht gelöscht, sondern storniert. Die Stornierung hält Person, Zeitpunkt und Grund fest. Die stornierte Rückzahlung bleibt sichtbar und wirkt nicht mehr auf die Salden. | UC-15 |

## N2.3 Identität

Identität beschreibt, wie CampusSplit einen Benutzer erkennt und welchem Konto er gehört.

| ID | Regel | Wirkt in |
| -- | ----- | -------- |
| QK-07 | CampusSplit entscheidet selbst, welchem Konto eine Anmeldung mit Google gehört. Die Zuordnung geschieht über die Google-Kennung. Gleiche E-Mail-Adressen führen nicht automatisch zu einem gemeinsamen Konto. Ein Google-Konto wird mit einem bestehenden Konto im Profil verknüpft. | UC-01, UC-02, UC-04 |
| QK-08 | Eine E-Mail-Adresse gehört höchstens einem Benutzerkonto. | UC-01, UC-04, UC-08 |
| QK-09 | Passwörter werden nie im Klartext gespeichert. Eine fehlgeschlagene Anmeldung verrät nicht, ob die E-Mail-Adresse oder das Passwort falsch war. | UC-01, UC-02 |

## N2.4 Datenschutz

Datenschutz beschreibt, welche personenbezogenen Daten CampusSplit verarbeitet und weitergibt. Namen, E-Mail-Adressen, Ausgaben und Belege sind personenbezogene Daten (RB-03 in P1).

| ID | Regel | Wirkt in |
| -- | ----- | -------- |
| QK-10 | CampusSplit verarbeitet nur personenbezogene Daten, die für die Nutzung nötig sind: Name, E-Mail-Adresse, Gruppenmitgliedschaften, Ausgaben und Belege. | UC-01, UC-04 |
| QK-11 | An Nachbarsysteme geht nur das Nötigste. Der Wechselkursdienst bekommt Währungen und Datum. Google bekommt keine Gruppen-, Ausgaben- oder Abrechnungsdaten (siehe [S1](S1_Nachbarsysteme.md)). | UC-01, UC-02, UC-10, UC-11 |
| QK-12 | Eine Abrechnung enthält keine E-Mail-Adressen, Passwörter, Google-Kennungen und Belegdateien. Sie darf nur von Mitgliedern der Gruppe erzeugt werden, verändert keine Daten und führt keine Zahlung aus. | UC-16 |

## N2.5 Datenintegrität

Datenintegrität sorgt dafür, dass der Datenbestand fachlich stimmig bleibt. Die einzelnen Regeln für Beträge und Beziehungen stehen in [D1](D1_Datenmodell.md#d15-datenmodell-invarianten), [D2](D2_Datentypenverzeichnis.md) und [F3](F3-anwendungsfunktionen.md). Hier steht, wann sie geprüft werden.

| ID | Regel | Wirkt in |
| -- | ----- | -------- |
| QK-13 | Eine Ausgabe wird ganz oder gar nicht gespeichert. Scheitert das Speichern, bleibt keine Ausgabe mit unvollständigen Kostenanteilen zurück. Fehlt bei einer Ausgabe in Fremdwährung der Kurs, wird nicht gespeichert. | UC-10, UC-11 |
| QK-14 | Eingaben werden vor dem Speichern gegen die Regeln aus D1, D2, F3 und B1 geprüft. Verstößt eine Eingabe, wird nichts gespeichert, und der Benutzer sieht im selben Dialog, was zu ändern ist. | UC-01, UC-04, UC-06, UC-08, UC-10, UC-11, UC-15, UC-16 |
| QK-15 | Wird dieselbe Rückzahlung mehrfach abgeschickt (Doppelklick, Zurück und erneut senden), wird sie nur einmal gebucht. | UC-15 |
| QK-16 | Wurde eine Ausgabe inzwischen von einer anderen Person geändert oder gelöscht, wird die eigene Änderung abgelehnt. Der Benutzer sieht den aktuellen Stand. | UC-11, UC-12 |

## N2.6 Nicht Bestandteil von N2

| Thema | Status | Begründung |
| ----- | ------ | ---------- |
| Mandantenfähigkeit | nicht vorgesehen | CampusSplit kennt nur Benutzer und Gruppen, keine Organisationen. |
| Mehrsprachigkeit | nicht vorgesehen | Die Oberfläche ist deutsch (NFR-19 in [N1](N1_Nichtfunktionale_Anforderungen.md)). |
| Revisionssichere Audit-Historie | nicht vorgesehen | Die fachliche Änderungshistorie (N2.2) gibt es. Sie ist aber nicht gegen Manipulation durch Betreiber gesichert. |
| Zahlungsabwicklung und Bankanbindung | nicht vorgesehen | CampusSplit bewegt kein Geld (NZ-01 in P1). |
| E-Mail-Benachrichtigungen und Echtzeit-Funktionen | nicht vorgesehen | Es gibt keinen E-Mail-Versand und keine Live-Aktualisierung (NZ-05 in P1). |
| Technische Umsetzung: Logging, Fehlerbehandlung, Sitzungen, Persistenz | Architektur | Die Umsetzung steht in der Architektur, Kapitel 8. |

## N2.7 Querverweise

| Baustein | Bezug zu N2 |
| -------- | ----------- |
| [P1](P1_Ziele_und_Rahmenbedingungen.md) | Ziele Z-03 und Z-07, Datenschutz in RB-03. |
| [F2](F2-anwendungsfälle.md) | Die Use Cases nennen die QK-Nummern, die in ihnen wirken. |
| [F3](F3-anwendungsfunktionen.md) | Die Berechnungen setzen gültige Eingaben voraus (QK-14). |
| [D1](D1_Datenmodell.md#d15-datenmodell-invarianten) | Die Invarianten sind die Grundlage von QK-13 und QK-14. |
| [D2](D2_Datentypenverzeichnis.md#d25-membershiproledt) | D2.5 enthält die Rechte je Rolle zu QK-03. |
| [B1](B1_Dialogspezifikation.md) | Die Dialoge setzen QK-01, QK-02 und QK-14 um. |
| [B3](B3_Druckausgaben.md) | Exporte folgen QK-12. |
| [S1](S1_Nachbarsysteme.md) | Die Nachbarsysteme sind Grundlage von QK-07 und QK-11. |
| [N1](N1_Nichtfunktionale_Anforderungen.md) | Qualitätsanforderungen zu Sicherheit und Zuverlässigkeit. |
| [E2](E2_Glossar.md) | Begriffe wie Gruppenadministrator, Beleg, Stornierung. |
