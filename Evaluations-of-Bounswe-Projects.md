# Introduction

   In the scope of recovering traceability on open-source projects with requirements documents, the traces and evaluations of the requirements detected on projects are noted on this page.

## [BUcademy](https://github.com/bounswe/bounswe2022group3/wiki)

### Evaluation of Requirements

Some requirement pairs have the same keywords and semantically have the same meaning. Which means they are duplicates. Most of them are pairs as one from User Requirements and the other from System Requirements. The same keywords are highlighted.

_Examples:_

* 1.1.1.1.Users shall be able to register using a **valid and unique email** address, a username, and a password as defined in the security section
* 3.2.1. **Emails **shall be **valid and unique**.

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

Title: BUcademy needs a home and **search **course page. 

Description:
BUcademy needs a home and **search **course page.
 Create a **search **page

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






