# Introduction
As Fred Brooks once said: “The hardest single part of building a software system is deciding precisely what to build.” 
Based on this idea, there are many types of research made on analyzing the requirements and their quality, the best way of elicitating with stakeholders or determining their quality to prevent issues that may arise in later stages of development due to misunderstanding. For our project, we have consulted some of the research which shares a similar topic with ours.

## Similar Researchs

### [Analyzing Quality of Software Requirements; A Comparison Study on NLP Tools](https://ieeexplore.ieee.org/document/8895182) 

Initially, this study compares the features, functionalities, and quality indicators that each of five existing tools—QVscribe, QuOD, Innoslate, RAT, and RQA—addresses. In order to assess the quality of each requirement and specification document, they also suggest a brand-new instrument called the Requirement Assessment Tool (RAT).

While the majority of the tools in the article check for grammatical errors, some are just capable of processing NL. But, because it is ambiguous and unclear, natural language carries a significant danger of being misconstrued. Uncertainty in the standards that allows for numerous interpretations is one of the biggest risks.

### [Software Requirement Analysis: Research Challenges and Technical Approaches](https://ieeexplore.ieee.org/document/8355322)

To overcome this difficulty, the proposed tool in this article, RAT, follow standard ISO/IEEE 29148 and for software requirement spesification document revised IEEE STD 830-1998. The tool highlights the weak parts and mentions their impact on quality of document as well as giving recommendations to requirement engineer.

The quality standarts of the requirements proposed by the article is as follows,
1. Imperatives are words and phrases that command something must be done. Each requirement which have one “shall” is considered as functional requirement. Having more than one imperative in single requirement indicates possibility of multiple requirements.
2. A proper requirement does not use vague words or phrases. Adequate, appropriate, bad, as small, consistent with, easy, enough.
3. A proper requirement avoids excessive use of continuances (more than two). 
4. A proper requirement uses directives to increase understanding and clarify of context. for example, figure, table, note, e.g., i.e. 
5. A proper requirement does not use option words or phrases. Can, may, optionally, should. 

The findings show that no tool currently in use is clearly superior than another in terms of all feature characteristics. RAT outperforms the competition in every category of quality indicators. RQA only provides reliable findings for negatives, though. Because of this, they suggest the next generation NLP RE tool (RAT), which combines some new capabilities with all the finest ones of the present tools. Future work will also involve re-creating this study with more tools and more data for evaluation, as well as generating more satisfactory tools that not just look for syntax errors but also semantic ones.
