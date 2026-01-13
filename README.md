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

