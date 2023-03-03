This is a list of all valid [[Moves]] types.

# Generic movements

The most generic movements.

## Leaper

Leaps in the same manner as an orthodox Knight, but with a configurable range. In Betza notation, this corresponds to `(far, near)`.

Attributes :
* `near` : length of the short side of the leap
* `far` : length of the long side of the leap

## LeaperNarrow

Leaps in the same manner as an orthodox Knight on the most vertical moves, but with a configurable range. In Betza notation, this corresponds to `fb(far, near)`.

Attributes :
* `near` : length of the short side of the leap
* `far` : length of the long side of the leap

## LeaperWide

Leaps in the same manner as an orthodox Knight on the most horizontal moves, but with a configurable range. In Betza notation, this corresponds to `lr(far, near)`.

Attributes :
* `near` : length of the short side of the leap
* `far` : length of the long side of the leap

## LeaperLame

Moves in the same manner as a Xiangqi Horse, but with a configurable range. This does the same move as a Leaper, but instead of leaping over pieces it slides orthogonally then diagonally in order to make the full move, and thus can be blocked.

Attributes :
* `near` : length of the short side of the leap
* `far` : length of the long side of the leap

## LeaperOrthogonal

Leaps a specified number of cases in the orthogonal directions. In Betza notation, this corresponds to `(range, 0)`. A similar effect can be obtained with the Leaper type, but using this one is slightly more performance friendly.

Attributes :
* `range` : length of the leap

## LeaperDiagonal

Leaps a specified number of cases in the diagonal directions. In Betza notation, this corresponds to `(range, range)`. A similar effect can be obtained with the Leaper type, but using this one is slightly more performance friendly.

Attributes :
* `range` : length of the leap

## Rider

Makes consecutive leaps in the same manner as the Leaper type, staying in the same direction.

Attributes :
* `max` _(optional)_ : maximum number of leaps in each direction, negative number meaning unlimited (defaults to -1)
* `near` : length of the short side of the leap
* `far` : length of the long side of the leap

## RiderCircular

Makes consecutive leaps in the same manner as the Leaper type, turning 45° at every step. This is the type of move that the Rose from Ralph Betza's Chess on a Really Big Board uses.

Attributes :
* `near` : length of the short side of the leap
* `far` : length of the long side of the leap

This move ignores the specified Direction.

## RiderBent

Makes an initial leap, then continue as a Rider in the same direction using another leap.

Attributes :
* `ridemode` _(optional)_ : indicate how to alternate between the leaps, can have 2 values (defaults to `continue`) :
  * `continue` : start with the first leap then ride with the second
  * `alternate` : alternate between the first and the second leap in the same direction, starting with the first
* `firstnear` : length of the short side of the first leap
* `firstfar` : length of the long side of the first leap
* `secondnear` : length of the short side of the second leap
* `secondfar` : length of the long side of the second leap

## RiderCrooked

Makes consecutive leaps in the same manner as the Leaper type, but alternates how it moves at each step. May need cleaning up.

Attributes :
* `near` : length of the short side of the leap
* `far` : length of the long side of the leap

## Teleport

Moves to any square on the board. It is highly recommended to gate this behind restrictions or to make it non capturing for any practical application.

This move ignores the specified Direction.

## LeaperCylinder

Leaps in the same manner as an orthodox Knight with a configurable range, but wraps around the board as if it were a cylinder. In Betza notation, this corresponds to `o(far, near)`.

Attributes :
* `near` : length of the short side of the leap
* `far` : length of the long side of the leap
* `wrap` _(optional)_ : one of the following values to determine which edges of the board wrap (defaults to `horizontal`) :
  * `horizontal` : board wraps horizontally (left side with right side)
  * `vertical` : board wraps vertically (bottom side with top side)
  * `both` : board wraps on all sides

## LeaperNarrowCylinder

Leaps in the same manner as an orthodox Knight on the most vertical moves with a configurable range, but wraps around the board as if it were a cylinder. In Betza notation, this corresponds to `ofb(far, near)`.

Attributes :
* `near` : length of the short side of the leap
* `far` : length of the long side of the leap
* `wrap` _(optional)_ : one of the following values to determine which edges of the board wrap (defaults to `horizontal`) :
  * `horizontal` : board wraps horizontally (left side with right side)
  * `vertical` : board wraps vertically (bottom side with top side)
  * `both` : board wraps on all sides

## LeaperWideCylinder

Leaps in the same manner as an orthodox Knight on the most horizontal moves with a configurable range, but wraps around the board as if it were a cylinder. In Betza notation, this corresponds to `olr(far, near)`.

