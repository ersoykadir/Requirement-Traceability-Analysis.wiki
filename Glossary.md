`Requirement`: statement	that	translates	or	expresses	a	need	and	its	associated	constraints	and	conditions

`Requirement Analysis`:  process	 of	 studying	 user	 needs	 to	 arrive	 at	 a	 definition	 of	 system,	 hardware,	 or	 software	 requirements

`Requirement Specification`:  document	that	specifies	the	requirements	for	a	system	or	component

`Requirement Traceability`: identification and documentation of the derivation path (upward) and allocation/flow‐down path (downward)	
of requirements in the	requirements hierarchy.

`Requirement Traceability Matrix(RTM)`: table	that	links	requirements	to	their	origin	and	traces	them	throughout	the	project	life	cycle

`Requirement Traceability Tool`: software	development	tool	that	establishes	a	traceability	among	itemized	software	requirements	specifications,	
design	elements,	code	elements,	and	test	cases	

_Source: [ISO/IEC/IEEE 24765-2017, Systems and software engineering--Vocabulary](https://0-ieeexplore-ieee-org.seyhan.library.boun.edu.tr/document/8016712)_	

`Trace Artifact`: A traceable unit of data. Single requirement, cluster of requirements, UML classess, Java Classes etc. Trace artifacts has types such as requirements, design and test cases.

`Trace Link`: Association between pair of artifacts, called source and target artifacts. The link can be traced in forward(source to target) and backwards directions or both. Trace links has types such as “implements”, “tests”, “refines", characterizing links that have similar structure and purpose.

`Trace Relation`: All trace links created between two specific trace artifact types. For example, all links between requirements artifacts and test case artifacts.

- Trace relation is commonly recorded within a **traceability matrix**.

`TRACE`: Triplet of elements→ **Source artifact**, **Target artifact**, **Trace link**

`Traceability strategy`: Decisions about granularity, approaches for generating, classifying, representing and maintaining the artifacts etc.

`Trace capture`: Creation of trace links concurrently with creation of the artifacts.

`Trace recovery`: Creation of trace links after the artifacts that they associate have been generated and manipulated.

`Traceability maintenance`: Updating pre-existing traces as changes are made to traced artifacts.

`Traceability use`: Putting traces to use to support various software engineering activities, such as verification and validation, impact analysis and change management.

`Forward tracing`: Forward from source artifact to target. (from requirements through design to code)

`Backward tracing`: Backward from target to source . (from code through design to requirements)

`Vertical tracing`: Tracing artifacts at differing levels of abstraction ****such as from requirements to code.

`Horizontal tracing`: Tracing artifacts at the same level of abstraction such as,

_Source: [Traceability Fundamentals, Proceedings of the on Future of Software Engineering - 2014 ](https://link.springer.com/chapter/10.1007/978-1-4471-2239-5_1)_	