# Introduction
As Fred Brooks once said: “The hardest single part of building a software system is deciding precisely what to build.” 
Based on this idea, there are many types of research made on analyzing the requirements and their quality, the best way of elicitating with stakeholders or determining their quality to prevent issues that may arise in later stages of development due to misunderstanding. For our project, we have consulted some of the research which shares a similar topic with ours.

## Similar Researchs

### [Analyzing Quality of Software Requirements; A Comparison Study on NLP Tools](https://ieeexplore.ieee.org/document/8895182) 
_Afrah Naeem - Zeeshan Aslam - Munam Ali Shah_, ICAC - 2019

Initially, this study compares the features, functionalities, and quality indicators that each of five existing tools—QVscribe, QuOD, Innoslate, RAT, and RQA—addresses. In order to assess the quality of each requirement and specification document, they also suggest a brand-new instrument called the Requirement Assessment Tool (RAT).

While the majority of the tools in the article check for grammatical errors, some are just capable of processing NL. But, because it is ambiguous and unclear, natural language carries a significant danger of being misconstrued. Uncertainty in the standards that allows for numerous interpretations is one of the biggest risks.

To overcome this difficulty, the proposed tool in this article, RAT, follow standard ISO/IEEE 29148 and for software requirement spesification document revised IEEE STD 830-1998. The tool highlights the weak parts and mentions their impact on quality of document as well as giving recommendations to requirement engineer.

The quality standarts of the requirements proposed by the article is as follows,
1. Imperatives are words and phrases that command something must be done. Each requirement which have one “shall” is considered as functional requirement. Having more than one imperative in single requirement indicates possibility of multiple requirements.
2. A proper requirement does not use vague words or phrases. Adequate, appropriate, bad, as small, consistent with, easy, enough.
3. A proper requirement avoids excessive use of continuances (more than two). 
4. A proper requirement uses directives to increase understanding and clarify of context. for example, figure, table, note, e.g., i.e. 
5. A proper requirement does not use option words or phrases. Can, may, optionally, should. 

The findings show that no tool currently in use is clearly superior than another in terms of all feature characteristics. RAT outperforms the competition in every category of quality indicators. RQA only provides reliable findings for negatives, though. Because of this, they suggest the next generation NLP RE tool (RAT), which combines some new capabilities with all the finest ones of the present tools. Future work will also involve re-creating this study with more tools and more data for evaluation, as well as generating more satisfactory tools that not just look for syntax errors but also semantic ones.

### [Software Requirement Analysis: Research Challenges and Technical Approaches](https://ieeexplore.ieee.org/document/8355322)

 _Senay Tuna Demirel  - Resul Das_, ISDFS - 2018

The first goal of this study is to comprehend the problems and difficulties in software requirement analysis. Second, they attempt to comprehend the various techniques for requirement management in various SDLC methodologies throughout the paper and look at the standards to better grasp what must be done for successful requirement management.

High-level needs are honed and broken down into technical requirements throughout the requirements planning stage. Requirements are committed and mapped into the product requirements that will be used in the design phase by creating a traceability matrix. During these phases, there have been some challenges faced, regardless of which SDLC model you reference, namely waterfall or agile as given examples in the article. 
The article headlines these challenges as:
* Ambiguous Requirements
* Requirement Definitions 
* Requirement Prioritization
* Project Management 
* Requirements Verification and Validation 
* Technical Solution
* Requirement Changes - There may be changes in existing requirements as project evolve or new requirements may arise. **Each requirement change should be tracked with proper tools/methods in order to make a risk and affect analysis first and then to decide to handle the change or not.** Otherwise, it is impossible to track the changes and control with a plan within the project cycle. Requirement change management has a strong relationship with baselining. 
* Traceability - Traceability is one of the main parts of requirement management, which refers ability to describe and follow the life of a requirement and its relations with other items in both ways (forwards and backward). **It should be implemented so that, whenever any requirement is changed, all parent and child requirements, software components, and test cases impacted by the change are identified.**

The study continues with requirements engineering plans as a response to these problems. The two primary activities covered by requirement engineering are requirement development and management. The actions of research, analysis, specification, documentation, verification, and validation of the requirements are the main emphasis of development. Requirement management, on the other hand, deals with the traceability, management, and administration of requirements.

Requirement development is primarily carried out at the beginning of the development cycle and is resistant to changes throughout the project lifespan in classic SDLC models, such as the waterfall. Requirement change is more accepted and requirement management is more crucial in more recent models, such as agile, to make sure that changes are effectively managed. in order to standardize various methodologies, there are quality models like CMMI that can be used as a reference. CMMI is a model and strategy that aids in risk reduction and quality improvement; it is not a process. The two PAs (process areas) of requirement formulation and requirement management are included in the CMMI.

Main objectives of Manage Requirements Phase is states as below:

* Obtain an Understanding of Requirements 
* Obtain Commitment to Requirements 
* Manage Requirements Changes 
* Maintain Bidirectional Traceability of Requirements 
* Identify Inconsistencies Between Project Work and Requirements

Main objectives of Develop Customer Requirements are the headlines:

* Develop Customer Requirements - "Stakeholder needs, expectations, constraints, and interlaces are collected and translated into customer requirements." 
* Elicit Needs 
* Transform Stakeholder Needs into Customer Requirements 
* Develop Product Requirements - "Customer requirements are relined and elaborated to develop product and product component requirements." 
* Establish Product and Product Component Requirements 
* Allocate Product Component Requirements 
* Identify Interface Requirements 
* Analyze and Validate Requirements 
* Establish Operational Concepts and Scenarios 
* Establish a Definition of Required Functionality and Quality Attributes 
* Analyze Requirements to Achieve Balance 
* Validate Requirements

