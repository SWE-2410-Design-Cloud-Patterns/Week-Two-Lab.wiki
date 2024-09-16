
## The First Three Steps
- [x] Fix any issues noted by your instructor in the previous lab's submission
- [x] Create an interface or abstract class for ```MoveBehavior```. It must have ```isValidOrdinaryMove``` and ```getCapturedPiece``` methods
in it
- [x] Create classes derived from ```MoveBehavior```. These will reflect the different ways to move pieces. You will implement the behaviors 
below; write skeleton classes for now

### Solution to First Three Steps
The following solutions are listed below here for the steps that are listed above:

1. Fix any issues noted by your instructor in the previous lab's submission
The reviews have been made and the changes have been corrected

2. Create an interface or abstract class for ```MoveBehavior```. It must have ```isValidOrdinaryMove``` and ```getCapturedPiece``` methods
   in it
```
public interface PieceBehaviorStrategy {

    /**
     * Find the piece that would be captured by moving this piece to a given square.
     * The piece is not actually captured when calling this method.
     * It is simply identified by calling this method.
     *
     * @param square The square to which a move will be mode
     * @return null if the move cannot be made.
     *      Otherwise, return the piece that would be removed by moving to that square.
     * @throws IllegalStateException IllegalStateException
     */
    Piece getCapturedPiece(Square square);

    /**
     * Method for checking if a move is made correctly
     * @param square The square to which this piece will move
     * @return true if this piece can move to that square
     * @throws IllegalStateException IllegalStateException
     */
    boolean isValidOrdinaryMove(Square square);

}

```

3. Create classes derived from ```MoveBehavior```. These will reflect the different ways to move pieces. You will implement the behaviors
   below; write skeleton classes for now
```
BlackPieceBehavior()
RedPieceBehavior()
KingPieceBehavior()
```




## The Last Three Steps
- [ ] Introduce a ```MoveBehavior``` member in ```Piece```. This member must be updated each time there is a change in the boolean used to
capture whether the piece represents a king
- [ ] Design & implement the behavior classes you introduced. This includes determining whether to use abstract or interface, determining how they
will access the piece they control, determining each method's arguments and return values, and deciding if anything needs to be moved or made 
public
- [ ] Eliminate control coupling and logic cohesion from the ```isValidOrdinaryMove``` and ```getCapturedPiece``` methods. That is, these methods
should have no if statements based on whether the piece represents a king. (There will be places in your final solutions where there are
if statements checking a piece's color; it is only the if statements checking for king pieces in these methods that must be removed)


### Solution to Last Three Steps