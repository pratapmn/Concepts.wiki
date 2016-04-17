#Grouping Problems
In this class of problems we need to group items with similar traits.
* Easiest way to code in programme is to think of this unique trait as a Hash value. 
* Now figure out a function to return this hash
* Then use a HashMap to go the grouping by having the hash as the key.

##Example problem space
* Group words that match shift distance
* Group words which are anagrams

##Algorithm
    input{}
    lookup{}
    foreach item in input{}
        hash = findUniqueTraitHash( item )
        Add item lookup at hash
    return convertToOutput( lookup{} )
