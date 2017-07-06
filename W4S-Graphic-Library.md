# W4S GL
W4S GL (w4sGL, Weed 4 Spacer Graphic Library) - 16 bit graphic library written in NASM, created for this project (but if you want to use this library, you can because it's under GNU GPL). So far, it contains 4 functions (`drawPixel`, `drawRectangle`, `setupVideoMode`, `setupVesa`) and it's in 'Experimental Status' (what means it's in 'w4s-experimental' branch). 
## setupVideoMode
### Description
Just sets up video mode using `int 10h`, `ah=0h` BIOS interupt.
### Parameters
* video mode in `al`
## setupVesa
### Description
Sets up VESA-Compliant video mode 1024x768.
### Parameters
None
## drawPixel
### Parameters
* Position X in `cx`
* Position Y in `dx`
* Color in `al`
### Example usage
Draws yellow pixel at [6,2]
```asm
mov cx, 6
mov dx, 2
mov al, 0xe
call drawPixel
```
## drawRectangle
### Description
Draws rectangle
### Parameters
* `sp` from moment before call in `ax`
Parameters on stack (in order to push):
* Start position X
* Start position Y
* Size X
* Size Y
* Color

_Note: push them as words (`push word value` or `pushw value`)_
### Example usage
Creates lime rectangle on [100,10] of size [50,90]. 
```asm
push word 100
push word 10
push word 50
push word 90
push word 0xa
mov ax, sp ;save stack
call drawRectangle 
```