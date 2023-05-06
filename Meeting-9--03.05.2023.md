# Meeting 9

## Details
 
 **Date:**
03/05/2023

 **Location:** 
  Boun BM

 **Duration:** 13.15 - 14.00

## Agenda
1. Neo4j trace links.
2. New keyword extraction features.
4. Word vectors.
5. User Interface design.
6. Newly additions to literature survey.
   
## Discussion
- Traces look hard to comprehend, lots of trace edges and not organized
  - Can be improved with showing traces w.r.t time
    - Issues created earlier can be shown closer to requirement etc.
  - Can be improved with hierarchical artifacts
    - Showing traces from requirements to issues first, then issues to PRs etc
- Issue to PR trace finding
  - We have Req → everything, adding issue->pr might be valuable
- improve dependency parsing with conjunction links
- what is recall and precision
  - We need a ground truth, traces found by human analyst to check our tool against
    - Select a subset of requirements
    - find their traces to set up a ground truth
    - compare with findings from our tool
- Always think what our tool aims
  - what our traces can provide to user
    - Completion of a requirement
      - What it took to implement a requirement, why it took that many issues and PRS
        - Has more than one job described
        - Too vague or complicated
        - Very essential requirement
    - Implementation that has no relation to requirements
      - There might be a need for new requirement,
    - Status of the project, what has been done on what topic, overworked or not enough work has done per requirement
    - What else?
  - Visual dependencies:
    - incorporate time to traces
    - Hierarchical visuals
  - metrics
    - how many issue related to a req
    - which issues have no req relation
    - Bring issues that has no req trace
## Action Items 

| # | Details | Assignee(s) | Due | Issue |
|:-:|:---------:|:-----------:|:---:|-- |