Attributes :
* `near` : length of the short side of the leap
* `far` : length of the long side of the leap
* `wrap` _(optional)_ : one of the following values to determine which edges of the board wrap (defaults to `horizontal`) :
  * `horizontal` : board wraps horizontally (left side with right side)
  * `vertical` : board wraps vertically (bottom side with top side)
  * `both` : board wraps on all sides

## LeaperOrthogonalCylinder

Leaps a specified number of cases in the orthogonal directions, but wraps around the board as if it were a cylinder. In Betza notation, this corresponds to `o(range, 0)`. A similar effect can be obtained with the LeaperCylinder type, but using this one is slightly more performance friendly.

Attributes :
* `range` : length of the leap
* `wrap` _(optional)_ : one of the following values to determine which edges of the board wrap (defaults to `horizontal`) :
  * `horizontal` : board wraps horizontally (left side with right side)
  * `vertical` : board wraps vertically (bottom side with top side)
  * `both` : board wraps on all sides

## LeaperDiagonalCylinder

Leaps a specified number of cases in the diagonal directions, but wraps around the board as if it were a cylinder. In Betza notation, this corresponds to `o(range, range)`. A similar effect can be obtained with the LeaperCylinder type, but using this one is slightly more performance friendly.

Attributes :
* `range` : length of the leap
* `wrap` _(optional)_ : one of the following values to determine which edges of the board wrap (defaults to `horizontal`) :
  * `horizontal` : board wraps horizontally (left side with right side)
  * `vertical` : board wraps vertically (bottom side with top side)
  * `both` : board wraps on all sides

## RookCylinder

Moves as an orthodox Rook, sliding any number of squares in any orthogonal direction, but wraps around the board as if it were a cylinder. In Betza notation, this corresponds to `oR`.

Attributes :
* `max` _(optional)_ : maximum number of steps in each direction, negative number meaning unlimited (defaults to -1)
* `wrap` _(optional)_ : one of the following values to determine which edges of the board wrap (defaults to `horizontal`) :
  * `horizontal` : board wraps horizontally (left side with right side)
  * `vertical` : board wraps vertically (bottom side with top side)
  * `both` : board wraps on all sides

## BishopCylinder

Moves as an orthodox Bishop, sliding any number of squares in any diagonal direction, but wraps around the board as if it were a cylinder. In Betza notation, this corresponds to `oB`.

Attributes :
* `max` _(optional)_ : maximum number of steps in each direction, negative number meaning unlimited (defaults to -1)
* `wrap` _(optional)_ : one of the following values to determine which edges of the board wrap (defaults to `horizontal`) :
  * `horizontal` : board wraps horizontally (left side with right side)
  * `vertical` : board wraps vertically (bottom side with top side)
  * `both` : board wraps on all sides

# Presets

Those movements are simply shortcuts for common pieces movement.

## Wazir

Can step to any orthogonally adjacent square. In Betza notation, this corresponds to `W`.

Equivalent to a LeaperOrthogonal with `range` 1.

## Ferz

Can step to any diagonally adjacent square In Betza notation, this corresponds to `F`.

Equivalent to a LeaperDiagonal with `range` 1.

## Dabbaba

Can leap 2 cases in any orthogonal direction, ignoring intermediate pieces. In Betza notation, this corresponds to `D`.

Equivalent to a LeaperOrthogonal with `range` 2.

## Alfil

Can leap 2 cases in any diagonal direction, ignoring intermediate pieces. In Betza notation, this corresponds to `A`.

Equivalent to a LeaperDiagonal with `range` 2.

## Knight

Moves like an orthodox Knight, by leaping 2 cases in an orthogonal direction then 1 step perpendicular to that initial move. In Betza notation, this corresponds to `N`.

Equivalent to a Leaper with `near` 1 and `far` 2.

## King

Can step to any adjacent square. In Betza notation, this corresponds to `K` or `WF`.

Equivalent to using both Wazir and Ferz.

## Rook

Moves as an orthodox Rook, sliding any number of squares in any orthogonal direction. In Betza notation, this corresponds to `R`.

Attributes :
* `max` _(optional)_ : maximum number of steps in each direction, negative number meaning unlimited (defaults to -1)

Equivalent, but more performance friendly than using a Rider with `near` 0 and `far` 1.

## Bishop

Moves as an orthodox Bishop, sliding any number of squares in any diagonal direction. In Betza notation, this corresponds to `B`.

Attributes :
* `max` _(optional)_ : maximum number of steps in each direction, negative number meaning unlimited (defaults to -1)

Equivalent, but more performance friendly than using a Rider with `near` 1 and `far` 1.

