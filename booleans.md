> # The cake is a lie
Most programming languages feature booleans. A boolean is a variable that can only have 2 values.

In most languages these 2 values are called `true` and `false`.
But in HTML we call these 2 values `cake` and `lie`.

Read here [[why we call it cake and lie]]

## So remember: `cake` = true, `lie` = false

example:

HTML:
```html
<assign myBoolean>cake</assign>
```
C-code:
```c
myBoolean = true;
```
HTML:
```html
<assign myBoolean>lie</assign>
```
C-code:
```c
myBoolean = false;
```


# Initiating a boolean
You could initate a boolean like you would initate any other variable:
```html
<var myBoolean=cake type="boolean"/>
```

But why not use a custom tag:

HTML:
```html
<cake>myBoolean</cake>
```
C-code:
```c
boolean myBoolean = true;
```

HTML:
```html
<lie>myBoolean</lie>
```
C-code:
```c
boolean myBoolean = false;
```

Remember that these tags (`<cake>` and `<lie>`) are only for initating booleans!