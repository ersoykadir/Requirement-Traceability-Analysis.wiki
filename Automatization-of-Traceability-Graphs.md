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


---------

Out of these 6, 4 libraries are a candidate for keyword extraction. To see the difference between them, the entire requirement specification document of [BUcademy](https://github.com/bounswe/bounswe2022group3/wiki/Requirements) has been tested with each of them. Down below the results are accessible. The first observation shows that YAKE has significant findings on general of the requirement NL texts.



[Extraction_rake.txt](https://github.com/ersoykadir/Requirement-Traceability-Analysis/files/11122773/Extraction_rake.txt)

[Extraction_spacy.txt](https://github.com/ersoykadir/Requirement-Traceability-Analysis/files/11122776/Extraction_spacy.txt)

[Extraction_spacy_tagged.txt](https://github.com/ersoykadir/Requirement-Traceability-Analysis/files/11122777/Extraction_spacy_tagged.txt)

[Extraction_yake.txt](https://github.com/ersoykadir/Requirement-Traceability-Analysis/files/11122779/Extraction_yake.txt)

 
