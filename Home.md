Welcome to the CountTrie wiki!

CountTrie is a cython/python implementation of a trie (prefix tree) that allows for keeping track of the number of occurrences of a string in the trie. Unlike many other trie implementations, it also supports removing one or all counts of a string. It also supports matching for similar strings within a certain edit distance (although running time will grow exponentially with higher distance). This is useful for instance in bioinformatics.

## Installation

To install, type:

`pip install counttrie`

## Typical usage:

    import counttrie.counttrie as ct
    t = ct.CountTrie()
    t.add("ACGT")
    t.add("ACGGG")
    t.add("CGGGG")
    print ("ACGT" in t)


## List of supported methods (may change)

    def add(self, str seq, int count=1):
        '''Adds a sequence to the tree.'''
    
    def __iadd__(self, str seq):
        '''Adds a sequence'''

    def __contains__(self, str seq):
        '''Returns true if a tree contains a sequence.'''


