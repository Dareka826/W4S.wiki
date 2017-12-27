# W4S LIB
W4S LIB - library with helper functions. For now, it has 1 function: `itoa_16`.

## itoa_16
`itoa_16` is function converting 16 bit unsigned integers to strings. It's declared in [w4slib_general_functions.asm](https://github.com/MB2017/W4S/blob/w4s-experimental/W4Slib/w4slib_general_functions.asm).
### Parameters
`ax` - number

`bx` - pointer to output buffer

`cx` - base

`dx` - if not 0, output will be forced to be X char long. Bug: if `dx` is smaller than minimal count of chars needed to display number, it may be buggy, and corrupt other variables. It's recommended to reserve some bytes before buffer, to prevent corruption. 

### Example usage
Code below, converts `0x9b2` as binary to string, output is put to `buffer`. Then, `buffer` is printed on screen using `PrintString` function (defined in [w4s.asm](https://github.com/MB2017/W4S/blob/master/w4s.asm))
```asm
buffer: times 32 db 0
...
pusha
mov ax, 0x9b2
mov bx, buffer
mov cx, 2
xor dx, dx
call itoa_16
popa

mov si, buffer
call PrintString
```