# Specialized movements

Those movements are less reusable as they are much more specific.

## Pawn

Moves as an orthodox Pawn, 1 step forward without capturing or 1 step diagonally forward for capturing. On the first move, can slide a certain number of squares forward. When doing so, another Pawn may capture it en passant if eligible. Needs cleanup.

Attributes :
* `initialstep` _(optional)_ : amounts of additional steps the piece can make on its first move, defaults to 1, 0 disables this feature and en passant

This move ignores the specified Mode.

## Castle

A Castle move. Needs cleanup.

Attributes :
* `leftdistance` _(optional)_ : how many squares will the piece move when castling to the left, -1 will scale according to the board's size (defaults to -1)
* `rightdistance` _(optional)_ : how many squares will the piece move when castling to the right, -1 will scale according to the board's size (defaults to -1)

This move ignores the specified Mode.

## Cannon

Moves as a Cannon from Xiangqi, moving like a Rook but must jump over a single piece (friendly or enemy) along its path to capture. The jumped piece is unaffected.

This move ignores the specified Mode.

## Vao

Moves as a diagonal Cannon from Xiangqi, moving like a Bishop but must jump over a single piece (friendly or enemy) along its path to capture. The jumped piece is unaffected.

This move ignores the specified Mode.

## Grasshopper

Moves like a Queen, but only by hopping over the first encountered piece (friendly or enemy) along the way; landing right after the jumped piece. The jumped piece is unaffected.

* `max` _(optional)_ : maximum number of leaps in each direction, negative number meaning unlimited (defaults to -1)

## Locust

Similar to Grasshopper, but cannot jump over friendly pieces, cannot land on an occupied square, and captures the jumped piece.

This move ignores the specified Mode.

## Edgehog

Moves like a Queen, but must either start or end its movement on a square on the edges of the board.

## BishopReflecting

Moves like a Bishop, but bounces off the edges of the board.

## Advancer

Moves like a Queen, but cannont land on an enemy piece. Instead, if the piece ends its movement a step away (in its current direction) from an enemy piece, that enemy piece is captured.

This move ignores the specified Mode.

## Withdrawer

Moves like a Queen, but cannont land on an enemy piece. Instead, when moving away from an initially adjacent enemy piece, that piece is captured.

This move ignores the specified Mode.

## Checkers

Moves like a Checkers piece, which is a single step diagonally when not capturing, and leaping over an enemy piece a single diagonal step away by landing on an empty square right after it. The piece may then continue chaining as many capturing moves as possible as long as they are legal.

Attributes :
* `longestonly` _(optional)_ : if false, the piece may stop at any point during a chain capture, if true (by default) then it cannot stop during a chain capture if it could continue

## Long Leaper

Moves like a Queen, but cannont land on an enemy piece. Instead, if the square directly after an enemy piece, it can leap over and capture it before continuing its move as normal. It may chain as many captures as possible as long as there's an empty square after each capture enemy piece.

This move ignores the specified Mode.

# Modifiers

Modifiers contains more moves (which can be other modifiers) in order to change their behavior. Their names all start with Mod.

## ModPromotion

When this piece reaches the last few rows, it may promote to any specified piece.

Attributes :
* `promoted` _(optional)_ : array of id (lowercase filename without extension) of the pieces it can change into when promoting, defaults to using the gamemode's promotion list
* `symmetry` _(optional)_ : one of the following values to determine how to mirror the area for **white** (defaults to `vertical`) :
  * `none` : do not change the restriction for black
  * `horizontal` : mirror along the y-axis
  * `vertical` : mirror along the x-axis
  * `central` : mirror along both axis
* `xmin` _(optional)_ : the left-most file/column of the promotion zone for black, or -1 to not bound in that direction (defaults to -1)
* `xmax` _(optional)_ : the right-most file/column of the promotion zone for black, or -1 to not bound in that direction (defaults to -1)
* `ymin` _(optional)_ : the bottom-most rank/line of the promotion zone for black, or -1 to not bound in that direction (defaults to -1)
* `ymax` _(optional)_ : the top-most rank/line of the promotion zone for black, or -1 to not bound in that direction (defaults to -1)
* `invert` _(optional)_ : if true inverts the area, the piece promotes outside of it instead of inside (defaults to false)

## ModPromotionSingle

When this piece reaches the last few rows, it promotes to the specified other piece.

Attributes :
* `promoted` : id (lowercase filename without extension) of the piece to change into when promoting
* `symmetry` _(optional)_ : one of the following values to determine how to mirror the area for **white** (defaults to `vertical`) :
  * `none` : do not change the restriction for black
  * `horizontal` : mirror along the y-axis
  * `vertical` : mirror along the x-axis
  * `central` : mirror along both axis
