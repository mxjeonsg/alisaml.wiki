## [AlisaML Documentation Index](https://github.com/mxjeonsg/alisaml/wiki/AlisaML-documentation-index)/Types


### ||| General note |||

In general, there are types like `u16` and `ushort`, `u64` and `ulong`. The reason for me to do it is because
for me, `u16` or `u32` or so it's more easier to remember for me. the `uchar` or `uint` may be more easier
for other people that may use this, and I wanna left that flexibility free.


### ||| Type `v0` |||

Implementation: `#define v0 void`

This type is literally nothing. It's a macro that evaluates `v0` replacing it with
`void`. Nothing special here.



### ||| Types `u1` and `i1` |||

Implementation: `typedef enum _bool { True = (34+35==69), False = (1+1==3) } u1, i1;`

This type it's an enumeration resembling booleans. <br>
The whole logic in the name choice it's because it's a single bit. In 1 it's `True` and in 0 is `False`.


### ||| Types `u8` and `uchar` |||

Implementation:
* `typedef unsigned char u8;`
* `typedef unsigned char uchar;`

This types are 8-bit (1 byte) unsigned integers. This usually are used in strings, I use `u8*` for strings allocated
with `[malloc(3)](https://man7.org/linux/man-pages/man3/malloc.3.html)` or `[allocateString(...)](https://github.com/mxjeonsg/alisaml/blob/main/include-internal/alisaml.h#L156)` and `i8*` for constant strings. (`const i8* str = ...;`)


### ||| Types `i8` and `ichar` |||

Implementation:
* `typedef char i8;`
* `typedef char ichar;`

This types are 8-bit (1 byte) signed integers. This is usually the default for strings across the C programming community I've been around.


### ||| Types `u16` and `ushort` |||

Implementation:
* `typedef unsigned short u16;`
* `typedef unsigned short ushort;`

This types are 16-bit (2 bytes, 1 word) unsigned integers. For people that are worried for using the right size for a given
integer, there you go. (Or if you are a bit pedantic with yourself about that like me, there you go too. XD)


### ||| Types `i16` and `ishort` |||

Implementation:
* `typedef short i16;`
* `typedef short ishort;`

This types are 16-bit (2 bytes, 1 word) signed integers. For people that are worried for using the right size for a given
integer, there you go. (Or if you are a bit pedantic with yourself about that like me, there you go too. XD)


### ||| Types `u32` and `uint` |||

Implementation:
* `typedef unsigned int u32;`
* `typedef unsigned int uint;`

This types are 32-bit (4 bytes, 2 words) unsigned integers. Usual type, nothing special. For for loops, storing huge integers
and perfect for bitmasking.


### ||| Type `i32` and `int` |||

Implementation:
* `typedef int i32;`

This type is a 32-bit (4 bytes, 2 words) signed integer. Usual type, nothing special. For for loops, storing huge integers
and perfect for bitmasking.


### ||| Types `u64` and `ulong` |||

Implementation:
* `typedef unsigned long long int u64;`
* `typedef unsigned long long int ulong;`

This types are 64-bit (8 bytes, 4 words) unsigned integers. Is this type is most used for sizes about anything.


### ||| Types `i64` and `ilong` |||

Implementation:
* `typedef long long int i64;`
* `typedef long long int ilong;`

This types are 64-bit (8 bytes, 4 words) signed integers. Is this type is most used for sizes about anything too, but used too for error 
expressing.


### ||| Types `usize` and `usz` |||

Implementation:
* `typedef unsigned long long int usize;`
* `typedef unsigned long long int usz;`

This types are essentially u64 or ulong. XD
Is an alias but specifically for sizes.


### ||| Types `isize` and `isz` |||

Implementation:
* `typedef long long int isize;`
* `typedef long long int isz;`

This types are essentially i64 or ilong. XD
Is an alias but specifically for signed sizes.


### ||| Type `f16` |||

Implementation:
* `typedef short f16;`

This type are for short floats. XD
Because there aren't enough types. (Shoutout to Rust)

### ||| Type `f32` |||

Implementation:
* `typedef float f32;`

This type is a normal float.
Because there aren't enough types. (Shoutout to Rust) x2


### ||| Type `f64` |||

Implementation:
* `typedef double f64;`
This type is a double float.
Because there aren't enough types. (Shoutout to Rust) x2