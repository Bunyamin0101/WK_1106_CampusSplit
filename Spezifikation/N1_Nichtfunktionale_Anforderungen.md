# N1 - Nichtfunktionale Anforderungen

N1 enthält die Qualitätsanforderungen an CampusSplit: wie schnell, wie genau, wie sicher und wie bedienbar das System sein soll. Funktionen stehen in [F2](F2-anwendungsfälle.md) und [F3](F3-anwendungsfunktionen.md). Projektregeln und Rahmenbedingungen stehen in [P1](P1_Ziele_und_Rahmenbedingungen.md).

Jede Anforderung hat dieselben Angaben:

| Angabe | Bedeutung |
| ------ | --------- |
| Anforderung | Was verlangt ist |
| Quelle | Woher die Anforderung kommt (Ziel, Randbedingung oder Risiko aus P1, oder ein Nachbarsystem) |
| Prüfkriterium | Messgröße, Grenzwert und Bedingungen. Das Kriterium kann verletzt werden. |
| Prüfverfahren | Wie geprüft wird |
| Priorität | unabdingbar oder wünschenswert |
| Abhängigkeiten und Konflikte | Womit die Anforderung zusammenhängt oder kollidiert |

Die Gruppen N1.1 bis N1.7 folgen den Volere-Bereichen 10 bis 16. Die Nummern der Anforderungen laufen von NFR-01 bis NFR-19 durch.

## N1.1 Bedienbarkeit

Diese Gruppe deckt Volere 10 (Erscheinungsbild) und 11 (Bedienbarkeit) ab.
#### NFR-01 Geräte, Browser und Tastatur

| Angabe | Inhalt |
| ------ | ------ |
| Anforderung | CampusSplit lässt sich am Desktop und am Smartphone bedienen, in aktuellen Browsern und mit der Tastatur. |
| Quelle | Z-08, Z-01 |
| Prüfkriterium | Alle Dialoge aus [B1](B1_Dialogspezifikation.md) sind bei 375 px und bei 1366 px Breite ohne waagerechtes Scrollen bedienbar. Das gilt in der jeweils aktuellen Version von Chrome, Firefox, Safari und Edge. In DLG-02, DLG-03, DLG-05 und DLG-07 sind alle Pflichtfelder und Hauptaktionen mit der Tastatur erreichbar und auslösbar. |
| Prüfverfahren | Prüfung der genannten Dialoge in den vier Browsern mit Entwicklerwerkzeug (Gerätemodus) und eine Tastaturprobe. |
| Priorität | unabdingbar |
| Abhängigkeiten und Konflikte | keine |
#### NFR-02 Ausgabe in wenigen Schritten erfassen

| Angabe | Inhalt |
| ------ | ------ |
| Anforderung | Eine einfache Ausgabe mit gleichmäßiger Aufteilung lässt sich schnell erfassen. |
| Quelle | Z-01, EK-01 |
| Prüfkriterium | Ein angemeldeter Benutzer erfasst von der Gruppenseite aus eine einfache Ausgabe in höchstens 5 Schritten: „Ausgabe hinzufügen" wählen, Daten eingeben, Beteiligte prüfen, Aufteilung bestätigen, speichern. |
| Prüfverfahren | Zählen der Schritte im Dialogablauf DLG-06 bis DLG-07 durch zwei Personen. |
| Priorität | unabdingbar |
| Abhängigkeiten und Konflikte | Fremdwährung braucht einen Kurs (siehe NFR-07). Dann kann das Speichern scheitern. |
#### NFR-03 Bedienung ohne Anleitung

| Angabe | Inhalt |
| ------ | ------ |
| Anforderung | Neue Benutzer kommen ohne Schulung und ohne Handbuch zu ihrer ersten Ausgabe. Die Salden sind ohne Erklärung verständlich: Positive Salden sind mit „bekommt zurück", negative mit „schuldet" beschriftet. |
| Quelle | Z-08, EK-13 |
| Prüfkriterium | Mindestens 4 von 5 Testpersonen ohne Vorkenntnis registrieren sich, legen eine Gruppe an, fügen ein vorbereitetes zweites Konto hinzu und erfassen eine Ausgabe, jeweils in höchstens 10 Minuten und ohne Hilfe. Danach nennen mindestens 4 von 5, wer wem Geld schuldet. |
| Prüfverfahren | Moderierter Test mit 5 Personen. Der Ablauf entspricht EK-13 in [P1](P1_Ziele_und_Rahmenbedingungen.md). |
| Priorität | unabdingbar |
| Abhängigkeiten und Konflikte | keine |

