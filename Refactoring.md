This page illustrates what kind of refactoring will be done for this project.
## Remove Not Used Subroutine
[maker/FindSubNotUsed.sb](https://github.com/nonkitMac/Pictionary/blob/master/maker/FindSubNotUsed.sb) will find subroutines not used.  Following list is a sample output.
```
C:\Users\nonki\Documents\GitHub\Pictionary\Ellipse.sb Math_CartesianToPolar Shapes_CalcRotatePos Shapes_Move Shapes_Remove Shapes_Rotate
```
This means that subroutines Math_CartesianToPolar, Shapes_CalcRotatePos, Shapes_Move, Shapes_Remove and Shapes_Rotate should be removed from Ellipse.sb

## Add New Line Between Subroutines
Add a new line between subroutines.
