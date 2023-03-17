## Introduction

We have decided to check open source projects to find artifacts which can be related to requirements or their lifecycle, such as PRs, issues, design documents. Additionally, various similarity APIs have been tested on some of those artifacts to see the linkage they might have. 

### Findings

Observation on repos:

Most do not have requirements documents or specifications, although some have noticeable artifacts to set the objectives and functions to implement.

- The most significant software artifact that has requirements in it is the [design documents of Flutter](https://docs.flutter.dev/resources/design-docs). The documents have a specific document template and the features are explained in them, which acts as requirements specifications. 

<p align="center">
<img src="https://user-images.githubusercontent.com/64018144/224720212-9b02db04-704c-402c-ba84-bd0a6f66a9c0.png" width="35%" height="25%">
</img>
</p>

   As the example above shows, the title and the "WHAT PROBLEM IS THIS SOLVING" section could be linked to issues to trace 
   the development process.

<p align="center">
<img src="https://user-images.githubusercontent.com/64018144/224720534-9eaeb311-6816-4945-8b95-1cd9dc1a20c2.png" width="75%" height="75%">
</img>
</p>


   _Here are the first two issues from [Flutter Repo](https://github.com/flutter/flutter/issues?q=is%3Aissue+is%3Aopen) with the most similar results on [NLP Cloud Semantic Similarity Engine](https://nlpcloud.com/home/playground/semantic-similarity) with 74.3% and 79.4% respectively_.

- Here is another example of [LyricsKing App Screenshots](https://github.com/SKempin/Lyrics-King-React-Native/tree/master/_github/screenshots), which are basically design images for implementation. Although they would require image classification to detect text and then run a similarity search on them. 

- On the other hand, [Bounswe](https://github.com/bounswe) repository has many projects which include requirements and glossary section, which creates an environment to run severe similarity techniques on requirements and issues, pull requests, commit messages.

None of them had wiki pages like we did on our SWE class. Popular ones had lots of issues, constituted by bug reports and enhancements.
- Pull requests have nice explanations, might be helpful. Might allow tracing between issues and source-code.
- Projects usually have no requirements documented or they don’t have them open to public.
    - A good [discussion](https://softwareengineering.stackexchange.com/questions/421257/where-can-i-find-requirements-specification-for-open-source-software) on this issue
- PRs have good textual content, on what they accomplish. They usually have mentions on related issues, but this is done manually, a contribution by listing related issues(duplicate i.e. already fulfilled by current pr etc) or bug reports might be helpful.
- Issues types observed on open-source projects:
  - Enhancement, improvement
  - Bug reports
    - A mention that I found valuable on the discussion I shared above,
    - > "There are people who test and use the software, and submit bug reports (issues). Fixing them becomes the requirement for the project of, well, fixing them. Sometimes a change is done to address multiple bugs, in essence collecting those issues as requirements for a single project."
    - An idea that comes to mind is that allowing PRs to get recommendations on which bug reports they resolve might be helpful.

### Some options other than requirements.
A comment on this [discussion](https://softwareengineering.stackexchange.com/questions/421257/where-can-i-find-requirements-specification-for-open-source-software) seemed very helpful to me.

> The issues, in the issue tracker - be them bug reports or proposals for new features - are requests for change. They bring new requirements (or remind of old ones in the case of regressions). To implement those changes, we do projects (with design, and testings, programming, etc).
> 

> **Each one of those projects has requirements.**
> 
- **Bug Reports**.
    - There are people who test and use the software, and submit bug reports (issues). Fixing them becomes the requirement for the project of, well, fixing them. Sometimes a change is done to address multiple bugs, in essence collecting those issues as requirements for a single project.
- **Road-maps**.
    - It is common that a lead programmer will have a road-map of features to add. The core developers will work towards the what is laid out in road-map. Thus, the road-map are requirements.
- **Proposals**
    - You will also find the issue system co-opted for feature requests. In fact, the practice of writing proposals for change as issues is becoming widespread. These proposals are usually more detailed than a road-map. You can consider them RFC documents.
- **Pull requests**.
- **Milestones**.
    - Furthermore, you will find milestones. Usually corresponding to major releases. For a milestone a set of issues (bugs to fix, or features to add) is selected. You may consider all those as requirements for the next release.
- **Tests**.
    - For some folks following TDD, the tests are the requirements. Even for those of us who don't follow TDD, having the code pass all tests is often a requirement for a new release. Thus, those are requirements expressed in the very formal language of actually executable code.

### Tools

We had discussed some tools that might be helpful to us on nlp and info retrieval techniques
. I have taken a look at them.
- WordNet, looked more like a dictionary. 
- NLTK, has a python library option. Looks like there is a lot of tools for nlp, can be looked if needed. Couldn't find anything when directly searched for semantic similarity.
- WikiData,
- Spacy
  - Has various features. Allows training on custom data, allows custom pipelines.
  - Word vectors and similarities:
   
    - Similarity is determined by comparing **word vectors** or “word embeddings”, multi-dimensional meaning representations of a word.
    - Problem is to compare sentences spacy takes **average** of the token vectors. means that the vector of multiple tokens is **insensitive to the order** of the words.
      - Two documents expressing the same meaning with dissimilar wording will return a lower similarity score than two documents that happen to contain the same words while expressing different meanings.
    - Tested with a couple of requirements from BounSWE, wasn’t looking very sharp, probably due to explanation above.
    - ![image](https://user-images.githubusercontent.com/49765256/224580174-fb3a51ed-d3b5-4bcf-9da6-4f5e721f3101.png)
    - ![image](https://user-images.githubusercontent.com/49765256/224580607-ba1ed3b0-d47c-441b-b028-94c9be0f2717.png)
    - It is suggested that **sense2vec** and **prodigy** libraries can improve the accuracy of similarity.

- NLPCloud
  - For semantic similarity on sentences, they use PyTorch and Sentence Transformers. For a first look it seems to work better than spacy.
  - I have tried out the API with an issue and couple of requirements in BounSWE
    - It has pretty much sensible results. The problem is free API has 3 request/min.
    - Sentence Transformers can be directly used to avoid this.
    - ![image](https://user-images.githubusercontent.com/49765256/224580748-03bc2eff-7f3f-48b6-b2bf-f69ea267f6aa.png)
    - ![image](https://user-images.githubusercontent.com/49765256/224580764-6cf9a8c7-9773-410b-afcb-4156648b4a1f.png)
### Datasets
A [dataset](https://dataverse.harvard.edu/dataset.xhtml?persistentId=doi:10.7910/DVN/PDDZ4Q) that I have seen used in the evaluation phase of papers we reviewed. Documented and saved for future use. 