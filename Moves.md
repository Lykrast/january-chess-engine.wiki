Moves are part of a piece's definition to tell how it can capture and move around.

Here is an orthodox Queen's json as example. Each entry in the "moves" array is a Move.
```Json
{
	"name": "Queen",
	"value": 9.0,
	"moves": [
		{
			"type": "Bishop"
		},
		{
			"type": "Rook"
		}
	]
}
```

# Values

## type

What type of move this is. Refer to the [[List of Moves]] for what is possible. Some move types may have additional parameters you can put.

## mode _(optional)_

How does the move behaves in regards to captures. Some moves may ignore this value. If present, must be one of the following :
* `move` : can move but cannot capture
* `capture` : cannot move without capturing
* `move_capture` (by default) : can move or can capture by replacement

## direction _(optional)_

In what directions can the move be performed. Some moves may ignore this value. If present, must either be a single value from the following list, or an array of values :
* `ALL` (by default) : all directions
* `FORWARD` : can move up for White and down for Black
* `BACK` : can move down for White and up for Black
* `LEFT` : can move left
* `RIGHT` : can move right
* `HORIZONTAL` : equivalent to `LEFT` and `RIGHT`
* `VERTICAL` : equivalent to `FORWARD` and `BACK`


# Modifiers

Modifiers are a special kind of move. Their name start with `Mod` and must also have a `moves` attribute that contains more Moves (just like a Piece json does).

A Modifier changes the behavior of all moves it contains, either by restricting their range or by adding particular actions, such as promotion.

# Conditions

Conditions are another special kind of move. Their name start with `Cond` and they contain either a `true` or `false` attribute (or both) that contains more moves, similarly to Modifiers.

Conditions will use all moves inside their `true` field when a certain condition is fulfilled, or use the ones in their `false` field when it isn't. This can be used, for example, to make initial moves similar to a Pawn's.