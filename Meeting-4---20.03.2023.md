# Meeting 4

## Details
 
 **Date:**
20/03/2023

 **Location:** 
  Boun BM

 **Duration:** 14.00 - 15.00

## Agenda
1. Evaluation of Bounswe Projects 

## Discussion 
- We have gone over our findings on analyzing Bounswe repos from traceability perspective.
  - Most of the things discussed can be found on this [wiki page](https://github.com/ersoykadir/Requirement-Traceability-Analysis/wiki/Evaluations-of-Bounswe-Projects). 
- We think that providing a graph of traces would help on analyzing the repo.
- We expect graph to show:
  - Traces between software artifacts(requirements, issues, PRs, code), each artifact as a node on the graph
  - Some property on each node like, 
    - Requirements - Vagueness, number of connected nodes 
    - Issue - title, description, open/closed, number of comments()
    - PR - title, description, merged or not
    - Commit - commit message, code changed in that commit
    - The properties can be extended later
  - Links between nodes with different types,
    - Similarity link
    - Dependency link
    - Implemented by link

- We expect graph to reveal:
  - Lifetime of a requirement
  - Relation of software artifacts with each other, ones on the same level like req-req or different level like req to issue
    - Like a req having lots of issues connected, revealing a complex requirement or a bad requirement
    - Duplicate requirements, pointing to same issues
  - Completeness of the project requirements
  - Info like problematic parts of the project from the topology of the graphs, with comparison of graphs as well
  - Do better requirements have different trace than problematic ones
  - Information from connectedness of the graph 
    - A fully disconnected cluster of nodes, like issues that does not point to any requirements

- A hot topic discussed was "How can we detect how long it takes to implement an issue?"
  - Issue open-close times said to be not an indicative of this, we think the time taken for an issue does not reflect the time to implement.
    - Still opening time of an issue and ttl can be valuable information. Maybe overall time of issues can be acquired and outliers can be pointed out.
  - Maybe commit times can be used to detect that?
- Another topic was to showing the trace graph in an history fashion
  - Different trace graphs on different times, revealing the progress and changes
- A real-time helper for issue-writing, providing suggestions on related requirements and related issues is discussed
  - For now, this is not the main focus of our project. Maybe later on it can be reviewed.
- An extra meeting has conducted with a fellow researcher, Binnur Görer.
  - Binnur had a research on requirement elicitation training. We talked about our project and she presented hers.
  - Through the exchange of ideas, one point stand out the most, 
    - What is the ground truth for our project, how do we evaluate our results, like on graph creation, how do we know if we acquired a proper one? 
    - Maybe this should be discussed on the next meeting.

## Action Items 

| # | Details | Assignee(s) | Due | Issue |
|:-:|:--------|:-----------:|:---:|-- |
| 1 | Evaluation of Bounswe Repos - Traceability Graph | Kadir Ersoy, Ecenur Sezer | 26/03 @ [23.59] | [Issue #10](https://github.com/ersoykadir/Requirement-Traceability-Analysis/issues/10)|
