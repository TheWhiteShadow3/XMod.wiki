# XMod XML Parser

Hauptanwendungsgebiet für diesen Parser ist das verarbeiten von Templates. Aus diesem Grund wird alles, was keine XMod Anweisung ist, unverändert in das Zieldokument geschrieben.
Der XML Parser ist für Dokumente in valider XML-Syntax entworfen, allerdings nicht darauf beschränkt. Solange die relevanten Schlüssel-Zeichenketten nicht anderswo im Template vorkommen und die XMod-Anweisungen selbst valides XML sind, ist es unerheblich welche Art von Dokument von XMod transformiert werden soll.

Die Syntax entspricht dabei der in XML gültigen Form.

Beispiel:
```xml
<xmod:print value="Hallo Welt!" />
```

- `xmod` ist der Namensraum. Dieser kann frei gewählt werden. Sollte aber nur für Bezeichner in XML gültigen Zeichen enthalten.
- `print` ist die Aktion, die ausgeführt werden soll. *Die Liste der verfügbaren Aktionen kann in der Referenz nachgesehen werden.*
- `value` ist der Name des Parameters für diese Aktion und `Hallo Welt!` der Wert.

Diese Aktion bewirkt das der Inhalt des Attributs `value` in das Zieldokument geschrieben werden soll.

zusätzlich ist es möglich Ausdrücke in `${}` zu setzen. Diese werden dann ausgewertet udn das Ergebnis ausgegeben wird. Die print-Aktion von oben sähe dann wie folgt aus:

```xml
${'Hallo Welt!'}
```

Diese ist zum einen kürzer und zum anderen kann sie valide in XML-Attributen eingebettet werden.
Durch die einfachen Hochkommas wird der Ausdruck als String ausgewertet und anschließend ausgegeben.

## Entities

Da in XMl einige Zeichen reserviert sind, werden entities in allen XMod-Attributen und Ausdrücken aufgelöst.
Die Verwendung von Entities ist nur dann obligatorisch, wenn das Template bereits gültiges XML sein soll.

## Kommentare

XMod-Anweisungen innerhalb von XML-Kommentaren werden als einfacher Text behandelt und in das Zieldokument geschrieben.

Soll ein Kommentar nur im Template stehen, kann dieser innerhalb einer Anweisung geschrieben werden, die keinen Block erwartet. besser noch eignet sich hierfür die Aktion `comment`.

### Beispiel:
```xml
<xmod:comment>
	Dieser Text wird nicht mit ausgegeben.
</xmod:comment>
```

## Beispiel am Bubblesort-Algorithmus:

```xml
<root xmlns:xmod="xmod.tws.desu">
	<bubblesort>
		<xmod:set var="input" value="[5, 2, 6, 4, 1, 3]" /><input>${input}</input>
		<xmod:set var="n" value="input.size" />
		<xmod:while exp="n > 1">
			<xmod:set var="new_n" value="1" />
			<xmod:set var="i" value="0" />
			<xmod:while exp="i &lt; n - 1">
				<xmod:if exp="input[i] > input[i+1]">
					<xmod:set var="temp" value="input[i]" />
					<xmod:set var="input[i]" value="input[i+1]" />
					<xmod:set var="input[i+1]" value="temp" />
					<xmod:set var="new_n" value="i+1" />
				</xmod:if>
				<xmod:set var="i" value="i+1" />
			</xmod:while>
			<xmod:set var="n" value="new_n" />
		</xmod:while>
		<output><xmod:list var="input" seperator=", "/></output>
	</bubblesort>
</root>
```

Ausgabe:

```xml
<root xmlns:xmod="xmod.tws.desu">
	<bubblesort>
		<input>[5, 2, 6, 4, 1, 3]</input>
		
		<output>1, 2, 3, 4, 5, 6</output>
	</bubblesort>
</root>
``` 