# write a python function that, given a dna sequence, allows to detect if there are repeated sequences of size k(where k should be passed as an argument to the function). the result should be a dictionary with sub-sequences as keys, and their frequency subsequence values

def repeated_subsequences(dna,k):

    freq = {}

    # determining positions on dna seq
    for i in range(len(dna) - k + 1 ):
        subseq = dna[i:i+k]
        freq[subseq] = freq.get(subseq,0) + 1

    # counting frequency of subsequences
    repeated = {}
    for subseq, count in freq.items():
        if count > 1:
            repeated[subseq] = count

    return repeated

dna_seq =  "ATAGAACCAATGAACCATGATGAACCATGGATACCCAACCAACCACCC"
k = 4
print(repeated_subsequences(dna_seq,k))


# Most introns can be recognized by their consensus sequence which is defined as: GT...TAC...TAAC...AC where ... mean an unknown number of nucleotides (between 1 and 10). Write a python function given a DNA sequence, checks if it contains an intron, according to this definition. The result should be a list with all initial positions of the introns (empty list if there are none).

## Simple version
def find_introns(dna):
    results = []
    n = len(dna)

    for i in range(n):
        if dna[i:i+2] == "GT":
            for j in range(i+2, min(i+12 , n)):
                if dna[j:j+3] == "TAC":
                    for k in range(j+3,min(j+13,n)):
                        if dna[k:k+4] == "TAAC":
                            for m in range(k+4,min(k+14,n)):
                                if dna[m:m+2] == "AC":
                                    results.append(i)
    return results
                                    
            
dna = "ATGGTAAATACCCGTAACGGACGTAC"           
print(find_introns(dna))  

## Regex Version
import re

def find_introns(dna_sequence:str):

    pattern = re.compile(r'GT[ATGC]{1,10}TAC[ATGC]{1,10}TAAC[ATGC]{1,10}AC')

    positions = []
    for match in pattern.finditer(dna_sequence):
        positions.append(match.start())

    return positions

dna = "ATGGTAAATACCCGTAACGGACGTAC"           
print(find_introns(dna))  
