# General Requirement Statement Notes
* Software requirements describe what the system should do to solve a problem in the real world. 
* A software requirement must be verifiable as an individual feature as a functional requirement or at the system level as a nonfunctional requirement. 
* Software requirements can have attributes such as priority rating to enable tradeoffs and status value to enable monitoring of project status. 

## Product and Process Requirements
* Product Requirement - is a need or constraint on the software to be developed (for example, “The software shall verify that a student meets all prerequisites before he or she registers for a course”).
* Process Requirement -  a constraint on the development of the software (for example, “The software shall be developed using a RUP process”).

## Functional and Nonfunctional Requirements
* Functional requirements describe the functions that the software is to execute; for example, formatting some text or modulating a signal.
* Functional requirements can also be described as one for which a finite set of test steps can be written to validate its behavior. 
* Nonfunctional requirements are the ones that act to constrain the solution. Nonfunctional requirements are sometimes known as constraints or quality requirements.


## Requirements Construct
* The goal of constructing well formed requirements  is to be sure that one or more of the following assumptions are true. It is possessed by a system to solve a problem or address a stakeholder concern, it is met by measurable conditions, it is bounded by constraints, and it is defined by the performance or capabilities of a system and not the user/stakeholder. 
* If requirements are constructed in natural language the statement should include  “ a verb, together with other elements necessary to adequately express the information content of the requirement.” The following can example of requirements syntax:
 
![image](https://user-images.githubusercontent.com/54378636/219981446-75aaccc4-9333-4560-92de-6177d859e03c.png)

* To avoid confusion and ambiguity when constructing a requirement, it’s common practice to use the term “shall”  or  “must” for requirements that are mandatory. Non-requirements can use verbs such as “‘are’, ‘is’, and ‘was’”. Statements that “fact ” or a “ declaration of a purpose” should use the term “ will”. Requirements that are non-mandatory and more of a suggestion should use the term “may”. Furthermore, it is important to use negative requirements terms such as “shall not”, passive voice such as “it is required that”,  and “ terms such as ‘shall be able to’ ’”. 

* Additionally, when constructing requirements constraints are used to restrict the design solution or implementation of system engineering process. Certain constraints include but are not limited to: “ laws of a particular county, available duration or budget, pre-existing technology platform, maintenance constrains or user or operator capabilities and limitations.”


## Characteristics of individual requirements

* Every stakeholder and system requirement is assumed to have certain characteristics that are: necessary, appropriate, unambiguous, complete, singular, feasible, verifiable, correct and conforming. If a characteristic is necessary it is defined to have an essential capability, characteristic, constraint and/or quality factor.  Requirements  that don’t have those defined characteristics  are assumed to have a deficiency capability.  An appropriate intent refers to the level of abstraction appropriate to the level of entity including unnecessary “ constrains on the architecture or design while allowing implementation independence to the extent possible.”  

## Requirements language criteria
* The criteria involved with constructing well written requirements involve stating “what is needed, not how”. It’s best practice to avoid vague and general terms when constructing requirements as those requirements can allow for “multiple interpretations”. Examples of  terms to avoid include but are not limited to:
1. “superlatives (such as 'best', 'most'); 
2. subjective language (such as 'user friendly', 'easy to use', 'cost effective');
3. vague pronouns (such as 'it', 'this', 'that'); 
4. ambiguous terms such as adverbs and adjectives (such as 'almost always', 'significant', 'minimal') and ambiguous logical statements (such as ‘or’, ‘and/or’); NOTE 1 Consider multiple requirements when encountering terms such as ‘or’, ‘and’, or ‘and/or’.
5. open-ended, non-verifiable terms (such as 'provide support', 'but not limited to', 'as a minimum'); comparative phrases (such as 'better than', 'higher quality');
6. loopholes (such as 'if possible', 'as appropriate', 'as applicable'); 
 terms that imply totality (such as ‘all’, ‘always’, ‘never’, and ‘every’);
7. incomplete references (not specifying the reference with its date and version number; not specifying just the applicable parts of the reference to restrict verification work).” 


## Requirements attributes

* Well-formed descriptive requirements should have certain attributes included to better aid in understanding and managing requirements. Such attributes include but are not limited to identification, version number, owner, stakeholder priority, risk, rationale, difficulty, and type. The identification helps ensure that each requirement is uniquely identified while the version number helps to ensure that “the correct version of the requirement is being implemented as well as to provide an indication of the volatility of the requirement”. The attribute owner is the person who maintains the requirement as well as the rights to “approves changes to the requirement”. Stakeholder priority establishes a hierarchy of requirements such as a “scale such as 1-5 or a simple scheme such as High, Medium or Low”.
* The risk attribute fails to have a well-formed requirement which can also be inherited from a “parent requirement”. Furthermore, the rationale establishes the reason requirements are capture while difficulty provides “additional context in terms of requirements breadth and affordability”. The type attribute helps to group and categorize requirements for analysis. Examples of type requirements include functional, interface, and process requirements. 

# Sample Requirement Statement
 When a user attempts to login with a password that is not their current password, the system shall log the IP address, time, and date of the  attempt into the database.
## Characteristics of this individual requirement
* Necessary: This requirement contains clearly defined constraints. 
* Appropriate: This requirement contains an appropriate level of abstraction for the user.
* Unambiguous: The requirement is stated simply and is easy to understand. 
* Complete: this requirement describes the necessary capability and constraint without needing other factors 
* Singular: This requirement states a single constraint for incorrect password.
* Feasible: This requirement is able to be realized within the system. 
* Verifiable: this requirement is worded in such a  way that it can easily be verified for customer satisfaction. 
* Correct: The requirement is accurately for the what the web application can perform. 
* Conforming: This requirement conforms to syntax templates from 29148-2018 5.2.4 Figure 1

## Requirements language criteria

* This requirement states what is needed from the system and does not include design constraints or decision for it. The requirement doesn’t contain any vague or ambiguous terms that are impossible to verify or allow for multiple interpretations. Furthermore, the requirement does not contain  any superlatives, subjective language, vague pronouns, open-ended or non-verifiable terms. The requirement also does not contain any comparative phares, loopholes, terms that imply totality or incomplete references. 

* The requirement states that the system shall log incorrect password attempts into a database but does not suggest a particular kind of database which could impose unnecessary constraints on the system design. Additionally, the requirement specifically states what is to be logged into the database to further avoid  ambiguity.

## Requirements attributes
**Identification:** _Login-Attempts_<br><br>
**Stakeholder Priority:** Priority: Medium (security-level requirement)<br><br>
**Type:** This requirement would be classified as a functional process requirement, as it describes the specifics of _how_ it will achieve a task, and _why_. It also describes the specific fields being tracked, and where they will be stored, making it a functional process requirement.<br><br>