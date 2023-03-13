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