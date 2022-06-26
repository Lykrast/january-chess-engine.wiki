Gamemodes are loaded from the resources/gamemodes folder, and must be made in the Json format.

The goal is always to checkmate the opponent's royal piece(s) if they have any, or stalemate your opponent by making them have no legal move on their turn.

# Values

## name

The name of the gamemode in human readable form. This is what is displayed in the gamemode selection screen.

## description

A description of the gamemode. If unspecified, defaults to "No description."

## width

Width of the board.

## height

Height of the board.

## lines

An array of optional cosmetic lines to draw on the board. They don't have any gameplay implication, but can help player remember restrictions, like the citadel and river in Xiangqi.

Each element must be an array with 4 integers, with in order:
* x starting coordinate
* y starting coordinate
* x ending coordinate
* y ending coordinate

Unlike other coordinates, those are the top left corners of squares instead of actual squares. `0,0` is the top left corner of the board, `1,2` is the top left corner of the square that is second to the right and third from the top.

## pieces

An array of different placements of [[Pieces]]. Each is an object with the following attributes:

* `piece` : id (lowercase filename without extension) of the piece to place
* `x` : horizontal position to place the piece, must be between 0 and the width of the board - 1
* `y` : vertical position to place the piece, must be between 0 and the height of the board - 1
* `side` : which side does this piece belongs to, must be `white` or `black`
* `xlen` _(optional)_ : places multiple pieces in a rectangle of this horizontal length, starting at `x` (defaults to 1)
* `ylen` _(optional)_ : places multiple pieces in a rectangle of this vertical length, starting at `y` (defaults to 1)

## promotions _(optional)_ 

An array of id (lowercase filename without extension) of the pieces that pieces with moves under a ModPromotion can promote into if they don't have their own promotion list.

Defaults to an empty list.

## promotionswhite _(optional)_ 

An array of id (lowercase filename without extension) of the pieces that white pieces with moves under a ModPromotion can promote into if they don't have their own promotion list.

Defaults to the value of `promotions`.

## promotionsblack _(optional)_ 

An array of id (lowercase filename without extension) of the pieces that black pieces with moves under a ModPromotion can promote into if they don't have their own promotion list.

Defaults to the value of `promotions`.

## checkpolicy _(optional)_ 

One of the following values to determine how the game handles check if some side has multiple royal pieces (defaults to `all`) :
  * `any` : checkmating any royal piece wins, no royal piece can be put in check
  * `all` : all royal pieces must be checkmated at once (or captured until one remains which needs to be checkmated), royal pieces can be put in check and captured provided the other ones are still safe

## options _(optional)_ 

An array of option groups, defaulting to an empty one.

For each option group, one of its options must be selected before starting a new game. Each selected option can place new pieces on the board and/or add promotion options to either side. It must have the following attributes:

* `name` : human readable name to be displayed
* `values` : array of options to choose from for this group, each option is an object with the following attributes:
  * `name` : human readable name to be displayed
  * `promotions` _(optional)_ : array of id (lowercase filename without extension) of the pieces to add to both sides' promotion list
  * `promotionswhite` _(optional)_ : array of id (lowercase filename without extension) of the pieces to add to white's promotion list (defaults to the value of `promotions`)
  * `promotionsblack` _(optional)_ : array of id (lowercase filename without extension) of the pieces to add to black's promotion list (defaults to the value of `promotions`)
  * `pieces` _(optional)_ : array of placement of pieces to add to the board, same format as the global `pieces` attribute