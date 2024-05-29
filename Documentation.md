Creating a file in pi.

Create a file called sphere.pi. In this file you will find the surface area and the volume of a sphere.

Create a variable called `d` that asks the user what the diameter should be.

`var(d = input(Diameter? ))`

Now find the radius using `d`.

`var(r = fradius(_d))`

Notice that when calling `d`, you have to put a `_` infront of it to signify that you are calling a variable. Now we are going to calculate the surface area of the sphere.

`show(surface area - )`

`var(sa = sasph(_r))`

`show(_sa)`

We showed the sentence surface area to signify that we are calculating surface area, which is not necessary. Next we created a variable called `sa` that uses the `sasph()` function to find the surface area of the circle. We then used show to print out the value of `sa`.

Now we are going to do the same thing for volume, but change some things.

`show(volume - )`

`var(vol = vsph(_r))`

`show(_vol)`

When running it with `./pi sphere.pi` it lookes like this -

`Diameter? **30**`

`surface area - `

`2827.4334`

`volume - `

`14137.1669`

We can further improve this by tightning up some code. When you are using show, wou can imbed variables into the strings. We can update the code like this.

`var(sa = sasph(_r))`

`show(surface area - _sa)`

`var(vol = vsph(_r))`

`show(volume - _vol)`

When running it it lookes like this -

`Diameter? **30**`

`surface area - 2827.4334`

`volume - 14137.1669`

It lookes diferent in the terminal, but does the same thing. We can further improve this by adding functions. We can update the code to have functions.

When making a function you need two parts, the initiator, and the ending.

`func(surarea, rad)`

`var(sa = sasph(_rad))`
`show(surface area - _sa)`

`endfunc`

The `func()` tag creates a function, and the `endfunc` tag ends one