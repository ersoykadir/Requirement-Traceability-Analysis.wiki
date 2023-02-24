# Introduction
As Fred Brooks once said: “The hardest single part of building a software system is deciding precisely what to build.” 
Based on this idea, there are many types of research made on analyzing the requirements and their quality, the best way of elicitating with stakeholders or determining their quality to prevent issues that may arise in later stages of development due to misunderstanding. For our project, we have consulted some of the research which shares a similar topic with ours.

## Similar Researchs

### [Analyzing Quality of Software Requirements; A Comparison Study on NLP Tools](https://ieeexplore.ieee.org/document/8895182) 
_Afrah Naeem - Zeeshan Aslam - Munam Ali Shah_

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

 _Senay Tuna Demirel  - Resul Das_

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