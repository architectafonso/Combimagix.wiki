# Loops
This class contains loops that relate to combinatorics.
The ForCombo method can be used in a simulation, to obtain pairs of objects and test for collision.

## ForCombo
This method allows you to perform an action for each combination or permutation of a collection.
Think of it like a foreach loop, except for combinations of values.

Parameters:
* NumberOfItems: the number of items per combination, can be larger than the collection count if it's with replacement.
* Collection: the array or collection you want to get combinations from.
* CustomAction: an T[] Action delegate that receives an array of items from the collection and performs an action on them.
* IsPermutation: if true, the loop will iterate over every permutation, if false, will iterate over every combination (see below).
* WithReplacement: if true, the loop will iterate every combination or permutation with replacement, if false, it will iterate over simple combinations or permutations (see below).

### Permutations and Combinations, Simple and With Replacement
Set: { A, B, C } NumberOfItems: 2

Simple Combinations: { AB, AC, BC }

Simple Permutations: { AB, BA, AC, CA; BC, CB }

Combinations With Replacement: { AA, AB, AC, BB, BC, CC }

Permutations With Replacement: { AA, AB, AC, BA, BB, BC, CA, CB, CC }

The combinations don't care about order of the members, so AB is the same as BA, and this 2 will only come out together once.
Permutations care about order, so AB and BA will both be iterated by the loop.

Simple: means that each member can only appear once in each combination/permutation, in no case you will iterate over two copies/references of the same object.

With replacement: includes the cases in witch the same object appears more than once.


