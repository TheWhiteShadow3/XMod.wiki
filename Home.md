# Über XMod

Xmod ist eine turing vollständige Programmiersprache dessen Hauptanwendungsfall das Erstellen von Dokumenten aus Templates aus Java heraus ist ohne dass die Sprache selbst Kenntnisse in Java erfordert.

Im gegensatz zu reinen Transformations-Sprachen wie XSLT benötigt XMod keine Ausgangsdatei, sondern holt alle Elemente direkt aus Java heraus.

## Anwendungsbeispiel 1

Eine Reihe von Daten soll aus einer Java-Anwendung in ein Textdokument geschrieben werden.
Das Format des Dokuments soll dabei flexibel geändert werden können, ohne die Java-Anwendung zu modifizieren.
Hierzu kann ein XMod-Template verwendet werden, dass die Datensätze in das gewünschte Format bringt.

## Anwendungsbeispiel 2

XMod einfach nur als Programmiersprache verwenden. Für diesen Fall gibt es einen Parser mit alternativer Syntax, der ohne den ganzen XML-Overhead auskommt.

## Links

- [Einführung](./Einführung)
- [Allgemeine Referenz](./Referenz)
- Syntax-Referenz [**XML-Parser**](./XML-Parser)
- Syntax-Referenz [**Nativ-Parser**](./Nativ-Parser)
