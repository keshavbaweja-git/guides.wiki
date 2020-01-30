```
# Length of a string/tuple/list
len(a)

# String to list
aList = list(a)

# List to String
a = "".join(aList)

# String to Integer
aInt = int(a)

# Integer to String
a = str(aInt)

# Range - (0:n]
range(n)

# Add an element b to a list aList
aList.append(b)

# Add all elements of list bList to list aList
aList.extend(bList)

# Iterate items in a dictionary
for k, v in aDict.items():

# Flatten an iterable
def flattenList(array):
    res = []
    for el in array:
        if isinstance(el, (list, tuple)):
            res.extend(flattenList(el))
            continue
        res.append(el)
    return res

# Combinations of two iterables
import iterables
combos = iterables.combinations(a, b)

# Product of two iterables
import iterables
productList = list(iterables.product(a, b))





```