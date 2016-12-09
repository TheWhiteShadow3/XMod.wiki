## Setup

XMod kann direkt über Kommandozeile gestartet werden und erwartet eine Eingabedatei und optional einen Parser.

### Syntax:
```
java -jar XMod.jar [-p (xml|xmod)] [input file]
```
**Die folgenden Beispiele beziehen sich alle auf den XML-Parser.**

## Hallo Welt:

```XML
<xmod:print value="Hallo Welt!"/>
```

Ausgabe: *`Hallo welt!`*

Alternativ können Ausdrücke zur Ausgabe von Text benutzt werden. Hier ist es wichtig, dass String in einfachen Hochkommas gesetzt werden.
```XML
<xmod:print exp="'Hallo Welt!'"/>

${'Hallo welt!'}
```

## Ausdrücke:

```XML
<xmod:print exp="'Anna ist ' + 15 + ' Jahre alt.'"/>
```

Ausgabe: *`Anna ist 15 Jahre alt.`*

```XML
<xmod:print exp="max([4, 5, 6])"/>
```
Ausgabe: *`6`*

## Kontrollstrukturen:

```XML
<xmod:if exp="10 > 5">
  Diese zeile wird ausgegeben.
<xmod:else />
  Diese zeile wird nicht ausgegeben.
</xmod:if>
```

Ausgabe: *`Diese zeile wird ausgegeben.`*