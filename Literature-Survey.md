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


### [An analysis of the requirements traceability problem](https://ieeexplore.ieee.org/stamp/stamp.jsp?tp=&arnumber=292398)
_O.C.Z. Gotel and C.W. Finkelstein_ - Proceedings of IEEE International Conference on Requirements Engineering, 1994

**Techniques for RT**
Numerous techniques have been used for providing RT, including: cross referencing schemes,  keyphrase dependencies, templates,RT matrices, matrix sequences, hypertext, integration documents, and constraint networks. 

**Research Methods** 
Literature and Tool Reviews and surveys with different experience focus groups.

**Tools:** Special-purpose tools support dedicated activities related to RE and some achieve restricted RT. For example: the KJ-editor provides traceability between ideas and requirements. Support is implicit in tool use, by automation of any mundane tasks needed to provide RT, and guidance is limited.

**Modals:** Requirements Statement Language, process entity-relationship models, the Planning and Design Methodology.

**Workbenches:** Automated Requirements Traceability System  and the Requirements Traceability and Management System

**Why still RT problem exists?** 
Following investigations with practitioners, we have found that the RT problem is not perceived to be uniform, and attribute its persistence to diverse definitions and a number of fundamental conflicts.

**Most general definition of RT** 
"Requirement traceability refers to the ability to describe and follow the life of a requirement, in both a forwards and backwards direction (i.e., from its origins. through its development and specification to its subsequent deployment and use, and through all periods of on-going refinement and iteration in any of these phases.”

**Why Pre-RS is a quite important issue?** 
 This requires visibility of the subtle interrelationships that exist between requirements early on. Pre-RS traceability was also required to: Yield improvements in quality, as previously closed issues (even decisions about how to conduct the RE exercise itself), could be made explicit, possible to re-open, and possible to re-work. Provide more economic leverage, as to use and maintain an RS in practice, it is often necessary to reconstruct an understanding of how it was produced, which is currently error-prone and costly.
**How to obtain Pre-RS information?** - With additional computer metaphors, so that more RE activities can be carried out on-line, more of this information could be produced as a by-product of main activities. Advances here can be informed through the use of ethnography, or ethnomethodology, to study and describe the details of requirements production, use, and manipulation.

In conclusion, to achieve any order of magnitude improvement with the RT problem, there is a need to re-focus research efforts on pre-RS traceability. Of particular concern is the intrinsic need for the on-going ability to rapidly locate and access those involved in specifying and refining requirements, to facilitate their informal communication. Continuous and explicit modelling of the social infrastructure in which requirements are produced, specified, maintained, and used (reflecting all changes), is fundamental to this re-orientation

_Evaluation by reader - Although the conclusion is clear, the research methodology is explained complicated, hard to follow._ 

### [Implementing Requirements Traceability: A Case Study](https://0-ieeexplore-ieee-org.seyhan.library.boun.edu.tr/document/512549)
_B. Ramesh, T. Powers, C. Stubbs, M. Edwards_ - Proceedings of 1995 IEEE International Symposium on Requirements Engineering, 1995

**Different approaches of different actors to RT** 

To the customer, traceability could mean being able to certain that the system requirements are satisfied. The maintenance engineer's primary concern with traceability may be how a change in a requirement will affect a system, what modules are directly affected and what other modules will experience residual effects.

The WST was chosen as the subject of this case study after an extensive search for an organization that uses traceability, not only to satisfy the standards or project sponsor's requirements, but as an important component of its systems development and management activities.

In this effort, therefore, it is nearly impossible to "trace back from requirements"  to their sources. WST, however, maintains rationale behind requirements, "reengineering" them whenever feasible. Throughout WST, stakeholders create source documents capturing various types of traceability information identified in the figure. These documents include design rationale and requirements rationale through the engineer's notebook and requirements tracing through traceability matrices. Though WST requires the capture of design and requirements rationale, this information is not captured in any predefined format. WST requires documentation on how requirements are defined by stakeholders or modified by change proposal requests. **Further, higher level requirements are iteratively refined to derive lower level requirements.** Requirements that identify system constraints and dictate the system design activity are explicitly identified. Also, traceability information on how the requirements are allocated to the system components is captured.

The WST first identifies the requirements for a proposed system from the customer's project management plan. These requirements are then referred back to the customer to ensure that the interpretation by WST is accurate. With a complete list of validated requirements, management estimates the size and scope of the project. Using heuristics, management determines the projected staffing level required for the project and ultimately, developing a bid for the project. Traceability information relating requirements and these projections are maintained to assess impacts of changes.

The most significant use of traceability throughout this project was observed through the system engineer's "Engineer's Notebook." The data captured is in free text form, which requires a disciplined engineer to ensure effectiveness. The notebook captures the engineer's design rationale explaining why the system was designed the way it was. This information could prove invaluable throughout life cycle maintenance and on the development of similar systems.

It should be noted that the absence of a common and well defined perspective on traceability is a major factor that contributes to the wide variation in the current practices. For instance, in ADIP, the engineer's notebooks that include design rationale information are maintained in a free form text, and the level of detail and the type of information captured vary very widely among engineers. Standardization of the form and content of such information will ensure that the data captured is useful and consistent. ADIP has addressed the issue by defining templates for several reports that are produced as a part of the traceability scheme.

**Need for traceability**

