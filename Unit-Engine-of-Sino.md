## Dimensions of the Vector

System of Units standartized any unit in the universe. Any unit can be broken down into **seven fundamental base quantities**. Everything else  We define a fixed-length array (vector) where each position corresponds to one of the SI base units:

Index | Base Quantity | Symbol | Physical Meaning
-- | -- | -- | --
0 | Length | $L$ | Distance, height, width ($m$)
1 | Mass | $M$ | Amount of matter ($kg$)
2 | Time | $T$ | Duration ($s$)
3 | Electric Current | $I$ | Flow of charge ($A$)
4 | Temperature | $\Theta$ | Thermodynamic state ($K$)
5 | Amount of Substance | $N$ | Molecular count ($mol$)
6 | Luminous Intensity | $J$ | Brightness ($cd$)

## Encoding Units as Vectors
To represent a unit, we look at its **formula **and put the exponents into the vector.

### Example A: Velocity
The formula for velocity is _Distance/Time_, which is _L^1 * T^-1_
- **Vector**: `[1, 0, -1, 0, 0, 0, 0]`
- (Length is power 1, Time is power -1, everything else is 0).

### Example B: Force (Newtons)
From Newton's Second Law (_F=ma_), Force is _Mass x Acceleration_. Acceleration is _Length/Time^2_. So, Force is _M^1 * L^1 * T^-2_.
 - **Vector**: `[1, 1, -2, 0, 0, 0, 0]`

### Example C: Pure Numbers (Scalars)
A dimensionless number (like $\pi$ or a count of 10 apples) has no units.
- **Vector**: `[0, 0, 0, 0, 0, 0, 0]`
