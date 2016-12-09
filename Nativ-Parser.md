# XMod Nativ Parser

Dieser Parser ist dafür gedacht, ein reines XMod-Programm zu schreiben. Auch kann er bei Include-Anweisungen benutzt werden um komplexere Berechnungen übersichtlicher zu schreiben.

Die Syntax folgt dabei einem einfachen Schema:

```
Anweisung : Ausdruck|Aktion|Block
Aktion : Name [(] Argument[,Argument]... [)]
Block : { [Anweisung]... }
```

Argumente können in Anführungszeichen stehen wenn erforderlich oder auch nicht.

Strings in Ausdrücken müsssen in einfachen Hochkommas stehen.

## Beispiel am Bubblesort-Algorithmus:

```ruby
input := [5, 2, 6, 4, 1, 3]
print input + '
'
n := input.size
while n > 1
{
	new_n := 1
	i := 0
	while (i < n - 1)
	{
		if (input[i] > input[i+1])
		{
			temp := input[i]
			input[i] := input[i+1]
			input[i+1] := temp
			new_n := i+1
		}
		i := i+1
	}
	n := new_n
}
list(var=input,seperator=", ")
```

Ausgabe:
```
[5, 2, 6, 4, 1, 3]
1, 2, 3, 4, 5, 6
```