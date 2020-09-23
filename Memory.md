# Memory

Memory (or ram (random access memory)) is how computers store temporary data outside of the main CPU. While the CPU has registers that can store some data, these are limited and can only store so much data at once, so ram is used to store data in a larger pool.

Ram can be thought of as a 2d array, of n*16 places (where n is some value you choose), below is an example of what ram might look like in a 16*16 2d array (creating a ram capacity of 256 bytes).

| Offset | 0  | 1  | 2  | 3  | 4  | 5  | 6  | 7  | 8  | 9  | A  | B | C | D | E | F |
| -------|----|----|----|----|----|----|----|----|----|----|----|---|---|---|---|---|
|      0 | 68 | 65 | 6C | 6C | 6F | 20 | 77 | 6F | 72 | 6C | 64 | 0 | 0 | 0 | 0 | 0 |
|      1 | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0 | 0 | 0 | 0 | 0 |
|      2 | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0 | 0 | 0 | 0 | 0 |
|      3 | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0 | 0 | 0 | 0 | 0 |
|      4 | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0 | 0 | 0 | 0 | 0 |
|      5 | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0 | 0 | 0 | 0 | 0 |
|      6 | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0 | 0 | 0 | 0 | 0 |
|      7 | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0 | 0 | 0 | 0 | 0 |
|      8 | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0 | 0 | 0 | 0 | 0 |
|      9 | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0 | 0 | 0 | 0 | 0 |
|     10 | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0 | 0 | 0 | 0 | 0 |
|     11 | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0 | 0 | 0 | 0 | 0 |
|     12 | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0 | 0 | 0 | 0 | 0 |
|     13 | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0 | 0 | 0 | 0 | 0 |
|     14 | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0 | 0 | 0 | 0 | 0 |
|     15 | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0  | 0 | 0 | 0 | 0 | 0 |

You will also no doubt notice there's combinations of letters and numbers in the first rows, these are hexadecimal numbers (base 16), in fact this is how ram is laid out, in multiples of 16, so it makes sense to use a number base of the same value.

Hexadecimal looks like the following:

1, 2, 3, 4, 5, 6, 7, 8, 9, A, B, C, D, E, F

These are the numbers 1-16 in decimal where a->10, b->11, c->12, d->13, e->14 and f->15, but you might wonder, in base 16, why f is 15? Because 10 hex is 16 decimal! If you think back to elementary school, where a simple number line (or abacus as some of my students prefer) shows the numbers of hundreds, tens and units one has, it's exactly like that except instead of hundreds, tens and units, you have 256s, 16s and units. Instead of going up in multiples of 10, one goes up in multiples of 16.

