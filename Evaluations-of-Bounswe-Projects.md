# Introduction

   In the scope of recovering traceability on open-source projects with requirements documents, the traces and evaluations of the requirements detected on projects are noted on this page.

## [BUcademy](https://github.com/bounswe/bounswe2022group3/wiki)

### Evaluation of Requirements

Some requirement pairs have the same keywords and semantically have the same meaning. Which means they are duplicates. Most of them are pairs as one from User Requirements and the other from System Requirements. The same keywords are highlighted.

_Examples:_

* 1.1.1.1.Users shall be able to register using a **valid and unique email** address, a username, and a password as defined in the security section
* 3.2.1. **Emails** shall be **valid and unique**.

---


* 3.3.6. The system shall have two options for the visibility_(semantic similarity to public and private profile)_ setting of a user profile:
* 3.3.6.1. Public Profile: The system shall allow other users to see a user's profile if the user opts to choose the **public profile** option.
* 3.3.6.2. Private Profile: The system shall not allow other non-follower users to see a user's profile if the user opts to choose the **private profile**.
* 1.1.2.4 Users shall be able to change their privacy settings. A user shall have a **public or a private profile**. 

----

Requirements syntax is also important. Some requirements such as those below do not have the shall keyword.
* If a user enters their password wrong three times while logging in their password will be invalidated. They will receive a warning email containing a link to reset their password.

---------

These two requirements are pretty vague. The meaning of the words 'out of scope', 'inappropriate', and 'purpose' are not clear, so these requirements are not implementable.

* 3.2.4. Users shall not be able to perform actions that are not in the scope of their roles
* 3.3.2 Admins shall be able to ban users for inappropriate behaviors
* The scope of an event depends on the organizer's initiative. It can be face-to-face or online. (No user action to implement)

* 3.3.4. A user's personal data shall be deleted as soon as it fulfills its purpose for collection
* 3.3.3. Processing personal data outside the purpose of collection shall be prohibited.
--------

The following requirements have missing instructions, since some actions may include more functionality. However, only two examples are given.

* Some actions, such as account activation or password change, should be allowed only via email confirmation.

-----

The following requirements have the same keywords and it is arguable they don't have the same meaning. Although, completion of 1.3.8.7 already covers 1.3.8.6

* 1.3.8.6. Users shall be able to delete topics and resources under their learning space.
* 1.3.8.7. Users shall be able to delete topics and resources they created for any learning space.

----

### Tracing Requirements from Issues

#### _1 - Users shall be able to use the **search** engine_

Issue #295

Title: BUcademy needs a home and **search** course page. 

Description:
BUcademy needs a home and **search** course page.
 Create a **search** page

Time of completion : 22 hrs 52 min

_PR_
Title: Home and **Search** Pages
Description : Created a search page that user can **search** courses by name.

---

PR #317

Title: Mobile/backend connection (NO KEYWORD)

Description:
Added search endpoint for Courses

Time of completion : 4 hrs 59 min


-----

Issue #325

Title: [Frontend]: **Search** bar for my/courses page

Description:
User should be able to **search** new courses on this page. So we need to implement a **search** bar handling the user input, making the appropriate api calls then finally changing the page state according to results.

Time of completion : 4 hrs

_PR_
Title: (NO KEYWORD)
Description: **Search** bar complete with api functionality for the my courses page



-----

PR #441
Title: Mobile/fix-**searchbar**-close

Description: Added a back button to **search** bar in homepage to clear the text easily.

Commit Message:  change **search** bar's arrow size


-----

PR #458

Title: Backend/semantic **search**

Description: Implemented semantic **search** with the pretrained ml model. Also, in the workflow, implemented such that, labels are also checked.

Commit Messages:

* add README for semantic **search** server
* initiate semantic **search** engine
---------
**Overall Score:**

* Completed

* 2 Issues

* 4 PRs

* 31 hrs 51 min completion time

_Notes: Some issues include keywords, however, no semantic relation. Some PRs do not have an issue._

----------

#### 2 -  _The system shall support **annotating** with text, images and URI_

Issue #22 

Title: Document System-**Annotation** Requirements

Description: Sub-topic **annotation** of System Requirements shall be identified from the project description. A draft for these requirements will be documented on the Requirements page
Some notes:
Support **annotating** with text
Support **annotating** with image
Should support for any type of content (except for profiles)
If the text is a URI, served as a hyperlink and creates an external link to other resources. (as a hyperlink)

Time of completion: 47 hrs 15 min
Issue #353

Title: Understand **annotation** database

Description: We need to figure out how to implement an **annotation** database, compliant with: https://www.w3.org/TR/annotation-protocol/ .

Time of completion: 3 days 10 min

--------


Issue #401 

Title:[Frontend]: **Annotation** 

Description: Adding **annotations** to resources page. Created **annotation** shall follow W3C standard.

Time of completion: 50 hrs 48 min


------
Issue #404

Title:[Mobile]: **Annotation** 

Description: **Annotation** support for text resources should be implemented according to the W3C standards summerized here.

Time of completion: 24 days 15 min

----------
PR #405

Title: Create **annotation** model and endpoints

Description: create **annotation** models (annotation, body, target and selector)

Commit Message: add get **annotation** endpoint

--------
PR #410

Title: add resource to **annotation** model ; add update and delete **annotation** endpoints

Description: added resource to **annotation** model
added update and delete **annotation** endpoints


------

PR #413

Title: update **annotation** model

Description: Updated **annotation** model
Adjusted return of get functions, **annotation** related

Commit Message:add url parsing for **annotation** creator id's

--------

ISSUE #448

Title: **Annotation** Microservice

Description: We will separate our annotation service from our backend, setting it on a different machine and using a DB reserved only for **annotations**. This is done purely for the sake of complying with W3C **annotation** standards.

Time of completion: 5 hrs 23 min

Issue PR: #449

Title: **annotation** microservice set-up, mostly copied from original app

Description: Moved the **annotation** endpoints that are created before, from our backend to a small microservice, which will be runned on another machine.

Commit Message: **annotation** microservice set-up

------------

Overall:

Completed

5 Issues, 4 PRs

35 days 10 hrs 10 min

_Notes: One issue took way too much effort. Made the requirement completion late. Some keyword matches do not help the requirement. For example: The system shall allow a follower of a user to see the following features of a profile: achievements, monitoring, interests, knowledge, bio, notes, annotations, and activities. Semantic meaning needed._

----------

With the keyword search first, semantic relation second technique, most of the requirements were followed. The findings include functional requirements mostly completed. However, non-functional requirements have 8 uncompleted. Out of 119 requirements, 99 of them were completed. **Project completion: 83%**

_Source: [BUcademy Repository](https://github.com/bounswe/bounswe2022group3)_



