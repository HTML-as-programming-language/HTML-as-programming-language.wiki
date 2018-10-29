Assignments are used to assign a new value to a variable.


Say you have a variable called `kermit` that you have initiated like this:
```html
<var kermit=5/>
```

If you want to assign a new value to `kermit` you can use the `<assign>` tag.

Say you want to assign 20 to kermit:
```html
<assign kermit=20/>
```
OR
```html
<assign kermit>
    20
</assign>
```
C-code:
```c
kermit = 20;
```


Say you want to assign the return value of a function:
```html
<assign kermit>
    <myFunction/>
</assign>
```
C-code:
```c
kermit = myFunction();
```


Say you have a constant,
```html
<const MY_CONSTANT=50/>
```
if you want to assign the value of `MY_CONSTANT` to kermit you can do the following:
```html
<assign kermit>MY_CONSTANT</assign>
```

## Add, Minus, And-Bits, Or-Bits, Xor-Bits, Multiply, Divide & Modulo
Say you want to multiply `kermit` by 3. You could do this:
```html
<assign kermit>kermit*3</assign>
```
C-code:
```c
kermit = kermit * 3;
```
But a simpler solution is:
```html
<multiply kermit>3</multiply>
```
C-code:
```c
kermit *= 3;
```

You can do the same for other operations:

- `<add>` for `+=`
- `<minus>` for `-=`
- `<multiply>` for `*=`
- `<divide>` for `/=`
- `<modulo>` for `%=`
- `<and-bits>` for `&=` NOTE: this is a bitwise operation
- `<or-bits>` for `|=` NOTE: this is a bitwise operation
- `<xor-bits>` for `^=` NOTE: this is a bitwise operation