The first step in the re-engineering process was to identify the original requirements of the system. This involved identifying low level requirements resulting from various levels of decisions, such as hardware and interface design decisions. The development team conducted and reviewed trade studies, studied operators manuals, and examined code line by line in an effort to understand the original requirements and design. Ultimately, the staff had to back-hire engineers from the initial project, at a significant cost, to assist in determining the detailed requirements. Had the initial system been developed with traceability, the majority of this time and effort could have been saved. It was estimated that ten employees lost over six months of productive work time, resulting in over 60 lost work months.

WST experience suggests that the costs associated with implementing a comprehensive traceability scheme can be justified in terms of better quality of the product and the systems development and maintenance process with potentially lower life cycle costs.

The system designer plans on using the traceability information captured in the CASE tool to trace proposed requirement changes to the CSU level, thus identifying which modules a change will effect. This will greatly enhance the system maintenance effort by providing an automated means for capturing the system's design rationale and residual changes caused by the change of a requirement. The system designer also plans on using traceability to determine which test plans and documentation are effected by a change so that they could be updated and rewritten. The software designer used traceability as a "fit and function" verification tool. The system requirements, as stated when the system was originally written in Jovial, were verified as still being correct.

In conclusion, WST experience suggests that the costs associated with implementing a comprehensive traceability scheme can be justified in terms of better quality of the product and the systems development and maintenance process with potentially lower life cycle costs.

_The research steps, lessons learned and the experiment company explained very clearly. With narrative writing, it was quite easy to follow the study and what they mean._

### [Issues in the development of a requirements traceability model](https://0-ieeexplore-ieee-org.seyhan.library.boun.edu.tr/document/324849)
_B. Ramesh
, M. Edwards_ - Proceedings of the IEEE International Symposium on Requirements Engineering, 1993

Our goal is to develop a model that represents traceability information at the level of systems design, relating requirements to all system components. Further, such a model should not only discuss the kinds of linkages or relationships that should be maintained, but also the reasoning that can be performed with such information.

**Difference between forward and backward traceability -** forward traceability allows one actually to see where requirements materialize in the finished system. Backwards traceability is provided when a requirement is referenced by a design element. Though one of the most critical uses of traceability is ensuring that a design element satisfies a requirement, the existence of such a link may not answer the question: are the functionalities of the design element required by requirements? To help answer this question, links need to be bidirectional in order to allow requirements to be traced forward from requirements to systems components, and backward, from systems components to requirements.

**Rationale concept -** Traceability linkages to represent rationale would capture the why or reason for design decisions. Tracking relationships among design objects, and understanding how and which of those objects is affected by change, is vital in the maintenance of the system.
Different usages of traceability - The systems designer needs traceability in order to examine the logic behind the system; “Traceability could be very useful for justifying why you did something the way you did it.
“The project manager needs traceability for tracking milestones”
Some accountability information that could be captured using traceability linkages include: design elements designed by, validated by, and modified by development personnel.

In conclusion, the research suggests that a comprehensive model of traceability should include semantic models that can support various stakeholders in systems development activities. Models that capture essential features of the systems development process, such the design rationale are components of a useful traceability scheme. Further, such models should be supported by reasoning mechanisms to support various stakeholders. Development of such models and reasoning mechanisms are the primary goals of our ongoing research.

_Evaluation by the reader: Short but effective, common terminology explained clearly._

### [PRO-ART: enabling requirements pre-traceability](https://0-ieeexplore-ieee-org.seyhan.library.boun.edu.tr/document/491432)
_K. Pohl_ - Proceedings of the Second International Conference on Requirements Engineering, 1996

There exist some approaches and even commercial tools (e.g. RT from Teledyne Brown Engineering, RTM from Marconi Systems Technology, RDD 100 from Ascent Logic Cooperation) which support traceability between requirements (focusing on the trace of hierarchical decompositions) and between the requirements specification and documents produced during later development stages, e.g. design documents. They support the requirements engineer in keeping track of requirements and ensuring that all requirements are properly flowed down to all levels with no requirement lost and none added. Unfortunately, these approaches tend to neglect requirements pre-traceability, i.e. the elicitation of the requirements, their definition and their evolution. Their model includes ways to capture some information during the development to provide pre-traceability.

<img src="https://user-images.githubusercontent.com/64018144/222958333-2cfd2ac5-8d42-4802-8ef0-f447d253fcf7.png" width=30% height=30%>