## N1.2 Leistung und Kapazität

Diese Gruppe deckt Volere 12 (Geschwindigkeit, Kapazität) ab. Das Mengengerüst gilt für beide Anforderungen: bis zu 20 Mitglieder, 500 Ausgaben und 10.000 Kostenanteile je Gruppe. Das ist die Obergrenze. Darüber hinaus gibt es keine Zusage. Die Anwendung soll auch dann weiter laufen, Antwortzeiten können aber überschritten werden.
#### NFR-04 Antwortzeit der Ansichten

| Angabe | Inhalt |
| ------ | ------ |
| Anforderung | Die zentralen Ansichten laden ohne spürbare Wartezeit. |
| Quelle | Z-01 |
| Prüfkriterium | Dashboard, Gruppenseite, Ausgabenliste und Salden laden bei einer Gruppe mit dem Mengengerüst oben in höchstens 2 Sekunden. Gemessen wird bei 10 aufeinanderfolgenden Aufrufen. Alle 10 Messwerte liegen unter 2 Sekunden. Datenbank und Server sind erreichbar. |
| Prüfverfahren | Messung der Ladezeit im Browser (Netzwerkansicht der Entwicklerwerkzeuge) mit einer Testgruppe in dieser Größe. |
| Priorität | wünschenswert |
| Abhängigkeiten und Konflikte | Jeder Aufruf prüft die Berechtigung (siehe NFR-14). Die Prüfung zählt zur Antwortzeit. |
#### NFR-05 Dauer eines Exports

| Angabe | Inhalt |
| ------ | ------ |
| Anforderung | Ein PDF- oder CSV-Export dauert nicht unverhältnismäßig lange. |
| Quelle | Z-06 |
| Prüfkriterium | Der Export einer Gruppe mit 100 Ausgaben ist in höchstens 5 Sekunden fertig. Das gilt für PDF und CSV und für den Umfang „gesamte Abrechnung". |
| Prüfverfahren | Zeitmessung von 10 Exporten in beiden Formaten mit einer Testgruppe aus 100 Ausgaben. |
| Priorität | wünschenswert |
| Abhängigkeiten und Konflikte | keine |

## N1.3 Genauigkeit

