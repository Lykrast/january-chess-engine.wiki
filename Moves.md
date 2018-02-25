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