_Source: [Using RDD to support the system engineering process](https://doi.org/10.1002/j.2334-5837.1992.tb01522.x)_

Towards a framework for requirements pre-traceability we organize our contribution along three questions to which each approach to requirement pre-traceability has to provide explicit (or implicit) answers: 
* What kind of information has to be recorded?
* How to structure the information ?
* How to capture the information ? 

**What kind of information has to be recorded?**

* information along the representation dimension, i.e. the different representation formats used during the process and their relations; 
* information along the specification dimension, i.e. the content of the specification independent of its representation according to some guidelines, standards, or domain models; 
* information along the agreement dimension, i.e. the different viewpoints of the stakeholders, arguments, alternative solutions, and decisions made during the process; 
* relations between these kind of information, i.e. dependencies which exist between the recorded trace objects, e.g. which particular decision caused the creation of a new requirement; 
* the actual process performance, i.e. relating the information to the process steps and the agents (humans/tools) by which it was produced.

**How to structure information?**

* A unique hypertext model for structuring informal representations like natural language descriptions, pictures, tables etc.
* An extended Entity-Relationship model  for modelling the data view of the system;
* A Structured Analysis model which consists of a data flow model (DFD) and a Data Dictionary for modelling the functional view of the system;
* The object model and behavior model for modelling the object-oriented view as well as the behavior of the system.

**How to capture information?**

First, we assume that the information must be recorded during process execution since it is almost impossible to construct the trace after the requirements specification has been established. Second, trace capture must be, as far as possible, automated. On the one hand, the manual recording of trace information would cause an additional workload for the people performing the process and would therefore make traceability costly and labor-intensive. On the other hand, manually recorded traces are often subjective and idealized, i.e. traces are adapted to certain expectations, e.g. to conform to predefined plans. Thus, manually recorded traces often do not reflect reality. However, fully automated trace capture is impossible due to the large amount of informal information used during requirements engineering, e.g. minutes of meetings or interview notes. Structuring and relating this information can only be done by human experts. Nevertheless, the contribution in this section shows that a suitable requirements engineering environment can be made responsible for the majority of the trace capture job and can help the requirements engineer in capturing correct traces.
Thus, the traces which are (almost) automatically captured by the PRO-ART environment consist of (a) the products produced, (b) the dependencies between product parts created by single or nested actions, and (c) the human agent and the tool actions by which the trace was captured, plus other annotations (e.g., relevance of the dependency).

The applicability of these results has been demonstrated by a prototypical process centered requirements engineering environment, called PRO-ART. PRO-ART records the traces in a central process repository, offers interactive and situated methodical advice to the requirements engineer, and supports consistent change integration.

_Evaluation by the reader: The information capture process is highly complicated. The modal explanation clear._

### [A Framework for Requirements Traceability in UML-based Projects](https://citeseerx.ist.psu.edu/documentrepid=rep1&type=pdf&doi=fa6c1d44c576ede34d195d96288feab77fed0a99)

_Patricio Letelier_

The aim of this work is to present a framework for configuring requirements traceability by integrating textual specifications and UML model elements. Our approach can be applied to any software process based on UML and it can be customized according to the specific traceability needs of the project.
1. Traceability links between different types of specifications allow validating that the system functionality covers the stakeholders expectations, that there is not superfluous functionality implemented, and performing impact analysis when requirements change.
1. Contribution structures, that is, the links between stakeholders and specifications allow improving the communication and cooperation among stakeholders, and guaranteeing that the contribution of every individual is considered and registered.
1. Rationale associated to specifications, including alternatives, decisions, assumptions, etc. contribute to improve the understanding and acceptance of the system from the stakeholders, and to improve change management avoiding studying again considerations already excluded. This is possible thanks to making accessible the solutions, their fundaments, and the excluded alternatives.

**Traceability information definition:**

requirements, rationale, allocation of requirements to model and implementation elements, and eventually, test.

**The UML Model elements** - In requirements traceability we can identify two activities:
 (a) configuration of traceability according to the project needs
 (b) specify and exploit traceability information during the software development and maintenance. We will focus on the configuration activity applying our UML profile for traceability

Globally speaking, we are concerned with two types of entities: **TraceableSpecification and Stakeholders**. Stakeholders are responsible of creating and modifying specifications. A TraceableSpecification is a software specification with a certain granularity level, that is, it can be a document, a model, a diagram, a section in a document, a text specifying a non-functional requirement, a use case, a class, an attribute, etc. The granularity for a TraceableSpecification is defined by means of the aggregation with the role name partOf. The type of entity TraceableSpecification is a **generalization** of RationaleSpecification, RequirementSpecification, TestSpecification, and OtherUML_Specification. A TraceableSpecification can belong to more than one of such subtypes, for instance, when a document includes several types of specifications (using partOf).

A RequirementSpecification is a requirement or group of requirements. Requirements, according to how they are expressed, can be classified as TextualRequirements (requirements expressed using a text piece) or UML_UseCase (the corresponding UML model element for representing a functional requirement). A RationaleSpecification establishes, for instance: fundaments, alternatives or assumptions associated to a TraceableSpecification. Eventually, a TestSpecification defines a test for validating a requirement or verifying a UML model element (for instance: verifying a source code file that is the implementation of a class or component). Generalizations whose parent classes are TraceableSpecification and RequirementSpecification are defined as “incomplete” allowing the definition of other types of specifications that can be interesting for traceability. For instance, some specifications that are neither textual nor standard UML are: videos, images, voice, etc. These specifications usually correspond to fundaments, and are useful during the revision and assessment of analysis and design models. However, they could also be a particular media for expressing a RequirementSpecification, for instance, registering it in a video. The most generic type of traceability link is represented by the association with the role name traceTo which allows establishing traceability links between any TraceableSpecification. The rest of types of traceability links (modifies, responsibleOf, rationaleOf, validatedBy, verifiedBy and assignedTo) are more specific. The type of link named modifies allows establishing a relationship between Stakeholders and TraceableSpecifications that they modify. In a similar way, responsibleOf determines the Stakeholder who is responsible of the definition and maintenance of a TraceableSpecification. The type of link named validatedBy relates RequimementsSpecifications with the corresponding TestSpecifications that validate them. The type of link verifiedBy determines the TestSpecifications that verify a UML specification. Finally, the type of link assignedTo determines the UML model elements that realize certain requirements, for instance, the classes that realize a use case.

<img src="https://user-images.githubusercontent.com/64018144/222958887-c0371a6a-645f-4901-9fb1-bad68333997f.png" width=55% height=55%>

<img src="https://user-images.githubusercontent.com/64018144/222958925-55f9ffe7-d66f-431e-94e3-3e333ba4f411.png" width=35% height=35%>


<p align="center">
<img src="https://user-images.githubusercontent.com/64018144/222959009-86a41f27-de72-4a25-ba96-26f9b30a3444.png" align="center" width=60% height=60%>
</p>

_Evaluation by the reader: Easy to comprehend with examples._

### [TraceLab: An Experimental Workbench for Equipping Researchers to Innovate, Synthesize, and Comparatively Evaluate Traceability Solutions](https://scholar.google.com/citations?view_op=view_citation&hl=en&user=vDBB56cAAAAJ&citation_for_view=vDBB56cAAAAJ:f2IySw72cVMC)

*Ed Keenan, Adam Czauderna, Greg Leach, Jane Cleland-Huang et al.* - International Conference on Software Engineering (ICSE), 2012

TraceLab provides an experimental environment in which researchers can design and execute experiments in TraceLab’s visual modeling environment using a library of reusable and user-defined components.
TraceLab is constructed in .NET using the Windows Presentation Foundation (WPF). TraceLab experiments are composed from a set of executable components and decision nodes, all of which are laid out in the form of a precedence graph on a canvas.

<p align="center">
<img src="https://user-images.githubusercontent.com/64018144/223064920-efccf60c-a1e1-499d-b634-2d35357952e0.png" width=55% height=55%>
</p>

Individual components used in this experiment were written in C# and Java. Components can be primitive or composite, depicted in the graph with sharp or rounded corners respectively.

TraceLab’s component library is shown in the upper left hand side of the screen, while the data workspace depicting standard data structures used in this experiment is shown in the lower left hand side. This workspace is used at runtime to exchange data between components. Other features, not shown here include debugging utilities, decision nodes, and export functions. At runtime, execution starts with the start node and ends with the end node. Intermediate nodes can be executed in parallel as long as all of their prerequisite nodes have completed execution.

A TraceLab component can be written using almost any memory-managed language such as C#, Java, C++/CLI, or Visual Basic. As depicted in the picture above, an ordinary class, or set of classes, can be integrated into TraceLab, by adding metadata information to the code, and then by importing the compiled code into the TraceLab component library. Metadata includes a name, a set of input parameters, a set of output parameters, and a description of the component. Input and output parameters must be standard TraceLab datatypes, which means that the programmer must either develop the component to use compatible datatypes, or else create an adapter. TraceLab datatypes support a wide array of primitives such as arrays, lists, integers, and strings, as well as community-defined data structures such as trace matrices, artifact lists, and dictionaries of terms. Researchers can also define their own datatypes.

**At runtime**, TraceLab visually depicts the progress of an experiment by highlighting the components that are currently being executed. Any logging information defined in the component is output to the screen, and the current state of the workspace is also dynamically updated.

<p align="center">
<img src="https://user-images.githubusercontent.com/64018144/223065117-e5524a05-d81c-477c-ae7b-6be5212ebc4c.png" width=75% height=75%>
</p>

The experiment, which is depicted in Figure 4, compared and combined the Vector Space Model (VSM), probabilistic Jensen and Shannon (JS) model, and Relational Topic Modeling (RTM) techniques. Researchers were able to construct the experiment using several built-in components as well as custom-built components for implementing additional functions such as Jensen-Shannon divergence, affine transformation, etc. In addition, they also developed new data types needed by the custom components.

_Evaluation by the reader: The article is short and gives technical information. The examples given could be explained deeper for clearity._


### [Traceability Fundamentals](https://link.springer.com/chapter/10.1007/978-1-4471-2239-5_1)

*J Cleland-Huang - OCZ Gotel - J Huffman Hayes - P Mäder - A Zisman*, Proceedings of the on Future of Software Engineering - 2014

Tracing is associating two software artifacts. Software artifacts range from requirements and design documents to code itself. Ability to achieve traceability depends upon creation of navigable links.

The traceability can enable processes such as change impact analysis, coverage analysis, dependency analysis etc. Contributing to better understanding the software, easing the process of development and maintenance.

`Trace Artifact`: A traceable unit of data. Single requirement, cluster of requirements, UML classess, Java Classes etc. Trace artifacts has types such as requirements, design and test cases.

`Trace Link`: Association between pair of artifacts, called source and target artifacts. The link can be traced in forward(source to target) and backwards directions or both. Trace links has types such as “implements”, “tests”, “refines", characterizing links that have similar structure and purpose.

`Trace Relation`:All trace links created between two specific trace artifact types. For example, all links between requirements artifacts and test case artifacts.

- Trace relation is commonly recorded within a **traceability matrix**.

`TRACE`: Triplet of elements→ **Source artifact**, **Target artifact**, **Trace link**

<img src="https://user-images.githubusercontent.com/49765256/222983998-d60850a5-46cb-49ee-b499-0489ddf92c03.png" width=50% height=50%>

The challenge for traceability is that each of the elements, trace artifacts and trace links, needs to be acquired, represented, stored and then retrieved as a trace. 

`Traceability strategy`, involves decisions about granularity, approaches for generating, classifying, representing and maintaining the artifacts etc.
- Assessing the quality and the execution of the traceability solution, and implementing a feedback loop to improve it, is a critical part of the **traceability strategy** for a project.

`Trace capture`: Creation of trace links concurrently with creation of the artifacts.

`Trace recovery`: Creation of trace links after the artifacts that they associate have been generated and manipulated.

`Traceability maintenance`: Updating pre-existing traces as changes are made to traced artifacts.

<img src="https://user-images.githubusercontent.com/49765256/222984054-b350dcac-0bda-4b5a-90de-8f6a226e4a42.png" width=35% height=35%>
<img src="https://user-images.githubusercontent.com/49765256/222984058-518e8b29-2d26-4625-810f-468788eed379.png" width=37% height=35%>

`Traceability use`: Putting traces to use to support various software engineering activities, such as verification and validation, impact analysis and change management.

- Traceability has both short-term and long-term use cases. 
  - Short-term uses include requirements completeness analysis, requirements to acceptance test mapping.
  - Long-term uses include determination of effects of changes to a software system.

`Forward tracing`: Forward from source artifact to target. (from requirements through design to code)

`Backward tracing`: Backward from target to source . (from code through design to requirements)

`Vertical tracing`: Tracing artifacts at differing levels of abstraction ****such as from requirements to code.

`Horizontal tracing`: Tracing artifacts at the same level of abstraction such as,

- Traces between all the requirements created by ‘Mary’,
- Traces between requirements that are concerned with the performance of the system,
- Traces between versions of a particular requirement at different moments in time

Complexities concerning traceability;

- Issue of trace granularity.
    - Do we create an atomic trace for each class method or for the cluster of methods within a class ?
- Issue of traceability quality.
    - Does the trace lead to the right code? This is a question of correctness.
    - Is the trace up to date? This depends upon whether the traced artifacts reflect the latest project status.


### [Improving Requirements Tracing via Information Retrieval](https://ieeexplore.ieee.org/document/1232745)

*Jane Huffman Hayes - Alex Dekhtyar - James Osborne*, Proceedings 11th IEEE International Requirements Engineering Conference, 2003

The aim of the paper is to embed information retrieval (IR) techniques into requirements tracing. The paper presents three IR algorithms, evaluates the performance of these algorithms with respect to a human analyst and an existing requirements tracing tool.

As most of the papers point out, requirements tracing is time consuming, error-prone and person-power intensive task. This paper focuses on easing the burden for the cases where requirements traceability matrix (RTM) does not exist, which they call `after-the-fact` requirement tracing. They evaluate their results based on two metrics;

- **recall:** the percentage of actual matches, in other words, total number of candidate links as a ratio to all
- **precision:** the percentage of correct matches as a ratio to the total number for candidate links.  ****

Among various methods of IR, paper presents and chooses to use keyword-based retrieval. In a nutshell, keyword-based IR determines important keywords for each document. Then the user query is also analyzed for keywords and the relevance of documents to the query is expressed using a similarity measure.

For various models of keyword-based IR, vector model is explained and used in paper. This model represents each document as a vector of keywords and their weights that signifies the importance of the word to the document collection.

Weights are calculated as:

- $w_i = tf_i(d)*idf_i$
- $tf_i(d)$ is the term frequency of the i'th keyword in document.
    - Number of occurences of the term in document
- $idf_i$ is the inverse frequency of the i'th term in the document collection.
    - $idf_i = log_2(\frac{n}{df_i})$
    - $df_i$ is the total number of documents containing the i'th term.
    - n is the size of the document collection

Basically, the importance of a term is judged by how often it is found in the document and how discriminating the term is. Which means, the terms that are less frequent in the whole collection has more importance. 

The user query is also vectorized similarly and the similarity of query vector and any document vector calculated by cosine similarity.

The paper then presents two ways to extend this vector model:

- **Retrieval based on user feedback**: Updating weights based on user feedback and allowing the documents that user declared to be relevant to get higher similarity rating.
- ********************Thesaurus-based retrieval:******************** This one takes also into account synonymous words.
    - One problem I have here was that they seem to use adhoc lists of synonym pairs
        - This might be improved by user glossaries of documents and also semantic search engines.

Moving on to the topic of requirements tracing, they formed a universe of documents (D = R u S), where R is the list of requirements and S is the list of lower-level design elements. Then, each document is represented as the vector of term weights.

So, the process of candidate link lists, reduced to the procedure of computing the matrix of similarities between requirements vectors and design vectors. The formed candidate list is sorted in the order of decreasing similarity. This list can also be further pruned, via filtering top five links or setting a threshold similarity value. 

Before evaluation, paper presents some issues that might be problematic for the use of IR in requirements tracing;

- Size of the domain: IR methods usually work well with large domains. The domain of requirements documents might be small for the efficient use of these methods. Also the requirements documents have limited vocabulary, which poses similar issues defined above.
- Implications of domain size: The possibility of false positives increase as the size of domain decreases.
- Query interdependence: Usually IR queries assumed to be independent, however our queries are requirements and they very often related to each other. So there might be a need for secondary analysis, to check similarities between requirements as well.

On evaluation process, they have used three different methods,

- Vanilla vector based retrieval
- Retrieval with key-phrases
    - They have incorporated technical terminology, with the help of glossaries of requirements documents.
- Thesaurus retrieval
    - They tried to built a thesaurus. Each entry is a triple(k1, k2, a) where k1 and k2 are terms in the vocabulary and the “a” is the perceived similarity coefficient.
    - They expect analysts to assign these similarity coefficients which might be time consuming.
    

The produced model is compared with a human analyst and an existing tracing tool. The results suggest that the model outperforms both in terms of recall and sometimes in terms of precision.

<img src="https://user-images.githubusercontent.com/49765256/222984786-e87a0416-b71c-4d3a-b049-02174fe0afd2.png" width=35% height=35%>
<img src="https://user-images.githubusercontent.com/49765256/222984793-d05f54cb-d5e9-4c5d-aa02-82d20c3bc231.png" width=25% height=35%>

The main problems they point out:

- Incomplete or ambiguous requirement documents,
- Undefined acronyms
- Mismatch of lingo in high-level and low-level documents

_Evaluation by the reader: Introduces keyword based IR techniques clearly. One thing to mention is they have used manual semantic relations on thesaurus method, maybe this can be improved with current semantic search engines._

### [Automating Traceability Link Recovery through Classification](https://dl.acm.org/doi/abs/10.1145/3106237.3121280)

*Chris Mills,* ESEC/FSE 2017

The Traceability Link Recovery (TLR) approaches are mostly leveraging Information Retrieval techniques. These approaches still require significant human effort, as a human analyst needs to manually inspect the list of recommended links and decide which ones are valid.

This paper aims to automate TLR by re-imagining it as a binary classification problem. The approach is to automatically classify each link as valid or invalid via machine learning classification.

To represent traceability links, paper introduces three types of features:

- IR Ranking: The similarity of the two documents in a possible link as a pair of ranks derived from using either document as a query to find the other.
- QQ: These features help the model differentiate cases in which IR Ranking features are high because the link is invalid from those in which the features are artificially elevated due to one
or both documents being poor quality queries.
- Document Statistics: These features represent basic statistics about the documents, namely
    - The size of each document (i.e., number of non-unique words),
    - The size of each document’s vocabulary (i.e., number of unique words),
    - The percentage of terms that overlap between the two documents

Using these features, paper investigates several classification algorithms: Random Forest, Decision Trees, Naive Bayes and k-nearest neighbours.

An important aspect to mention is that the datasets which paper uses to evaluate the classification algorithm’s performance have class imbalance between valid and invalid links. Percentage of valid links is around %7 percent, so the classification using these datasets might have poor predictive performance. They try to avoid this by some oversampling and undersampling techniques.

To evaluate the results, they have two metrics:

- True Positive Rate: Percentage of true predicted valid links w.r.t all valid class.
    - TPR = $\frac{TP}{TP+FN}$ ( TP (true positives) and FN (false negatives) )
- False Positive Rate: Percentage of invalid links predicted to be valid links.
    - FPR = $\frac{FP}{FP+TN}$ ( FP (false positives) and TN (true negatives))

<img src="https://user-images.githubusercontent.com/49765256/222985409-50c38a03-7927-426b-b432-fbc24d256010.png" width=45% height=35%>

Results show that Random Forests have best TPR and FPR at undersampling and best FPR at Oversampling. For both cases, more important metric is the FPR, since the ultimate goal of the paper is to develop a fully automated approach. This is because the aim is to minimize the false positives so that a user would not be needed to refute false positives later on.

For future work, they aim to improve the approach by performing more in-depth feature engineering to optimize the performance. Also they are looking for additional mechanisms to address the inherent class imbalance problem.

### [Best Practices for Automated Traceability](https://ieeexplore.ieee.org/document/4249808)

*J Cleland-Huang - B Berenbach - S Clark - R Settimi - E Romanova*, IEEE Computer journal, volume 40, 2007

The paper starts with discussing that traditionally, trace links are stored in spreadsheets, text files, databases, or requirements management (RM) tools, and such links tend to deteriorate during the life-time of a project. They suggest that these manual traces are often created in an ad-hoc fashion and tend to be inconsistent and incomplete.  

Then, an information retrieval method, probabilistic network (PN) model is introduced and evaluated. PN is very similar to vector-space model. Both types of algorithms calculate similarity score based on frequency and distribution of terms in the artifacts. They belong to the tf-idf(term frequency-inverse document frequency) family, which considers rarer terms to be stronger indication of a potential link. 

A tool, Poirot, is implemented with PN and it returns a set of candidate links for assessment. A human analyst is provided with these possible links and required to make decisions about the correctness of the links. Poirot is evaluated with several data sets. The metric of evaluation is recall and precision. First one is the percentage of returned links w.r.t. all valid links. Latter is the percentage of correct links within the returned links. ( There is a tradeoff between recall and precision, as one increases, the other decreases.)

<img src="https://user-images.githubusercontent.com/49765256/222986060-75ccc514-aa9a-462d-b832-500e9cf52f36.png" width=35% height=35%>

Best Practices:

The paper defines several categories for best practices in automated traceability. 

- Establishing a traceability environment,
    - Trace for a purpose: Stakeholders create numerous artifacts, which introduces vast number of links. Several different types of artifacts created and stakeholders are interested in different subsets of the artifacts and have different traceability needs. Making up-front decisions and explicitly modeling the traceability needs of each stakeholder avoids the creation random links and supports automated traceability.(Figure 4)
    - Define a suitable trace granularity: Decide on the appropriate level of trace granularity for each artifact type. For example, when tracing to UML class diagrams, a trace can be generated at the package, class, or method level.
    - Support in-place traceability: Wide variety of third-party case tools are used to manage artifacts, and traceability should be provided to these artifacts as they reside within their native environments.

<img src="https://user-images.githubusercontent.com/49765256/222985928-15f02d3a-5285-4ffa-876b-34ce902adbdb.png" width=35% height=35%>
<img src="https://user-images.githubusercontent.com/49765256/222986011-391428ab-72c2-4444-8845-110d33722937.png" width=22% height=35%>

- Creating traceable artifacts
    1. Use well-defined project glossary,
    2. Write quality requirements,
    3. Construct a meaningful hierarchy
    4. Bridge the intradomain semantic gap: The artifacts are generated by various groups of stakeholders which use different terminologies for the same concepts. Defining intra-domain synonyms is helpful
    5. Create rich content: Incorporating domain knowledge improves traceability.(Figure 6)

_Evaluation by the reader: Most of the traceability papers I have read mentions the need for traceability in safety-critical systems. In this paper, there is also a mention to that issue and they extend this fact by providing that organizations building safety-critical systems are often legally required to demonstrate that all parts of the code trace back to valid requirements. Seems interesting. Other than that, paper provides best practices for developers and stakeholders to improve automated traceability._


### [TransFeatEx: a NLP pipeline for feature extraction](https://ceur-ws.org/Vol-3378/PT-paper1.pdf)

*Agustí Gállego, Quim Motger, Xavier Franch and Jordi Marco*

This paper describes a tool called TransFeatEx that automatically extracts app features from text documents related to apps. The tool uses consolidated syntactic and semantic feature extraction techniques, along with a pre-trained RoBERTa-based model, to identify and extract potential app features. The spacy library has a POS-tagging and Dep Links Producing interface using the RoBERTa model.

The application is deployed in the form of a web service accessible through an API with two basic user requests. The goal of this design is to allow easy integration of the pipeline with third-party software systems, as well as to facilitate playground and experimentation. The application has a REST API to handle requests, and the feature extraction model is used on the NLP Layer.
The NLP layer is composed of two sub-pipelines:
* Transformer-based pipeline: the tool uses a RoBERTa-based pre-trained instance to process the text and annotate its different elements with syntactic features.
* Semantic and syntactic analyser: the enriched textual data resulting from the previous step is analysed to identify potential features based on syntactic and semantic cues. 

Transformer-based pipeline:
1. RoBERTa-based model: the language model’s core component powering subsequent
ML-based pipes. We use this model as a pre-trained checkpoint with state-of-the-art
accuracy evaluation metrics in syntactic tasks (e.g., POS tagging, dependency parsing)
2. PoS Tagger: it labels each word with its corresponding grammatical category.
3. Sentence boundary disambiguator: custom pipe that splits the text in sentences.
4. Dependency parser: the model infers the syntactic dependencies between the different
words and includes this information in the data.
5. Lemmatizer: each word is annotated with its lemma (that is, the base form of the word).

Results of the pipeline serve as input for the semantic and syntactic analyser, where the tool uses the annotated syntactic features of the input text to identify, extract and clean the noun phrases that could potentially be mobile app features. This sub-pipeline is composed of the following: 

* Sentiment analyser: a sentiment analysis component that uses a simple algorithm which assigns a polarity and subjectivity weight based on predefined word scores. 
* Sentiment analysis filter: retrieve the subjectivity and polarity scores of the current textual data and exclude it from processing if said scores don’t fall between certain customizable threshold values (default values do not exclude any document).
* Noun phrase selection: select all noun phrases. The tool focuses on the noun phrases as a general pattern matching most frequent feature patterns identified in literature. In this step, the algorithm currently omits those chunks whose main word is a pronoun to avoid ambiguous interpretations.
* Noun phrase filtering: exclude all feature candidates not matching a list of relevant syntactic dependencies regarding the root element of the phrase. This step is customizable, so requests may include a list of dependencies for the tool to consider. If none is provided, based on preliminary results, the tool uses a default set, namely direct objects (dobj in spaCy), adverbial clauses (advcl), noun phrases in apposition (appos), and subjects (ROOT).
* Stopword filtering: exclude the data items that depend on one of a specific set of irrelevant verbs. This set of verbs can be passed along the request for processing. By default, no data item is excluded in this phase.
* Cleaning: clean all the resulting noun phrases. In this process, the tool removes any stopwords present in the potential feature (i.e. any tokens whose PoS is possessive pronouns, determiners or punctuation).
* Normalizing: normalize the data. The remaining words in the cleaned noun phrases are reverted to its basic, lemmatized form. This is done to avoid duplicated extracted features.
* Feature building: append the lemmatized root (if any) to the cleaned phrases.

While they plan to measure accuracy, precision, recall and f-measure, they also plan to differentiate two evaluation scenarios. The first scenario aims at evaluating feature extraction of multiple documents for a single app, for which they plan to focus on recall (a more permissive approach can be used to only report matching features among different documents). The second scenario aims at evaluating feature extraction of a single document, for which they plan to focus on precision (a more restrictive approach will reduce the amount of noisy results, i.e., false positives).
Experiment set up. We plan to conduct multiple experiments using the customizable layers of the tool pipeline as experimentation variables: sentiment analysis filtering, noun phrase selection and noun phrase filtering. For each of these filters, we will define multiple configuration settings, from more permissive to more restrictive set of criteria (as depicted above). We will use a cross-validation strategy to determine the optimal tool configuration.

### [Automated Traceability between Requirements and Model-Based Design](https://ceur-ws.org/Vol-3378/PT-paper3.pdf)

*Maria Bonner, Marc Zeller, Gabor Schulz, Dagmar Beyer and Mihaela Olteanu*

As opposed to granular approaches, which assume easy recognizable structure, there are vector space based approaches, which assume text conversion into a vector space model, and application of a distance measure to calculate the semantic similarity between artifacts. Despite fundamental problems with these techniques, such as recognition of different words in the same contexts (synonymy) or identification of the same word for multiple purposes (polysemy), vector space methods show high applicability in practice. On the other hand, the drawback of the machine learning techniques require large, labeled datasets, which can hardly be shared outside of organizations. Additionally, there is no guarantee that an algorithm trained on one dataset will perform well on another dataset with the same structure.

The goal is to propose a tool, which allows to aggregate information from different sources in a semantic data layer, and allows to generate trace links based on vector based methods between the retrieved data.

Architecture of the Tool 
The traceability recommender tool is an extension of existing Siemens tools and adds an additional semantic data layer for data aggregation and communication of heterogeneous sources. This layer allows customizing traced artifacts for better data organization by the definition of ontologies, and so the traceability information are contained in cross-domain ontologies.
Based on the information gathered in the semantic data layer, the traceability recommender tool allows users to choose a model to represent requirements and elements from model-based design into a common vector space, to compute their similarities, e.g., using the cosine similarity measure.

![image](https://user-images.githubusercontent.com/64018144/235865774-3a449995-512e-4b59-b589-f5c079e96aeb.png)

The selected ontologies for a requirement text:
![image](https://user-images.githubusercontent.com/64018144/235865879-6d07ade6-a707-40fd-a434-1bdef79bac66.png)

  
As next steps, we will generalize the existing approach, since the development of the recommender is performed on specific datasets. Moreover, we plan sophisticated empirical studies on the datasets and developed similarity algorithms. To increase support for the engineers, we will incorporate reinforcement learning approaches in the recommender tool. Hence, the recommender can self-improve based on confirmed generated traces. Moreover, we plan to implement data obfuscation methods in the data extraction process, since it is often not possible to share data between different companies. 

### [Taxonomic Trace Links Recommender: Context Aware Hierarchical Classification](https://ceur-ws.org/Vol-3378/PT-paper4.pdf)

*Waleed Abdeen*

Traditional trace links connect the source and target artifacts using a direct link. An alternative approach is the taxonomic trace links, in which the source and target artifacts are traced through a knowledge organization structure (e.g., taxonomy or ontology). The taxonomic trace link approach has three main advantages over traditional techniques: tracing artifacts with different abstractions, better structure of artifacts used in the development process, and early establishment of trace links. In the previous studies of taxonomic trace links a flat classifier was adopted where all nodes in the taxonomy are treated as if they were on one level. On the contrary, they use a hierarchical classifier that considers the hierarchy of the taxonomy.


![image](https://user-images.githubusercontent.com/64018144/235866576-e1278005-e165-4505-aa91-59016ea5f304.png)

The main idea of the taxonomic trace links concept  is to label the traced source and target artifacts with nodes from a domain-specific taxonomy in order to trace these artifacts. In the same study, the author presented a prototype that materializes the taxonomic trace links concept. The prototype finds relevant labels for a requirement from a taxonomy. The early evaluation of the tool showed that the approach of taxonomic trace links is attractive for practitioners. 

Figure above illustrates an example of taxonomic trace links in the context of the construction domain. Assuming that we want to create trace links from the requirements specifications to the design model using SB11 taxonomy, which is used to classify objects in the construction domain and contains 2074 nodes. The yellow boxes (31B, 31BJ, 31BL) are labels that we set on the requirement R1. These labels are nodes from the taxonomy, highlighted in green. Similarly, an object of the design model is labeled with 31B. In conclusion, a trace link is created between the requirement R1 and the highlighted object in the design model because both are labeled with the same node (31B).

![image](https://user-images.githubusercontent.com/64018144/235866825-a403b31f-92e2-4ef7-895b-cfb281bcf5ec.png)

Taxonomy and Requirement Conceptualization

In this step, the domain-specific taxonomy nodes are preprocessed, by removing the stop-words from each node description. Then, labels are aggregated to achieve a hierarchical classification using the top-down approach, the description of each node in the taxonomy is brought up to the parent node. Consequently, a node description contains its own node description and the description of all its child nodes. Finally, conceptualization is performed on the taxonomy. A concept vector is created for every node using explicit semantic analysis (ESA) [9], which uses indexed Wikipedia articles as an external knowledge base to find relevant concepts for a given text by calculating TFIDF score for words. The output is conceptualized taxonomy nodes, each presented using a vector of concepts. The same process is repeated for requirement texts.

Requirement Classification

The outputs of the two previous steps (conceptualized taxonomy and conceptualized requirement) are taken as inputs to the requirement classification step. A similarity calculation is performed between both inputs as follows:

𝑠𝑐𝑜𝑟𝑒 = 𝑐𝑜𝑠(𝜑𝑥(𝑙𝑖), 𝜑𝑥(𝑟)) 

where 𝜑𝑥 is the ESA representation of a text, 𝑟 is the aggregated requirement text, and (𝑙𝑖) is node 𝑖 in the taxonomy. The similarity score is normalized in the range 0-1. Finally, in label selection, we choose not to report the top labels at each level but rather we chose to select the top labels from all nodes. The reason behind this decision is that they are interested in recommending the most relevant label at the deepest level, which represents the most concrete label. The output of the tool is the top K recommended labels to classify the requirement entered by the user. 

![image](https://user-images.githubusercontent.com/64018144/235867317-066fed2f-a88b-487c-b55e-7f5991eb64ac.png)



