**Basic Idea:** Get top 3 matches above a threshold similarity score for each author URI.

**Attributes Used:** Author Birth Year, Author Name.
## **Algorithm:**
```javascript
Consider all author pairs (Ax, Ay)
     A) If author URI has a birth_year attribute
         If birth_year(Ax) == birth_year(Ay):
             Compute Hybrid Jaccard SimilarityScore(Author_Name(Ax), Author_Name(Ay))[ref. 2]
             Pick pair (Ax, Ay) if similarity_score > cutoff_threshold (T1)
     B) Compute n-grams(bi-gram) [ref. 1] on Author_Name(Ax) and Author_Name(Ay)
         If any of the n-grams matches:
             Compute Hybrid Jaccard SimilarityScore(Author_Name(Ax), Author_Name(Ay))[ref. 2]
             Pick pair (Ax, Ay) if similarity_score > cutoff_threshold (T2)
     
     Pick combined top 3 matches from A & B.
```

**Notes:**
* A is equivalent to blocking pairs based on Author Birth Year.
* B is equivalent to blocking pairs based on n-gram indexing.
* Threshold Cut-off T1 = 0.8
* Threshold Cut-off T2 = 0.9

## Hybrid Jaccard Configuration ##
```
{
    "method_type":
    {
        "type": "hybrid_jaccard",
        "partial_method": "jaro",
        "parameters":
        {
            "threshold": "0.67"
        }
    }
}
```

## **References:**
1. https://en.wikipedia.org/wiki/N-gram
2. https://pypi.python.org/pypi/hybridJaccard/0.0.3 (https://github.com/american-art/linking/tree/master/HybridJaccard)