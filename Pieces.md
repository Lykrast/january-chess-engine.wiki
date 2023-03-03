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

## royal _(optional)_

True if the piece is royal, false (or exclude this property) otherwise. You cannot put your royal piece in check, and you loose if it is checkmated.

## capturable _(optional)_

Whether the piece can be captured or not. Can be `ALWAYS` (is capturable, default value), `BY_ROYAL` (only royal pieces can capture it), or `NEVER` (can't be captured).

## immobilizer _(optional)_

True gives the pieces the property of the Immobilizer from Ultima: adjacent enemy pieces are unable to move. Currently very ad hoc but does the trick enough.

## shielder _(optional)_

True gives the pieces the property of the Shield from Fugue: adjacent friendly pieces can't be captured. Currently very ad hoc but does the trick enough.

## moves

An array of different [[Moves]]. Check the appropriate page to know how to format them.

## value

A numerical evaluation of the piece, used by the AI. This can have decimal values. Currently, the orthodox pieces are valued at :
* Pawn : 1.0
* Knight/Bishop : 3.0
* Rook : 5.0
* Queen : 9.0

## aihints _(optional)_

An array of, or one hint to help the AI decide how to develop this piece. Any of the following values are accepted, if multiple are provided then they will add each other up:

* `OCCUPY_CENTER`: try to occupy the middle of the board: +0.2 to -0.2 based on distance to the center.
* `OCCUPY_CENTER_SOFT`: try to occupy the middle of the board, but less aggressively: up to +0.1 when near the center.
* `AVOID_BORDERS`: try to avoid the borders of the board: -0.2 on a corner, -0.1 on the border.
* `OCCUPY_CENTER_RANKS`: try to occupy the middle ranks of the board, useful for cylindrical pieces: +0.2 to -0.2 based on distance to the center.
* `OCCUPY_CENTER_RANKS_SOFT`: try to occupy the middle ranks of the board, but less aggressively, useful for cylindrical pieces: up to +0.1 when near the center.
* `AVOID_BORDERS_RANKS`: try to avoid the vertical borders of the board, useful for cylindrical pieces: -0.1 on the border.
* `PUSH_PROMOTION`: try to push this piece to the other side of the board, mostly for pawns: up to +0.5 as the end approaches.
* `PUSH_CENTER`: meant to be used with `PUSH_PROMOTION`, try to aggressively push this piece to the other side of the board if it's in the center: -0.8 to +0.3 based on distance.