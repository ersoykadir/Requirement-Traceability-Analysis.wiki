# Meeting 8

## Details
 
 **Date:**
24/04/2023

 **Location:** 
  Zoom

 **Duration:** 14.00 - 15:00

## Agenda
1. Dependency parsed trace results.
2. Neo4j results
   
## Discussion
- Neo4j graph looks good. We need to start representing traces on graph for next week.
- Dependency parsing
  - Keep both nouns and noun-phrases, phrases might have shown with more weight
  - Keep both verb-dobj and verb-nounphrase(one of the nouns are dobj), again weighting can be implemented
  - Improve verb-object pairs with `preposition` links
  - `Lemmatize` whole content before trace finding.
  - Giving user a choice on displaying certain traces is essential
    - Like not showing links to simple nouns and viewing only noun-phrase links
    - Filtering out links that are formed from user interface components' words like page, screen etc.

## Action Items 

| # | Details | Assignee(s) | Due | Issue |
|:-:|:---------:|:-----------:|:---:|-- |