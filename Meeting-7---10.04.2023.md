# Meeting 7

## Details
 
 **Date:**
10/04/2023

 **Location:** 
  Boun BM

 **Duration:** 14.00 - 

## Agenda
1. Word frequency for stopwords extension.
2. Dependency parsing initial results.
4. Midterm report final content, significantly, requirements.
   
## Discussion
- Other than very general keywords like system or shall, extending stopwords list with frequent words may cause problems.
  - Words that are specific to the project like "learning space", are used repeatedly and no longer a distinguishing factor. But removing them as stopwords may damage keyword matching process for tracing. 
  - Tracing for "create learning space" will be broken if learning space is removed, it will search only for "create" which is used in almost any context.

- It is possible to detect verbs and their related noun phrases with dependency parsing. We can search with couples of verb-obj(noun), improving the accuracy of the search and getting rid of the noise.
  - The results for dependency parsing the requirements is discussed. Dependency parsing provides the type of the words and relations between them.
    - A verb can have many related words with many relation types. It seems that we can not have predefinitions like get the verb and these relations of it. This needs to be researched thoroughly.
  - It is proposed that we can also use part of speech tagging to find verbs and noun phrases. 
  - Both will be tried, may be combined and improved search will be implemented.

- We will add createdTime property for software artifacts. It is discussed that it can indicate maturity of the artifact.
- The search results, i.e. traces can be weighted with frequency of matching word. CreatedTime of artifact can also be used as a weight for traces.
- Extending requirements with their parent requirements while searching still needs to be implemented to see if it provides improvement.
  - We can also extend the requirement with glossary definitions while searching. This can improve the results but it also can introduce extra noise.
- Yake might perform poorer when stopwords are removed before keyword extraction!
- We can look for a well-defined requirements specification document to test our trace finding method.
- We will learn Neo4j and start graph visualization.


## Action Items 

| # | Details | Assignee(s) | Due | Issue |
|:-:|:---------:|:-----------:|:---:|-- |
|:-:|Trace search improvement: Dependency parsing/PoS tagging|:-----------:|:---:|-- |
|:-:|Trace search improvement: Requirements tree hierarchy|:-----------:|:---:|-- |
|:-:|Learn neo4j(Meeting with Nacar)|:-----------:|:---:|-- |
|:-:|Visualize Trace Results with neo4j|:-----------:|:---:|-- |