For this two process areas, CMMI specifies ‘what' needs to be done but does not specify ‘how to' do it. Therefore, it is applicable regardless of the SDLC model that you use. Moreover, it tries to ensure that proper REQM/RD can save on development costs if they are managed properly.

### [Requirements Analysis Tool: A Tool for Automatically Analyzing Software Requirements Documents](https://link.springer.com/chapter/10.1007/978-3-540-88564-1_48)

*Kunal Verma - Alex Kass,* The Semantic Web - ISWC 2008

This study presents a tool for analyzing requirements both syntactically and semantically, called RAT. While there are existing tools for requirements analysis, they have not achieved high level of adoption. Fundamentally, the existing tools have the problem of requiring users to write requirements in formal notation or they allow natural language but limited in the kinds of analysis they can perform.

RAT overcomes those problems by using standardized syntaxes, while allowing natural language. It also uses user-defined glossaries, helpful for both syntactic and semantic analysis. Glossaries capture the information about the phrases defined in syntaxes like \<agent\> and \<modal word\> and can be extended by users. They essentially contain information such as the class, super-class and description of the phrase. Examples for  both syntaxes and glossaries can be seen below.

- StandardRequirement: \<agent\> \<modal word\> \<action\> \<rest\>

Syntactic analysis done by using a deterministic finite automata to parse the requirements w.r.t. syntax rules and user-defined glossaries. To be more clear, for the “StandardRequirement" syntax above, a requirement like, `The system shall generate profit reports.` is cross checked with agent glossary, to find out if `The system` is an agent. Phrases that frequently result in ambiguous requirements are also checked here using problem phrase glossary. This syntactic analysis process results in extracting structured content from requirements document.

For semantic analysis, RAT creates a semantic graph for all requirements in the document based on the extracted content and glossaries. The steps for creating the semantic graph are,

1. Load the core requirements ontology in the Semantic Engine. The core requirements ontology is basic requirements ontology with different types of requirements formats (standard, business rule and conditional) and the information that each of them contain.
2. Using the agent and action glossaries to create the agent and action classes and instances of agents and actions.
3. Using the requirement relationship glossary to create requirements classification classes and their relationships.
4. Using the extracted structured content to create instances of requirements.

Having the semantic graph, information about agents, actions, requirements and the relations between them are represented as an OWL ontology. Using the ontology, RAT allows users to query the requirements for checking dependencies.

### [QuARS A NLP Tool for Requirements Analysis](https://www.semanticscholar.org/paper/QuARS%3A-A-NLP-Tool-for-Requirements-Analysis-Gnesi-Trentanni/e07583d8e66451d07a384df534e3e7b91ea0dad2)

_Stefania Gnesi and Gianluca Trentanni_ - REFSQ Workshops 2019

This paper presents QuARS (Quality Analyzer for Requirements Specifications), a tool to perform analysis of Natural Language (NL) requirements in a systematic and automatic way by means of natural language processing techniques with a focus on ambiguity detection. Helpful for automatically detecting potential linguistic defects.

The approach provided by QuARS is mainly focused on lexical and syntactic quality aspects. It essentially aims to identify the sentences containing defects according to the quality model looking at: 

1. Unambiguity: the capability of each requirement to have a unique interpretation.
2. Clarity: the capability of each requirement to uniquely identify its object or subject.
3. Understandability: the capability of each requirement to be fully understood when used for developing software and the capability of the Requirement Specification Document to be fully understood when read by the user.

Paper splits defect identification into lexical and syntactical analysis. Defects found by identifying candidate defective words that are in the corresponding set of dictionaries. The dictionaries are editable and extendible. 

Lexical analysis capture checks for optionality, subjectivity, vagueness, weakness defects.

- **Optionality :** Requirement contains an optional part i.e. possibly, eventually, in case, if possible, if
appropriate, if needed, . . . .
- **Subjectivity :** Requirement expresses personal opinions or feelings, i.e. similar, similarly, having
in mind, take into account, as [adjective] as possible,. . . .
- **Vagueness :** Requirement contains words having a no uniquely quantifiable meaning i.e. adequate, bad, clear, close, easy, far, fast, good, in front, near,
recent, significant, slow, strong, suitable, useful, . . . .
- **Weakness :** Sentence contains a ”weak” verb. A verb that makes the sentence not imperative is considered weak (i.e. can, could, may, . . . ).

Syntactical analysis” capturing implicity, multiplicity and under-specification defects.

- **Implicity :** Requirement does not specify the subject or object by means of its specific name but uses a pronoun or other indirect reference i.e. Demonstrative adjectives (this, these, that, those) or Pronouns (it, they...) etc.
- **Multiplicity** : the occurrence of multiplicity-revealing terms: and/or, or, ... is considered a multiplicity indicator, as well as the presence of itemized lists.
- **Under-specification** : Requirement contains a word identifying a class of objects without a modifier specifying an instance of this class. (flow instead of data flow, control flow, access instead of write access, remote access, authorized access, testing instead of functional testing, structural testing, unit
testing, etc. )

When analysis performed, a log file is created. It contains Coleman-Liau Formula readability metric and defect rate (i.e. the number of defective sentences / the total number of sentences).

Paper ends with feedbacks from the experiments that QuARS is used on:
- **Effectiveness of the tool in finding defects:** The number of defects found in the NL requirement document depends more on the experience and skill of the requirements engineer than on the company maturity.
- **Frequency and typology of false positives**: The rate of false positives respect to actual defects has been rarely over 10%.
- The effort required to perform the analysis of a requirements document is relatively low.