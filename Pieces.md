Pieces are loaded from the resources/pieces folder, and must be made in the Json format.

A standard piece json has the following form:
```Json
{
	"name": "Knight",
	"value": 3.0,
	"royal": true,
	"moves": [
		{
			"type": "Knight"
		}
	]
}
```

# Values

## name

The name of the piece in human readable form. This is used to make human readable promotion choices for pawns.

## icon

The base name for the piece's icon. Both files must be named `<icon>_w.png` and `<icon>_b.png`.

## value

A numerical evaluation of the piece, used by the AI. This can have decimal values. Currently, the orthodox pieces are valued at :
* Pawn : 1.0
* Knight/Bishop : 3.0
* Rook : 5.0
* Queen : 9.0

## royal _(optional)_

True if the piece is royal, false (or exclude this property) otherwise. You cannot put your royal piece in check, and you loose if it is checkmated.

## immobilizer _(optional)_

True gives the pieces the property of the Immobilizer from Ultima: adjacent enemy pieces are unable to move. Currently very ad hoc but does the trick enough.

## moves

An array of different [[Moves]]. Check the appropriate page to know how to format them.