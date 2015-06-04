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
    
    def remove(self, str seq, bool allinstances=True)
        '''Removes a sequence from the tree, or just a count.'''
    
    def __isub__(self, str seq):
        '''Removes all instances of a sequence.'''
    
    def list get_sequences(self):
        '''Returns all the unique sequences of the tree as a list,
        with counts as a second list.'''
    
    def int get_count(self, str seq):
        '''Returns the count of a sequence.'''
    
    def remove_count_range(self, int min, int max):
        '''Removes all sequences within count range [min,max].'''
    
    def set find(self, str seq, int max_mismatches, bool allow_indels=False):
        '''Finds all sequences within a certain edit distance from
        a sequence, output as a set of sequences.'''
    
    def set find_equal_length_optimized(self, str seq, int max_mismatches, bool allow_indels=False):
        '''Finds all sequences within a certain edit distance from
        a sequence, output as a set of sequences ASSUMING the search string and all stored strings have equal length!'''

    def int size(self, bool count_instances=False):
        '''Returns the size of the tree, either counting unique instances
        or counting all instances.'''

    def __len__(self):
        '''Returns the number of strings.'''