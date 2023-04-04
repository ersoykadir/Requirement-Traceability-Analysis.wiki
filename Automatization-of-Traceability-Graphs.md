## Introduction

The traceability graphs of requirements and software artifacts are implemented manually in [this page](). The next step is to obtain an automated structure that will construct the graphs. For this purpose, there are several steps:

* Keyword extraction from the requirement specification.
* Creating data structures for nodes and links in the graph.
* Visualisation of the graph.

### Keyword Extraction

For this purpose, 6 different libraries and 1 external API were tested. The results go as below.

1) [API Layer](https://apilayer.com/marketplace/keyword-api)

This API has successful extraction on only simpler sentences such as "Users shall have a bio". With more complex sentences the API could not present useful results. Besides, there is a 300 request/month limit for free usage. 

2) [Spacy](https://spacy.io/)

There is a grouping of the words such as "Noun" and "verb", which may be useful for selection. Moreover, verbs are extracted with their general form. 
![image](https://user-images.githubusercontent.com/64018144/229145207-cce6235b-e826-4686-843b-85e36e9c0dcf.png)

It is also possible to create a keyword extraction algorithm with spacy, but it only extracts words, not phrases.
![image](https://user-images.githubusercontent.com/64018144/229145463-4d35af99-fe70-49e2-b34d-2527b173e116.png)

3) [RAKE Nltk](https://pypi.org/project/rake-nltk/)

RAKE has given useful phrases when stopwords are added to the library. In this way, significant word groups were extracted.

![image](https://user-images.githubusercontent.com/64018144/229145744-769801f8-08f8-4e6b-9df4-84e1ef115e3d.png)

4) [YAKE](https://liaad.github.io/yake/)
 The results of YAKE with the stopwords list are pretty accurate. Additionally, it is possible to display the "significance score" of words.

![image](https://user-images.githubusercontent.com/64018144/229145924-7154490a-d708-4dd1-8ba5-79e7395333b9.png)


5) [Summa](https://summanlp.github.io/textrank/) and [MonkeyLearn](https://monkeylearn.com/keyword-extractor-online/)
While the summa is not flexible for pipelines, MonkeyLearn is not affordable, even though it has useful results.



Out of these 6, 4 libraries are a candidate for keyword extraction. To see the difference between them, the entire requirement specification document of [BUcademy](https://github.com/bounswe/bounswe2022group3/wiki/Requirements) has been tested with each of them. Down below the results are accessible. The first observation shows that YAKE has significant findings on general of the requirement NL texts.

[Extraction_rake.txt](https://github.com/ersoykadir/Requirement-Traceability-Analysis/files/11122773/Extraction_rake.txt)

[Extraction_spacy.txt](https://github.com/ersoykadir/Requirement-Traceability-Analysis/files/11122776/Extraction_spacy.txt)

[Extraction_spacy_tagged.txt](https://github.com/ersoykadir/Requirement-Traceability-Analysis/files/11122777/Extraction_spacy_tagged.txt)

[Extraction_yake.txt](https://github.com/ersoykadir/Requirement-Traceability-Analysis/files/11122779/Extraction_yake.txt)

---------

### Graph and Nodes

To be able to build a graph from the software artifacts, having software artifacts as nodes and traces as edges, we need to,
- Acquire raw data of software artifacts,
- Parse them into node structures,
- Build links between artifact nodes

#### Acquiring data

Since we are working with bounswe repos, all necessary data are available on github. 
- Requirements were recorded on github wiki pages and taken manually. 
- Issues, pull requests and commits are also stored in github since the project development and management were handled with github and obtained from github API.

Because of the ease of use, we have utilized github graphQL API instead of classic REST API. Especially graphQL letting us to define which fields to get from the API in a structured fashion is very useful in our case.

Current data fields used:
- Issue: \<url\> \<title\> \<number\> \<body\> \<createdAt\> \<closedAt\> \<state\> \<milestone\> \<comments\>
- Pull Request: \<url\> \<title\> \<number\> \<body\> \<createdAt\> \<closedAt\> \<state\> \<milestone\> \<comments\> \<commits\>
- Commit: \<oid\> \<message\> \<url\> \<committedDate\>

#### Parsing data

With the use of graphQL, parsing becomes just reading the structured data and creating necessary nodes. We have a parent node class that has `id`, `text` and `traces` fields. Other than that, each child class(issue, pr, commit and requirement) have pretty much the same structure to their graphQL queries. Text field is used for gathering all text related content for a node in a single field, to simply be able to search among nodes easily. For example, title, body and comments of issues are concatenated and stored under the text field.

#### Building trace links

We have combined keyword extractor and parsing results.

After parsing, we created node objects with id and text fields. So we used keyword extractor on text field of requirement nodes. After acquiring a list of keywords for the requirement, we searched each on the existing issues using regex, saving the issue nodes that have matching keywords to a set.

At first, we just merged the sets of found issue nodes for each keyword, resulting in the related issues for a requirement.
- But this seems to have a lot of noise!

We aimed to decrease the noise by the candidate multiple keyword check system, described before. We chose the threshold for the length of matched issues list as 10. We decided to prune the keywords that have more than 10 matching issues. The pruning is done by traversing the matching issues and removing the issues that match only that frequent keyword.
- This did provided an improvement on the noise problem.

Still some of the requirements that have weird keywords extracted get problematic matchings. Keyword extraction being successful seems very critical. We tried increasing the depth of pruning on keywords that have matches more than 20 by forcing those issues to have at least 2 other keywords existing.
- Still noisy.

#### Results
For now, we produce a textual results for trace links.
First line consists of the `requirement number` and `requirement itself`.
Next line, the **dictionary** of **extracted keywords** and the **number of issues that are matched** with them.
The rest of the lines are the issues that are matched with this requirement, containing `issue number` and `issue title`
![image](https://user-images.githubusercontent.com/49765256/229908595-153b26a9-edc9-4455-a275-3453bc7b6436.png)

Results of first trials can be seen in repo under [trace results](https://github.com/ersoykadir/Requirement-Traceability-Analysis/tree/main/traceResults/week6).
