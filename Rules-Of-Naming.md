Here's some more information about how and why I created the Universal Taxonomy Database. Please excuse the occasional rants, I've spent many months of the best years of my life discovering and fixing other people's mistakes/laziness, it makes you a bit crazy. Enjoy!

# Standards and Modifications
Here are some of the major steps I took to get conformation of all taxonomic ranks.
1. All non-cellular organisms are now under the kingdom "Mobile Nucleic Acids" or MONA. This was chosen because it best encompasses what transposons, insertion sequences, phages, satellites, viroids, and viruses really are. Only very recently has concerted effort been made to conform viral naming to any kind of standard. Personally I chose to use the actual physical structure (eg single strand RNA) and how they transmit themselves (eg transposition) rather than gene content similarity to divide viral phyla/classes.
    * MONA "phyla" consist of VIRUSES, TRANSPOSONS, PLASMIDS, and CONSTRUCTS. Constructs include artificially created sequences.
    * VIRUSES "classes" consist of (DS|SS)(DNA|RNA)_(POS|NEG|RT) viruses (eg "SSRNA_RT"), PHAGES, and SATELLITES.
2. 

## Code Walk-through
1. Input current viral phylogeny: 
    * All non-cellular organisms 
    * this gets the viral structure (eg. phage, ssRNA, dsDNA)