Diese Gruppe deckt Volere 12 (Genauigkeit) ab. Die Rechenregeln selbst stehen in [F3](F3-anwendungsfunktionen.md) und [D2.3](D2_Datentypenverzeichnis.md#d23-moneyamountdt). Hier steht nur, wie genau das Ergebnis sein muss.
#### NFR-06 Centgenaue Ergebnisse

| Angabe | Inhalt |
| ------ | ------ |
| Anforderung | Alle berechneten Beträge sind centgenau. Es gibt keine Abweichung zwischen Teilbeträgen und Gesamtbetrag. |
| Quelle | Z-02, EK-03, EK-04 |
| Prüfkriterium | In allen Fällen des Abnahmekatalogs (Beträge mit Rest-Cent, 1 bis 20 Beteiligte, beide Aufteilungsarten, Fremdwährung) ist die Abweichung gegenüber der Referenzrechnung 0,00. Die Summe der Kostenanteile ist der Abrechnungsbetrag. Die Summe aller Salden einer Gruppe ist 0,00. |
| Prüfverfahren | Abnahmekatalog aus [P1](P1_Ziele_und_Rahmenbedingungen.md) und die automatisierten Tests der Geldlogik (MoneyLogicTest). |
| Priorität | unabdingbar |
| Abhängigkeiten und Konflikte | keine |

## N1.4 Zuverlässigkeit

Diese Gruppe deckt Volere 12 (Fehlerverhalten) und die Abhängigkeiten von Nachbarsystemen ab.
#### NFR-07 Ausfall des Wechselkursdienstes

| Angabe | Inhalt |
| ------ | ------ |
| Anforderung | Ist der Wechselkursdienst nicht erreichbar, nimmt CampusSplit keinen Kurs an. Eine Ausgabe in Fremdwährung wird dann nicht gespeichert, und es erscheint eine Meldung. Alles andere funktioniert weiter. |
| Quelle | Z-04, R-01, [S1.1](S1_Nachbarsysteme.md#s11-ns-01-frankfurter-wechselkursdienst) |
| Prüfkriterium | Bei abgeschaltetem Dienst werden in 10 Versuchen 0 Ausgaben in Fremdwährung gespeichert, und jedes Mal erscheint eine Meldung. Ausgaben in Gruppenwährung, Salden und gespeicherte Kurse bleiben unverändert nutzbar. |
| Prüfverfahren | Test mit gesperrtem Zugang zum Dienst: 10 Versuche in einer EUR-Gruppe mit USD-Ausgabe, danach eine EUR-Ausgabe. |
| Priorität | unabdingbar |
| Abhängigkeiten und Konflikte | Abhängig vom Nachbarsystem NS-01. |
#### NFR-08 Ausfall der Google-Anmeldung

| Angabe | Inhalt |
| ------ | ------ |
| Anforderung | Ist die Google-Anmeldung nicht verfügbar, funktionieren Registrierung und Anmeldung mit E-Mail-Adresse und Passwort weiter. |
| Quelle | R-02, RB-06, [S1.2](S1_Nachbarsysteme.md#s12-ns-02-google-anmeldung) |
| Prüfkriterium | Bei ausgeschalteter Google-Anmeldung sind in 10 Versuchen alle 10 Anmeldungen mit E-Mail und Passwort erfolgreich. Die Google-Schaltflächen sind ausgeblendet. |
| Prüfverfahren | Test mit ausgeschalteter Google-Anmeldung. |
| Priorität | unabdingbar |
| Abhängigkeiten und Konflikte | Abhängig vom Nachbarsystem NS-02. Benutzer, die nur ein Google-Konto haben, können sich dann nicht anmelden (NZ-07). |
#### NFR-09 Ganz oder gar nicht speichern

| Angabe | Inhalt |
| ------ | ------ |
| Anforderung | Beim Speichern einer Ausgabe entstehen keine unvollständigen Daten. |
| Quelle | Z-02, Z-05 |
| Prüfkriterium | Wird das Speichern einer Ausgabe mit Fehler abgebrochen, existiert danach entweder die vollständige Ausgabe mit allen Kostenanteilen oder keine neue Ausgabe. In 10 erzwungenen Fehlern bleibt 0 Mal eine halbe Ausgabe zurück. |
| Prüfverfahren | Test mit erzwungenem Fehler beim Speichern (zum Beispiel nicht erreichbare Datenbank). |
| Priorität | unabdingbar |
| Abhängigkeiten und Konflikte | Das Speichern in einem Schritt kann länger dauern als eine einfache Ansicht. NFR-04 gilt nur für Ansichten. |
#### NFR-10 Verständliche Fehlermeldungen

| Angabe | Inhalt |
| ------ | ------ |
| Anforderung | Fehler werden auf Deutsch und ohne technische Angaben angezeigt. Danach ist der Dialog weiter bedienbar. |
| Quelle | Z-08 |
| Prüfkriterium | In diesen 5 Fällen erscheint jeweils eine deutsche Meldung ohne Fehlercode, Klassennamen oder Programmablauf, und der Benutzer kann weiterarbeiten: ungültige Eingabe, fehlende Berechtigung, Gruppe nicht gefunden, Wechselkursdienst nicht erreichbar, Export fehlgeschlagen. |
| Prüfverfahren | Auslösen aller 5 Fälle und Prüfung der Meldung durch zwei Personen. |
| Priorität | unabdingbar |
| Abhängigkeiten und Konflikte | keine |

## N1.5 Erweiterbarkeit

Diese Gruppe deckt Volere 14 ab.
#### NFR-11 Weitere Aufteilungsarten und Exportformate

| Angabe | Inhalt |
| ------ | ------ |
| Anforderung | Weitere Aufteilungsarten und Exportformate lassen sich später ergänzen, ohne dass gespeicherte Daten unbrauchbar werden. |
| Quelle | Z-01 |
| Prüfkriterium | Nach dem Hinzufügen einer Aufteilungsart (zum Beispiel prozentual) oder eines Formats (zum Beispiel XLSX) sind alle vorher gespeicherten Ausgaben unverändert anzeigbar, und die Salden stimmen mit den Salden vor der Änderung überein. |
| Prüfverfahren | Test mit einem Datenbestand aus der ersten Version vor und nach der Änderung. |
| Priorität | wünschenswert |
| Abhängigkeiten und Konflikte | keine |

## N1.6 Sicherheit

Diese Gruppe deckt Volere 15 ab, auch Datenschutz. Wer was darf, steht in [D2.5](D2_Datentypenverzeichnis.md#d25-membershiproledt) und in [N2.1](N2_Querschnittskonzepte.md#n21-berechtigungen).
#### NFR-12 Keine sensiblen Daten im Export

| Angabe | Inhalt |
| ------ | ------ |
| Anforderung | Eine Abrechnung enthält keine E-Mail-Adressen, Passwörter, Google-Kennungen und Belegdateien. |
| Quelle | Z-07, RB-03, [B3.4](B3_Druckausgaben.md) |
| Prüfkriterium | In 10 geprüften Exporten (PDF und CSV, alle drei Umfänge) kommt keine E-Mail-Adresse, kein Passwort, keine Google-Kennung und keine Belegdatei vor. |
| Prüfverfahren | Durchsicht von 10 Exportdateien und Textsuche nach „@" und nach den Namen der Belegdateien. |
| Priorität | unabdingbar |
| Abhängigkeiten und Konflikte | keine |
#### NFR-13 Anmeldung für geschützte Funktionen

| Angabe | Inhalt |
| ------ | ------ |
| Anforderung | Alle Funktionen außer Registrierung und Anmeldung brauchen eine Anmeldung. |
| Quelle | Z-07 |
| Prüfkriterium | Ein nicht angemeldeter Benutzer kann auf keinem Weg Gruppen, Ausgaben, Salden, Belege oder Exporte aufrufen oder ändern. Das gilt auch bei direkt eingegebenen Adressen. 0 erfolgreiche Zugriffe in allen Versuchen. |
| Prüfverfahren | Zugriffstest über alle Dialoge und über direkt aufgerufene Adressen. |
| Priorität | unabdingbar |
| Abhängigkeiten und Konflikte | keine |
#### NFR-14 Zugriff nur für Mitglieder

| Angabe | Inhalt |
| ------ | ------ |
| Anforderung | Benutzer sehen und ändern nur Gruppen, in denen sie Mitglied sind. |
| Quelle | Z-07, EK-12 |
| Prüfkriterium | Ein angemeldetes Nichtmitglied hat 0 erfolgreiche Zugriffe auf Gruppenansicht, Ausgaben, Belege, Aktivitäten und Abrechnung einer fremden Gruppe. Das gilt auch bei direkt eingegebenen Adressen. |
| Prüfverfahren | Zugriffstest wie EK-12 in [P1](P1_Ziele_und_Rahmenbedingungen.md). |
| Priorität | unabdingbar |
| Abhängigkeiten und Konflikte | Die Prüfung bei jedem Aufruf kostet Zeit (siehe NFR-04). |
#### NFR-15 Passwörter nicht auslesbar

| Angabe | Inhalt |
| ------ | ------ |
| Anforderung | Passwörter lassen sich nicht auslesen, auch nicht von Administratoren der Anwendung oder aus einer Sicherung. |
| Quelle | Z-07 |
| Prüfkriterium | In der Datenhaltung ist kein Passwort im Klartext zu finden. Aus gespeicherten Werten ist das Passwort nicht ablesbar. |
| Prüfverfahren | Durchsicht der gespeicherten Benutzerdaten einer Testinstanz. |
| Priorität | unabdingbar |
| Abhängigkeiten und Konflikte | keine |
#### NFR-16 Nur notwendige personenbezogene Daten

| Angabe | Inhalt |
| ------ | ------ |
| Anforderung | CampusSplit verarbeitet nur Daten, die für die Nutzung nötig sind. Der Wechselkursdienst bekommt keine personenbezogenen Daten. Von Google werden nur Kennung, E-Mail-Adresse, Bestätigung der E-Mail-Adresse und Name übernommen. |
| Quelle | RB-03, [S1](S1_Nachbarsysteme.md) |
| Prüfkriterium | Die Registrierung verlangt nur Name, E-Mail-Adresse und Passwort. An den Wechselkursdienst gehen nur Ausgangswährung, Zielwährung und Datum. Bei Google werden keine Gruppen-, Ausgaben- oder Abrechnungsdaten gesendet. |
| Prüfverfahren | Durchsicht der Formulare in B1 und Mitschnitt der Anfragen an beide Dienste in einem Test. |
| Priorität | unabdingbar |
| Abhängigkeiten und Konflikte | Die Änderungshistorie speichert den Namen der handelnden Person (siehe [N2.2](N2_Querschnittskonzepte.md#n22-nachvollziehbarkeit)). Das ist ein Ausnahmefall. |
#### NFR-17 Keine Bankdaten

| Angabe | Inhalt |
| ------ | ------ |
| Anforderung | CampusSplit speichert keine Bank- oder Zahlungsdaten. |
| Quelle | NZ-01, RB-04 |
| Prüfkriterium | Weder im Datenmodell noch in den Dialogen gibt es Felder für IBAN, Kartendaten oder Zahlungskonten. |
| Prüfverfahren | Durchsicht von [D1](D1_Datenmodell.md) und [B1](B1_Dialogspezifikation.md). |
| Priorität | unabdingbar |
| Abhängigkeiten und Konflikte | keine |
#### NFR-18 Logs ohne sensible Daten

| Angabe | Inhalt |
| ------ | ------ |
| Anforderung | Protokolle des Betriebs enthalten keine sensiblen Angaben. |
| Quelle | RB-03 |
| Prüfkriterium | In den Protokollen einer Testinstanz kommen nach 20 Anmeldungen und 20 Fehlern keine Passwörter und keine vollständigen Zugangsdaten vor. |
| Prüfverfahren | Textsuche in den Protokollen einer Testinstanz. |
| Priorität | unabdingbar |
| Abhängigkeiten und Konflikte | keine |

## N1.7 Sprache

Diese Gruppe deckt Volere 16 ab.
#### NFR-19 Oberfläche auf Deutsch

| Angabe | Inhalt |
| ------ | ------ |
| Anforderung | Die Benutzeroberfläche ist einheitlich auf Deutsch. |
| Quelle | Z-08 |
| Prüfkriterium | Dialogtitel, Schaltflächen, Hinweise und Fehlermeldungen in allen Dialogen aus B1 sind deutsch. Es kommt kein englischer Text vor, außer Eigennamen wie „CampusSplit", „Google" und „PDF". |
| Prüfverfahren | Durchsicht aller Dialoge aus B1 durch zwei Personen. |
| Priorität | unabdingbar |
| Abhängigkeiten und Konflikte | keine |

## N1.8 Konflikte und Abhängigkeiten

| Zusammenhang | Wie damit umgegangen wird |
| ------------ | ------------------------- |
| NFR-04 (2 Sekunden) und NFR-14 (Prüfung bei jedem Aufruf) | Die Berechtigungsprüfung zählt zur Antwortzeit. Gemessen wird immer mit Prüfung. |
| NFR-02 (schnell erfassen) und NFR-07 (kein Kurs ohne Dienst) | Eine Ausgabe in Fremdwährung braucht den Kurs. Fällt der Dienst aus, wird nicht gespeichert. Der Benutzer erfasst dann in Gruppenwährung oder wartet. |
| NFR-04 (schnell) und NFR-09 (ganz oder gar nicht) | NFR-04 gilt nur für Ansichten. Das Speichern darf länger dauern, wenn dafür nichts halb gespeichert wird. |
| NFR-16 (wenig personenbezogene Daten) und [N2.2](N2_Querschnittskonzepte.md#n22-nachvollziehbarkeit) (Nachvollziehbarkeit) | Der Name der handelnden Person bleibt im Verlauf, auch wenn die Ausgabe gelöscht wird. Mehr als der Name wird nicht gespeichert. |
| NFR-07 und NFR-08 | Beide hängen von Nachbarsystemen ab (NS-01 und NS-02). Ihre Ausfälle sind unabhängig voneinander. |

## N1.9 Nicht Bestandteil von N1

Diese Inhalte stehen bewusst nicht in N1, weil sie keine Qualitätsanforderungen sind:

| Inhalt | Wo es steht |
| ------ | ----------- |
| Aufbau des Repositorys, Tests, Conventional Commits, Dokumentation auf Deutsch, Abgleich von Spezifikation, Architektur und Code | Rahmenbedingungen und Projektregeln in [P1](P1_Ziele_und_Rahmenbedingungen.md) und [E1](E1_Leseanleitung.md) |
| Rundung und Summe der Kostenanteile | [F3 AF-01](F3-anwendungsfunktionen.md#af-01--kostenanteile-berechnen) und [D2.3](D2_Datentypenverzeichnis.md#d23-moneyamountdt) |
| Wer was darf (Rollen und Rechte) | [D2.5](D2_Datentypenverzeichnis.md#d25-membershiproledt) und [N2.1](N2_Querschnittskonzepte.md#n21-berechtigungen) |
| Prüfung von Eingaben | [D2](D2_Datentypenverzeichnis.md), [D1](D1_Datenmodell.md#d15-datenmodell-invarianten) und [B1](B1_Dialogspezifikation.md) |
| Aufbau als Webanwendung, Trennung von Fachlogik und Oberfläche, Passwort-Hash | Architektur |

Folgende Bereiche gelten für CampusSplit nicht:

| Bereich | Status | Begründung |
| ------- | ------ | ---------- |
| Sicherheitskritische Anforderungen | nicht anwendbar | CampusSplit ist kein sicherheitskritisches System. |
| Zahlungs- und Bankrecht | nicht anwendbar | CampusSplit verarbeitet keine Zahlungen (NZ-01). |
| Hochverfügbarkeit | nicht anwendbar | Hochschulprojekt ohne Betriebsbudget (RB-02). |
| Mehrsprachigkeit | nicht Bestandteil der Version 1.0 | Die Oberfläche ist deutsch (NFR-19). |

## N1.10 Querverweise

| Baustein | Bezug zu N1 |
| -------- | ----------- |
| [P1](P1_Ziele_und_Rahmenbedingungen.md) | Ziele, Erfolgskriterien, Randbedingungen und Risiken sind die Quellen der Anforderungen. |
| [F2](F2-anwendungsfälle.md) | Die Use Cases nennen im Qualitätsbezug die NFR-Nummern, die für sie gelten. |
| [F3](F3-anwendungsfunktionen.md) | Die Berechnungen müssen NFR-06 erfüllen. |
| [D1](D1_Datenmodell.md#d15-datenmodell-invarianten) | Die Invarianten stützen NFR-06 und NFR-14. |
| [D2](D2_Datentypenverzeichnis.md) | Die Datentypen bestimmen die Genauigkeit (NFR-06). |
| [B1](B1_Dialogspezifikation.md) | Die Dialoge müssen NFR-01 bis NFR-03, NFR-10 und NFR-19 erfüllen. |
| [B3](B3_Druckausgaben.md) | Exporte müssen NFR-05 und NFR-12 erfüllen. |
| [S1](S1_Nachbarsysteme.md) | Die Nachbarsysteme bestimmen NFR-07, NFR-08 und NFR-16. |
| [N2](N2_Querschnittskonzepte.md) | Die Querschnittskonzepte setzen NFR-13, NFR-14 und NFR-16 fachlich um. |
| [E2](E2_Glossar.md) | Begriffe wie Saldo, Kostenanteil und Gruppenadministrator. |
