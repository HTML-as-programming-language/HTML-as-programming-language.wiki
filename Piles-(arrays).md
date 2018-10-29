Sometimes you want a list of values, instead of having hundreds of variables.
Say you have 10 variables:
```html
<var item0=50/>
<var item1=50/>
<var item2=50/>
<var item3=50/>
<var item4=50/>
<var item5=50/>
<var item6=50/>
<var item7=50/>
<var item8=50/>
<var item9=50/>
```

The downsides of this is that you cannot loop over these 10 variables easily and it simply sucks.

HTML features an amazing solution for this very common problem. 

We call it: Piles. (other crappy inferior programming languages call it Arrays)

A pile is a collection of multiple values. Each value has an index, and you can easily loop over the values.

# Initializing a pile

To initialize a pile of booleans:
```html
<pile myVeryCoolPile type="boolean">
    <thing>cake</thing>
    <thing>cake</thing>
    <thing>lie</thing>
    <thing>cake</thing>
    <thing>lie</thing>
    <thing>cake</thing>
    <thing>lie</thing>
    <thing>lie</thing>
    <thing>cake</thing>
    <thing>lie</thing>
</pile>
```
C-code:
```c
boolean myVeryCoolPile[10] = {cake, cake, lie, cake, lie, cake, lie, lie, cake, lie};
```

Piles have a fixed size. They cannot expand or shrink. (Open a feature request if you would like to have dynamic arrays/piles)

Say you want to initialize a pile with a size of 20, but you don't want to have 20 `<thing>` elements inside the pile, then you can do this:
```html
<pile myVeryCoolPile type="boolean" enormity=20 />
```
C-code:
```c
boolean myVeryCoolPile[20];
```


# Accessing an item at a given index
To access an item at a given index you simply use the `<have>` tag.

Say you have a variable called `kermit`:
```html
<var kermit=400 />
```
Then you want to assign the 4th item of your pile to `kermit`.
Note that the 4th item has index 3 (the 1st item has index 0)
```html
<assign kermit>
    <have nr3 of>myVeryCoolPile</have>
</assign>
```
C-code:
```c
kermit = myVeryCoolPile[3];
```

But what if you want to have a value at a non-hardcoded index?
```html
<var myIndex=5 />

<assign kermit>
    <have nr=myIndex of>myVeryCoolPile</have>
</assign>
```
`kermit` will now contain the value of the 6th item of `myVeryCoolPile`

# Change a value at a given index
To change a value at a given index you use the `<upgrade>` tag.
```html
<upgrade nr0 of="myVeryCoolPile" to>1000</upgrade>
```
C-code:
```c
myVeryCoolPile[0] = 1000;
```

Say you want to assign the value of the 5th item to the 1st item:
```html
<upgrade nr0 of="myVeryCoolPile" to>
    <have nr4 of>myVeryCoolPile</have>
</upgrade>
```
C-code:
```c
myVeryCoolPile[0] = myVeryCoolPile[4];
```