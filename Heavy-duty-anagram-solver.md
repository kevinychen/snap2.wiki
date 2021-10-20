The heavy-duty anagram solver is here: https://util.in/solver.

## Comparison with other tools

The advantages of the util.in solver are:

- Supports "low-confidence" letters, by using lowercase letters instead of uppercase. This allows you to perform search queries that you're _pretty_ sure about, but you'll still get results even if a few letters are wrong.
- Supports much larger queries, e.g. anagrams of dozens of letters or letter groups.

On the other hand, prefer [Qat](https://quinapalus.com/cgi-bin/qat) or [Nutrimatic](https://nutrimatic.org/) for simple queries like "what is an anagram of AAAGMNR" (these tools are much more standard in the puzzle community) or for complex queries (e.g. Qat's equation solver). Note complex ≠ large scale; an anagram of 30 letters is a large query but not complex.

## Syntax

- `C.t`: a simple query where you know some letters. Periods are wildcards for any letter, uppercase letters mean that you're 100% confident, and lowercase letters mean that you're 80% confident, i.e. the solver may return results with different letters if they're much more common English words.
- `[BC]AT`: the square brackets means "B" **OR** "C", i.e. the solver will return BAT and CAT.
- `<AAAGMNR>`: angle brackets are anagrams, i.e. anagram all of the given letters.
- `<(AC)T>`: parentheses are groups of letters that aren't anagrammed. The solver will return ACT and TAC but not CAT.
- `<ACT><INO>`: each group of letters is anagrammed, but letters can't be anagrammed between different groups. The solver will return CATION and ACTION, but not ATONIC.
- `CAT.+`: the plus sign means the period can be duplicated any number of times (at least 1). The solver will return CATS and CATCH, but not CAST or CAT.
- `CATS?`: the question mark means the S is optional. The solver will return both CAT and CATS.

All modifiers can be recursively nested.

Note that the syntax is similar to Nutrimatic, with the exception of uppercase letters (we need to distinguish between confident letters vs. unconfident letters, whereas Nutrimatic does not).
