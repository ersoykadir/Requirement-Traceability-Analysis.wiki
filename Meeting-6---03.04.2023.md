# Meeting 6

## Details
 
 **Date:**
02/04/2023

 **Location:** 
  Boun BM

 **Duration:** 14.00 - 

## Agenda
1. Data structures of the traceability graph.   
2. Keyword extraction methods.
3. Automatically captured traces.
4. Midterm report content.
   
## Discussion

- Requirement headers can be utilized with a tree structure
  - Thinking requirements as leaf nodes, we can merge the parents i.e. the headers to the requirement while searching
    - It will add valuable information to the search we discussed. 
    - It can introduce some leaf nodes(requirements) having similar traces links due to having similar headers,
      - We discussed that this behaviour is normal and expected from requirements that come under same headers.
  - This can be tested to check if it improves the trace production, it can be added as an option rather than forcing user to use this method.
- The keyword search for trace link building can be improved with dependency parsing.
  - Current trace links are a bit noisy, some due to bad keyword picks and some due to not relating the keywords and just plain searching.
  - It is discussed that if we find verb and object of a requirement, we can search them together, reducing the irrelevant findings.
    - For example, when `delete notes` is searched, if we search them separately, delete and notes gets a lot of matches that are not related to deleting notes, but deleting something or something related to notes.
- Another improvement for keyword search might be to separate stop word lists between english and domain specific.
- We should save our results of trace links at each improvement, letting us see the progress.
  - So we will save the files of current trace findings to repo.
- We discussed that we can test our automatic trace building method with known requirements datasets like [pure](https://zenodo.org/record/1414117) and [fabiano's user stories](https://data.mendeley.com/datasets/7zbk8zsd8y/1).
- We will get help from our friends that are working with neo4j, to get a fast grasp of it. We will set up a meeting for this, within this week.
- April 9th is the due date of our midterm report. We will write what we have done so far. 
  - Since we have most of the progress on wiki, it will be a lot easier. 
  - Just an extra, we have to write requirements of our project. 
  - The report is actually for the whole project and we currently are at the middle of the semester, but we discussed that
    - We can fill out the rest of the report that currently are not done with one or more sentences, to clear our heads and see the overall picture better.

## Action Items 

| # | Details | Assignee(s) | Due | Issue |
|:-:|:--------|:-----------:|:---:|-- |
| 13 | Keyword search improvement with dependency parsing |  | 10/04 @ [23.59] |[#ISSUE 13](https://github.com/ersoykadir/Requirement-Traceability-Analysis/issues/13)|
| 14 | Midterm report |  | DD/MM @ [Time] |#link|
|  | Meeting with Yusuf Erdem Nacar, neo4j introduction |  | DD/MM @ [Time] |#link|
