## Notation:

- **Aktion** bezeichnet den Namen des Befehls.
- **Argument** bezeichnet ein Argument.
- **[]** bedeutet, dass das Argument optional ist.
- **'$'** vor dem Argument bedeutet, dass es als ein Ausdruck ausgewertet wird.
- Ein **'*'** vor dem Argument bedeutet, dass es sich um das Default Argument handelt, was nicht explizit benannt werden muss.
- **{}** bedeutet, dass nach dem Befehl ein Block erwartet wird.

Beispiel:
`Aktion *Argument [Argument] {}`


### else

`else`

Leitet einen Else-Zweig innerhalb eines if-Blocks ein.

```
if exp {
  ...
else
  ...
}
```

### eval

`eval *$exp`

Wertet einen Ausdruck aus.

*Das Ergebnis des Ausdrucks wird in die Variable '$?' geschrieben.*

### for

`for *$exp [as] {}`

Führt den nachfolgenden Block so oft aus, wie Elemente durch `exp` angegeben wurden.
Erwartet als Ergebnis von `exp` eine Liste oder eine Map.
Der Parameter `as` ist abhängig davon was `exp` zurück gibt.

#### List
- **as** Variable, in der das aktuelle Listenelement stehen soll. Default ist `$1`.

#### Map
- **as** Zwei duch Komma getrennte Variablen. Die erste für den Schlüssel, die zweite für den Wert. Default ist `$1,$2`.

### if

`if *$exp {}`

Führt den nachfolgenen Block nur aus, wenn das Ergebnis von `exp` Wahr ist.
Innderhalb des Blocks kann ein `else`-Befehl stehen. In den Fall wird der restliche Block nur ausgeführt wenn `exp` Falsch ist.

### inlude

`include *url`

Bindet eine durch URL angegebene Ressource ein. Die URL kann dabei Absolut oder relativ zur aufrufenden Datei sein.
Die includierte Datei kann dabei eine andere XMod-Syntax haben als das aufrufende Programm.

### list

`list *var [seperator,start,end]`

Gibt eine Liste aus.

- **seperator** Ein String, der zwischen den Elementen der Liste gesetzt werden soll.
- **start** Ein String, der vor dem ersten Element stehen soll.
- **end** Ein String, der nach dem letztn Element stehen soll.

### print

`print *$exp [format]`

`print value [format]`

Gibt einen Text aus.

- **exp** Ein Ausdruck, dessen Ergebnis ausgegeben werden soll.
- **value** Ein Wert, der ausgegeben werden soll.
- **format** Formatierungsanweisung für die Ausgabe. *(Gleiche Syntax wie java.lang.String.format)*

### set

`set var $value`

- **var** Die Variable, die gesetzt werden soll.
- **value** Der Wert, der in die Variable geschrieben werden soll.

`set $?`

- **?** Der Name des Parameters definiert die Variable und der Wert wird in die Variable geschrieben.

### while

`while *$exp {}`

Führt den nachfolgenen Block so oft aus, wie `exp` Wahr ist.
