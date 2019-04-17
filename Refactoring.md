This page illustrates what kind of refactoring will be done for this project.
## Remove Not Used Subroutine
[maker/FindSubNotUsed.sb](https://github.com/nonkitMac/Pictionary/blob/master/maker/FindSubNotUsed.sb) will find subroutines not used.  Following list is a sample output.
```
C:\Users\nonki\Documents\GitHub\Pictionary\Ellipse.sb Math_CartesianToPolar Shapes_CalcRotatePos Shapes_Move Shapes_Remove Shapes_Rotate
```
This means that subroutines Math_CartesianToPolar, Shapes_CalcRotatePos, Shapes_Move, Shapes_Remove and Shapes_Rotate should be removed from Ellipse.sb

## Add New Line Between Subroutines
Add a new line between subroutines.

## Use Caption Maker
[maker/CaptionMaker.sb](https://github.com/nonkitMac/Pictionary/blob/master/maker/CaptionMaker.sb) will create such as following code.
```
Sub Shapes_Init_Caption
  ' Shapes | Initialize shapes data
  ' return shX, shY - current position of shapes
  ' return shape - array of shapes
  shX = 426 ' x offset
  shY = 358 ' y offset
  shape = ""
  shape[1] = "func=text;x=0;y=0;text=Ellipse;fn=Trebuchet MS;fs=50;fb=True;pw=0;bc=Black;"
EndSub
```
Use this code to show the caption.