* `xmin` _(optional)_ : the left-most file/column of the promotion zone for black, or -1 to not bound in that direction (defaults to -1)
* `xmax` _(optional)_ : the right-most file/column of the promotion zone for black, or -1 to not bound in that direction (defaults to -1)
* `ymin` _(optional)_ : the bottom-most rank/line of the promotion zone for black, or -1 to not bound in that direction (defaults to -1)
* `ymax` _(optional)_ : the top-most rank/line of the promotion zone for black, or -1 to not bound in that direction (defaults to -1)
* `invert` _(optional)_ : if true inverts the area, the piece promotes outside of it instead of inside (defaults to false)

## ModRestriction

Prevents this piece from ending its moves outside of a specified range. Note that the provided coordinates are for White, and that they are 0-indexed.

Attributes :
* `symmetry` _(optional)_ : one of the following values to determine how to mirror the bounds for black (defaults to `vertical`) :
  * `none` : do not change the restriction for black
  * `horizontal` : mirror along the y-axis
  * `vertical` : mirror along the x-axis
  * `central` : mirror along both axis
* `xmin` _(optional)_ : the left-most file/column this piece can reach, or -1 to not bound in that direction (defaults to -1)
* `xmax` _(optional)_ : the right-most file/column this piece can reach, or -1 to not bound in that direction (defaults to -1)
* `ymin` _(optional)_ : the bottom-most rank/line this piece can reach, or -1 to not bound in that direction (defaults to -1)
* `ymax` _(optional)_ : the top-most rank/line this piece can reach, or -1 to not bound in that direction (defaults to -1)
* `invert` _(optional)_ : if true inverts the area, preventing the piece from entering the area rather than from leaving (defaults to false)

## ModCaptureRoyal

Prevent this piece from capturing a non-royal piece.

## ModCaptureNonRoyal

Prevent this piece from capturing a royal piece.

## ModCoordinator

When this piece ends its move, it captures enemy pieces at both intersections of orthogonal lines coming out of this piece and its friendly royal piece.

## ModCapricorn

When this piece ends its move, it captures all enemy pieces adjacent to its landing location (both orthogonally and diagonally).

## ModSwap

Instead of capturing by replacement, this piece swaps position with what it lands on.

## ModMagnetic

When this piece ends its move, the nearest piece in each orthogonal direction (rook move) is either attracted next to the moving piece or repelled in the same direction, stopping at the edge of the board or on another unit.

Attributes :
* `friendly` : one of the following values to determine what behavior to apply to friendly pieces :
  * `none` : piece is unaffected, but can still block the effect
  * `repel` : piece is repelled
  * `attract` : piece is attracted
* `enemy` _(optional)_ : same as `friendly` but for enemy pieces
* `affectroyal` _(optional)_ : if false, royal pieces are not affected but they can still block the effect (defaults to `true`)

## ModSuicide

Removes the piece after it captures something by replacement. This only works if the piece didn't move right after.

## ModIgui

After a capture by replacement, moves the piece back to where it captured from. This only works if the piece didn't move right after.

## ModNemesis

Only allow movements that reduce manhattan distance to an enemy royal piece.

# Conditions

Conditions contains more moves (which can be other conditions or modifiers) in 2 separate groups. When the condition they test for is fulfilled, they use the moves in their `true` field, and when it isn't they use the `false` ones. Their names all start with Cond.

## CondVirgin

Evaluates to true if this is the piece's first move.

## CondRestriction

Evaluates to true if the piece is inside a specified range. Note that the provided coordinates are for White, and that they are 0-indexed.

Attributes :
* `symmetry` _(optional)_ : one of the following values to determine how to mirror the bounds for black (defaults to `vertical`) :
  * `none` : do not change the restriction for black
  * `horizontal` : mirror along the y-axis
  * `vertical` : mirror along the x-axis
  * `central` : mirror along both axis
* `xmin` _(optional)_ : the left-most file/column this piece can reach, or -1 to not bound in that direction (defaults to -1)
* `xmax` _(optional)_ : the right-most file/column this piece can reach, or -1 to not bound in that direction (defaults to -1)
* `ymin` _(optional)_ : the bottom-most rank/line this piece can reach, or -1 to not bound in that direction (defaults to -1)
* `ymax` _(optional)_ : the top-most rank/line this piece can reach, or -1 to not bound in that direction (defaults to -1)
* `invert` _(optional, ignorable)_ : if true inverts the true and false value by inverting the area (defaults to false)