## Function Name
BackgroundBufferSegment

## Description
This function serves to allocate in the heap (part of memory out of code and data segment), a virtual video memory, the background buffer. The background buffer stores the background (a kind of screen buffer where there is only the background, with pellets).
This buffer is dynamic, because, the pellets and gums are updated in it, following the progression of pacman.
Each time we need to restore the background after the passage of a ghost, we read in this buffer to overwrite the ghost with the right background (pellet or not).
          
## Parameters:
This function needs to define a bss variable ('BackgroundBufferSegment resw 1') to store the adress' segment of the background buffer.
This function needs to include the heap library.

## Return Type
This function doesn't return anything.
Even if this function overwrite ax and bx, as it is called at the very beginning, just after the building of the screen buffer, it doesn't matter at all.

## Usage Example:
An example were we clear a ghost , reading the background
```
ClearScreen:
      ;clear the screen by filling it with a unique color (stored in al)

      ;set the source 'al'
      mov al, 0x00 ; color to fill the screen 
      
      ;set the destination 'es:di' :
      push word [ScreenBufferSegment] ; segment destination
      pop es 
      mov di, 0 ; begin the offset (pixel position) at 0

      mov cx, SCREEN_WIDTH*SCREEN_HEIGHT 
      rep stosb 
      
      ret
```
And then, to update the screen, you just call the function 'UpdateScreen'

## Important Notes

Call this function once , before dispalying anything.

## Modifications History
None

## Test Cases
call SetVideoMode
call ScreenBuffer
call ClearScreen -> modify the value of 'al' to have a special color
call UpdateScreen

if you see the screen filed by this special color : you used well the screen buffer, which had been well built.

## Additional Documentation:
None

## Author:
@benoitdekeyn , developper