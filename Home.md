Welcome to the CountTrie wiki!

CountTrie is a cython/python implementation of a trie (prefix tree) that allows for keeping track of the number of occurrences of a string in the trie. Unlike many other trie implementations, it also supports removing one or all counts of a string. It also supports matching for similar strings within a certain edit distance (although running time will grow exponentially with higher distance).

To install, type:

pip install counttrie

