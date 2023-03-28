## Introduction

The Bounswe projects [Learnify](https://github.com/bounswe/bounswe2022group2) and [BUcademy](https://github.com/bounswe/bounswe2022group3) have been analyzed and the linkages between requirements and the software artifacts have been documented. On this page, one can observe the traceability graph samples showing similarity linkages between software artifacts.

### [BUcademy](https://github.com/bounswe/bounswe2022group3)
 [Here](https://lucid.app/lucidchart/02f159f9-4d5c-4c94-a544-c4f2dfe4d904/edit?viewport_loc=-904%2C-1785%2C4854%2C2336%2C0_0&invitationId=inv_303b079d-431a-489b-8785-69b197e0f77a) is the link for Lucidchart UML diagram.

* The requirements have a hexagon shape. The most significant keywords for search have a different color. Requirements may have <similar> links based on their common artifacts. The thickness of the link shows the strength of the similarity. The notes of requirements show how many artifacts are linked to show their complexity.

* The issues have a rectangular shape. 
* The comments have a circle shape.
* The issues and comments have <discussed> links, which shows the comment was under the discussion of the issue.

* The PRs have an oval shape.
* The commits have a rhombus shape.
* The PRs and commits have <implements> link, which shows the commit was proposed with the PR.

* The dotted links show the keyword match.
* The dotted outlines in commits mean the keyword match is at the source code.

* Not merged PRs are outlined in red. Merged PRs have a black outline. 
* Not completed issues are outlined in red. Closed issues have a black outline.



![image](https://user-images.githubusercontent.com/64018144/227779846-c187229a-67a7-4896-8b19-e1bff06c6d7c.png)


#### Notes

 Scaleability might be a problem. There are many issues, PRs, commits and requirements and the graph will be hard to follow.

 Keyword search is leading to some artifacts having similarity links. Do you think this is good or bad?

 
### [Learnify](https://github.com/bounswe/bounswe2022group2)

 [Here](https://lucid.app/lucidchart/411bc836-042a-4d97-aa69-476bd3d4381a/edit?viewport_loc=-1264%2C-1355%2C13661%2C6174%2C0_0&invitationId=inv_083633ff-2075-42f7-bead-4bc926bdf08e) is the link for Lucidchart UML diagram.

![Requirement Tracing Chart](https://user-images.githubusercontent.com/49765256/228355862-a4595e78-7f49-40a3-8473-e04e4809f1c0.png)

#### Notes

- How will documentation issues and milestone issues be handled?
  - Is it a problem if they connect to too many requirements?
    - Discussed as not, connecting to many requirements also provides an information.
- For the artifacts in the graph, I tend to unsee the requirements and milestones related documentation issues.
- We can use help of nlp tools in our search
    - We can get rid of buzz words like “users, shall, have“ and pick verb and object etc.
- For the first time, my strategy is:
    - search with a keyword
        - github seems to search on title, description and comments
        - on multiple words, it searches issues containing both of them, order is unimportant
    - Connect all issues with searched keyword matching
- Similarity coeff must be a property of the links,
    - We can show weak links so that the need for new or edited requirements will shown
