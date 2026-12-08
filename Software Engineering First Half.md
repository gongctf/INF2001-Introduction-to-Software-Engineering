# Software Engineering & SDLC
## Software Engineering
Software:
- Set of machine-readable instructions that directs a computer's processor to perform specific operations

Engineering:
- profession of applying principles to the design, construction and maintenance of engines, cars, machines

IEEE's definition for Software Engineering:
- The application of a **systematic**, **disciplined**, **quantifiable** approach to the **development**, operation and maintenance of software

Fault-free Software:
- Faults
	- software behaviours unaccounted for in its design
- How can we lessen our chances of faults?
	- use a well-defined process that includes rigorous design, testing, and programming techniques
- ![image-12](attachments/image-12.png)

Satisfies User's Needs
- functionality and usability
	- does user tasks
	- efficient to use & error rates kept to a minimum
	- easy to learn
	- leads to high user satisfaction
- Bad user interfaces costs (bad user experience or interface may incur)
	- money (5% satisfaction leads to significant 85% higher profits)
	- lives (Therac-25 example)

## Software Development
1. Requirement Specification
	- Explore concept
	- Requirement Elicitation
2. Analysis and Design
	- Analysis
		- Specification Document (SRS)
		- Project Management Plan (Gantt Chart)
	- Design
		- architectural design
3. Implementation
	- coding
4. Testing
	- unit testing
	- acceptance testing
5. Deployment
6. Maintenance
	- corrective
	- perfective
	- adaptive

### Corrective maintenance
- fix bugs over time

### Perfective maintenance
- implement new features from clients
- largest share of post-delivery maintenance

### Adaptive maintenance
- Adapt to new environment
- Example: migrate codebase from Win10 to Win11

## Software Development Lifecycle
which phase should come first? sequential or parallel?

Lifecycle:
- actual steps performed when building a product
Lifecycle model:
- steps to *follow* when building software
- A theoretical description of what should be done

## Types of Software Development Lifecycle (SDLC)
### Classic Waterfall Life-cycle Model 1970
Requirements specs > Analysis and design > Implementation > Verification and Validation > Deployment > Maintenance
- sequential only

However, it is not realistic when you catch the bug and it is not cheaper to fix
- need to go back to a stage and move forward again

Did it work?
- DOD Survey on DOD projects using waterfall approach
- 34%, usable
- 46%, never used this model
- 20%, extensive rework
- Among the systems that worked, not all features were used
	- 45% never
	- 19% rarely
	- 16% sometimes
	- 13% often
	- 7% always

Pros:
- **Easily understandable** (clearly defined stages)
	- Provides structure to less experienced staff
- **Defines early and clearly** the stages
	- good for project management

Cons:
- Success **depends on precise requirements**
- No working model of the software until the **end** of the life cycle
- High amounts of risk / uncertainty
	- **Difficult to make changes** in later stages
- not realistic: does not reflect real processes
- **Expensive**

When to use:
- *Requirements are very well known and understood*
	- Technology is understood
- build **a new version** of an **existing** product
- low-risk in-house projects
- small and **simple** projects
- **government projects** that are heavily regulated

When not to use:
- Not good for **complex** and **long-term** project
- Does not work for project requiring **heavy maintenance**
- When client is **strict with timeline and budget**
- **novel** idea
- **technology** is **new** or team doesn't know it

### Rapid Prototyping Model
Try to have a quick prototype, give client, then do some testing 

Instead of 'Requirements':
- listen to customer
- build prototype
- customer "test drives" prototype
- Should be quick

Challenges:
- "Throw-away" Phenomenon: throw away code
- Demos can set **unrealistic expectations**
- Compromises that solidify (compromises that might fall into the final solution)

Compared to waterfall model
- Waterfall model - try to get it right first time
- rapid prototyping - frequent changes, then discard
- however, both only have 1 shot for delivery at the end

Does it work?
- when do customers see anything working? (only at the end)
- the customers don't know what they want till they something working
- same issues as Waterfall (one shot delivery and expensive)

### Spiral Model
4 phases
- ![image-2](attachments/image-2.png)
	- **iterations**

1. Determine objectives
2. Identify and resolve risks
3. Development and Test
4. Plan the next iteration

Pros:
- customers see the product as it *evolves*
- **Risk Management** is part of life-cycle
- *Project monitoring and scheduling are easy* because of the *clear* phases
- **New Features** can be added

Cons:
- iterations are **very long**
- A lot of **documentation** for every iteration
- *Cannot start phase* till the other ends
- Need expertise on *predicting risks*
- **High Cost** 
- **Requires Stakeholder engagement**

When to use
- **High Risk and large** systems
- Can be used for totally new ideas (**novel**)

When not to use
- client is not available (*busy* clients)
- **Process is urgent**
- When client is **strict with timeline and budget** (cannot flexibly adjust)
- Low risk and low budget projects (**straightforward projects**)

### Rational Unified Process
- introduced in 2003
- Closely tied to UML (Unified model language) and component-based modelling

Use the UML diagrams to describe a framework
- an adaptable methodology
	- modified for the specific software product to be developed

Framework model for Rational Unified Process:
- ![image-3 1](attachments/image-3%201.png)
	- **Activities are mixed together**

4 phases of business context:
1. Inception
	- begin to make the initial business case
	- set tentative **schedule and budget**
	- **risk assessment**
	- usually *short*
2. Elaboration
	- *refine* the requirements and **define priorities** of use cases
	- refine software architecture
	- refine the **business case**
	- refine the **project management plan**
3. Construction
	- emphasis on **implementation and testing**
		- integration testing of subsystems
		- product testing of overall system
	- usually the *longest*
4. Transition
	- Start to deploy to customers real environment (**deployment**)
	- **Ensure requirements are met**
	- **Correct Faults**
	- Complete manuals
	- Driven by **feedback from client**

Multiple iterations:
- ![image-4 1](attachments/image-4%201.png)
	- as many iterations & flexible to deliver components anytime

Key points:
- **use case and architecture** *centric*
- deals with software in *components with defined interfaces* (OOP)
- adaptable methodology (flexible for software requirements)

Pros:
- *Business Process tied to the development process*
- Tool support for gradual improvement of a project
- **Risk mitigation**
- Focus on **quality**
- Framework allows the use of other models
- Doesn't need all requirements to be known at the beginning (*flexible*)
- deliver value *early*

Cons:
- **complicated** (all phases need to work together, **communication is important**)
- **Expensive** (meetings, code sharing)
- Only good for **medium and large-scale projects** (ROI)
- *Extensive documentation and planning*

When to use:
- **medium to large projects**
- *budget and schedule can be strict*
- Need to **show value early** (show something working in the first iteration)
- Engineers experienced with *object-oriented design*

When not to use:
- **smaller simple projects**
- **limited budget projects**

### Agile Approaches
Statistics:
- ![image-5 1](attachments/image-5%201.png)
	- more successful rate and less failure rates than waterfall

- ![image-13](attachments/image-13.png)
	- Left items are more valuable
		- Individual & Interactions > Over processed & tools
		- Working Software > Over comprehensive documentation
		- Customer Collaboration > Over contract Negotiation
		- Responding to change > over following a plan

Principles of Agile:
- **Continuous Improvement**
	- increments have value
	- only over **fixed time**
- Incremental delivery (few weeks)
- Emphasise ***Test driven development***
- Small teams
- **Minimal client involvement**
- **Automation** of tasks where possible
- **Light-weight documentation**
- Velocity (*progress is determined by how fast past progress was*)
- Self management

Coordination amongst themselves:
- ![image-6 1](attachments/image-6%201.png)

Types of Agile Methods:
- ![image-7 1](attachments/image-7%201.png)
- Kanban boards (discussed in lecture)
- XP Practices
- Scrum

Give the **client confidence** to know that a new version
- with additional functionality will arrive every 3 weeks
- developers will have 3 weeks (*but no more*) to deliver
	- without client interference
- Challenge to this: **scope of requirements might be reduced to meet deadline**

Pros:
- **Flexible to change** and **continuous feedback** increases the change of building the right product
- Customer satisfaction
- **Early value delivery**
- Team ownership

Cons:
- Sometimes to finish the deadline, the **requirements may be reduced**
- may require some **rework** (dont know requirements *upfront*)
- requires **close collaboration** with client
- **Required to have Good tools** for automation (poor ones might delay)
- Not every team can adopt Agile values, setup needs *trust and communication*

When to use:
- Lightweight methods suit **small to medium sized projects**
- Used for **time critical applications** and prototypes
- **Uncertain Requirements**
- Technology is **novel**

When not to use:
- **do not have a good team** in terms of attitude and skills
- **For large projects** where specific *documentation* and formal communication is needed
- **Large systems** that can't be broken into modules for smaller team

Agile values:
- individuals & interactions
- working software
- customer collaboration
- responding to change over the right-hand items
	- change is treated as normal

Summary Table:

| Model                          | Delivery                | Key idea                              | Best for                                       |
| ------------------------------ | ----------------------- | ------------------------------------- | ---------------------------------------------- |
| Waterfall                      | Once, at the end        | Sequential, document-driven           | Well-understood, low-risk, regulated projects  |
| Rapid Prototyping              | Once, at the end        | Prototype replaces the spec phase     | Clarifying requirements                        |
| Spiral                         | Iterative               | Risk analysis in every loop           | High-risk, large, novel systems                |
| Rational Unified Process (RUP) | Iterative / incremental | Adaptable framework, use-case centric | Medium to large projects, experienced OO teams |
| Agile                          | Every 1–4 weeks         | Fixed time, flexible scope            | Changing requirements, small to medium teams   |
AI summarised table:

| Model                 | Key idea                                                                                                                                                   | Delivery                                                                                          | Pros                                                                                                                                          | Cons                                                                                                                                                                 | When to use                                                                                                                                                         | When not to use                                                                                                                         |
| --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------- |
| **Waterfall**         | Sequential stages, each finished before the next starts                                                                                                    | One delivery at the end                                                                           | Easy to understand; clear stages give structure to less experienced staff; good for project management                                        | Depends on precise requirements; nothing working until the end; changes are difficult later; high risk; unrealistic; expensive                                       | Well-understood requirements and technology; new version of an existing product; low-risk in-house, small or simple projects; heavily regulated government projects | Complex or long-term projects; heavy maintenance; strict timeline or budget; novel ideas; new or unfamiliar technology                  |
| **Rapid Prototyping** | Build a quick prototype instead of writing requirements; the customer "test drives" it, then build the real product                                        | One delivery at the end (the prototype is shown early, but the final product arrives in one shot) |                                                                                                                                               | Prototype code is thrown away; demos can set unrealistic expectations; compromises can solidify into the final product; same one-shot, expensive issues as waterfall |                                                                                                                                                                     |                                                                                                                                         |
| **Spiral**            | Repeated iterations through 4 phases: objectives → risks → develop & test → plan next                                                                      | Product evolves across iterations, and customers see it grow                                      | Customers see progress; risk management built in; easy monitoring and scheduling; new features can be added                                   | Very long iterations; heavy documentation; phases must run in order; needs risk-prediction expertise; high cost; needs stakeholder engagement                        | High-risk and large systems; novel ideas                                                                                                                            | Busy or unavailable clients; urgent processes; strict timeline or budget; low-risk, low-budget, straightforward projects                |
| **RUP**               | UML-based adaptable framework with 4 phases (Inception, Elaboration, Construction, Transition) where activities overlap; use case and architecture centric | Multiple iterations, components delivered at any time, value delivered early                      | Business tied to development; risk mitigation; focus on quality; can include other models; doesn't need all requirements upfront; early value | Complicated, needs strong communication; expensive; only worthwhile for medium and large projects; extensive documentation and planning                              | Medium to large projects; strict budget or schedule; need to show value early; team experienced in OO design                                                        | Small simple projects; limited budgets                                                                                                  |
| **Agile**             | Short fixed-time increments, continuous improvement, small self-managing teams, light documentation                                                        | Incremental, a new working version every few weeks (e.g. every 3 weeks)                           | Flexible to change; continuous feedback; customer satisfaction; early value; team ownership                                                   | Scope may be cut to meet deadlines; rework from unknown requirements; needs close client collaboration; needs good automation tools; needs trust and communication   | Small to medium projects; time-critical apps and prototypes; uncertain requirements; novel technology                                                               | Teams lacking the right attitude or skills; large projects needing formal documentation; large systems that can't be split into modules |

---
# Requirements Engineering
## Requirements
- Any change made to a software product can potentially cause a *regression fault*
	- A fault in an apparently unrelated part of the software
	- Mitigation
		- Pay attention and spend effort at the requirement stage

Software Requirements
- descriptions of the services that a software system should provide + constraints on the operations
- intangible (difficult)
- sources
	- direct users (end users)
	- indirect users (all other stakeholders)

Understanding Requirements:
- ![image](attachments/image%201.png)
- Environment
	- User World + Problem Domain
	- **What the user wants**
- System
	- **Software Code & Hardware devices**
- *Solution Domain*
	- Bridging user requirements to the system

Stakeholders related to the requirements:
- ![image-1](attachments/image-1%201.png)
- Environment level
	- clients, end users, contractor managers
- System Level
	- client engineers (maybe), system architects, software developers
- Mid Level
	- A mixed bag

## Requirements Engineering
1. **Elicitation** - the process of requirements *discovery*
2. **Analysis** - *refining and extending* the initial requirements
3. **Validation** - are we building the right product?
4. **Management** - needed because of changing requirements

### Elicitation
#### Categories of Stakeholders
1. **Primary** Stakeholders (*direct users*)
	- end-users
	- product owners/clients (fund the product)
	- sys admins (to maintain)
2. **Secondary** Stakeholders (*indirectly involved*)
	- managers
	- customer support teams
	- marketing and sales
3. **External** Stakeholders
	- regulators / gov agencies
	- investors (fund the company)
	- competitors (influence the market decisions)
4. **Internal** Stakeholders (*creators*)
	- software developers
	- testers
	- UI/UX designers
	- project managers
	- quality assurance

#### Discovery Methods
1. Interviews
	- allow immediate clarification
	- uncover hidden needs and pain points
	- time consuming
		- hard to cover large groups of users
	- also interview bias
2. Focus groups
	- encourages brainstorming and creativity through group dynamic
	- reveal shared requirements and pain points
	- provide insights into conflicting priorities
	- faster than interviews
	- risk of groupthink (conformity bias)
	- strong personalities
	- not ideal for sensitive or confidential requirements
3. Documents
	- objective-based
	- useful for regulatory and compliance requirements
	- may be outdated or incomplete
	- risk of misinterpretation
	- may not reflect real-world practices
	- requires validation with stakeholders
4. Observations
	- reveals real practices (the DOs, not the SAYs)
	- identifies workarounds and hidden needs
	- good to discover NFR
	- time-consuming
	- subject to Hawthorne effect (behaviour changes when they are being watched)
	- some tasks cannot be monitored due to confidentiality
5. Prototyping
	- => concrete and visual
	- help uncover usability issues and hidden needs early
	- active participations from stakeholder
	- time-consuming and costly
	- may confuse prototype with final product
	- risk of focusing too much on UI/visuals
6. Questionnaires
	- can reach large numbers of stakeholders quickly and cheaply
	- provides quantifiable results (statistics)
	- anonymity may encourage more honest responses
	- reasons lack depth
	- poorly designed questions can lead to ambiguous/biased results
	- risk of low response rate
7. Scenarios
	- easy for stakeholders to relate and validate
	- help discover both F and NDF requirements
	- alternative scenarios can be picked up
	- may oversimplify complex systems if not detailed enough
	- can be time consuming

### Analysis
- **Categorisation**: functional vs non-functional; user, system, interface and domain requirements
- **Prioritisation**: which requirements are essential, desirable or optional?
- **Conflict resolution**: what happens when stakeholders want incompatible things?
- **Modelling**: use cases, activity diagrams, domain models, state models and prototypes
- **Feasibility analysis**: can the requirement be delivered within technical, cost and schedule constraints?
- **Dependency analysis**: which requirements depend on, constrain or affect other requirements


#### Functional vs NFR
 - **Functional Requirements ("What")**: *action/tasks* that the software product must be able to perform from the user perspective
	 - Functional User Requirements
		 - may be high level statements of what the system should do for the user
		 - statements like
			 - A user shall be able to search the appointments lists for all clinics
	 - Functional System Requirements
		 - describe the user requirements in *detail*
		 - details like
			 - what does the system do
			 - what are the alternative scenarios of success
- **Non-Functional Requirements ("How well")**: *quality attributes* of the software product; design *constraints* such as platform constraints and response times
	- attributes
		1. reliability
		2. security
		3. usability
		4. performance
	- must be specific and detailed, but stick to only 1 purpose

#### What makes a requirement good?
1. Verifiable
	- *tested* by inspection, analysis or demonstration
	- have some metric
2. Clear & Concise
	- *easily read and understood* by nontechnical people
	- not susceptible to multiple interpretations
3. Traceable
	- must have an *ID*
4. Viable
	- can be met using existing technology
	- achieved within the *budget and schedule*
5. Consistent
	- 1 non-conflicting purpose
	- consistent terminology
6. Implementation Free
	- allow to decide what technology is best suited to achieve the function
7. Complete
	- contains all the information that is needed to define the system function

#### Prioritisation
- **MoSCow** (categorise requirements into):
	- **M**ust-have
	- **S**hould-have
	- **C**ould-have
	- **W**ill-not-have
		- basically out of scope items, most likely dropped
- Common practice to give a unique identifier to each requirement

#### Documentation
Formats:
1. Natural Language Specs
	- Requirements are written using **numbered sentences** in natural language
	- each sentence express 1 requirement
	- supplemented by diagrams and tables
	- benefits
		- expressive, intuitive and universal
		- understood by customers
	- problems
		- lack of clarity: precision is difficult without making it too difficult to read
		- requirements confusion: F and NFR tend to be mixed up
		- requirements mix: several requirement may end up expressed together
2. Structure Natural Language (**our project**)
	- requirements are written in a standard way (*Form-like*)
	- Specification attributes:
		- Name
		- Description
		- Inputs
		- Source
		- Outputs
		- Destination
		- Action
		- Requirements
		- Pre-conditions
		- Post-conditions
		- Side effects
3. Formal Specification
	- based on **mathematical concepts**
	- unambiguous (reduce the ambiguity in the document)
	- *requires experts*
	- some people cannot understand
4. Graphical Notations Specifications (our project)
	- **UML use case and sequence diagrams**

##### Software Requirements Specifications (SRS) **document**
**Definition**
- A **formal document** that captures the complete description of a software system's requirements, including what the system should do and the constraints under which it must operate

**Purpose**
- Serves as an **agreement** between stakeholders (clients, users, and developers)
- Provides a **clear, structured, and unambiguous reference** for *design, implementation, and testing*
- Reduces misunderstandings and scope creep during development

**Characteristics of a Good SRS (IEEE standard)**
- **Correct** - reflects true stakeholder needs
- **Unambiguous** - precise and clearly stated
- **Complete** - all necessary requirements covered
- **Consistent** - no conflicts or contradictions
- **Verifiable** - requirements can be tested
- **Modifiable** - easy to update when requirements change
- **Traceable** - each requirement can be tracked through design, implementation, and testing

**Typical SRS structure:**
1. Introduction (Purpose, Scope, Product overview, Definitions)
2. References
3. Specific requirements (External interfaces, Functions, Usability, Performance, Logical database, Design constraints, Software system attributes, Supporting information)
4. Verification (parallel to subsections in Section 3)
5. Appendices (Assumptions and dependencies, Acronyms and abbreviations)

#### Validation
- Validity
- Consistency
- Verifiability
	- requirements to be checked
- Realism
	- budget and technology
- Completeness
	- fulfill stakeholders

Techniques:
- Reviews & Walkthrough
- Prototyping
- Test cases

#### Management
- Process of managing changing requirements

---
# Use Case and Activity Diagrams
## Use Case
- describe how an **actor interacts with the system** to achieve a goal
- based on **FUNCTIONAL** requirements
- capture the system's intended behaviour in *various scenarios*

### Actors:
- *Primary* Actor
	- **INITIATES** interaction to achieve goal
	-  can be users, software, hardware, APIs
- *Supporting* Actor
	- performs *sub goals*
	- does not initiate
	- **PART OF THE SYSTEM** that helps primary actor

### Goals:
- User Goals
	- main objective
- Sub-Goals/Supporting Goals
	- **steps needed to achieve** a larger goal
	- often modelled as "*include*" and "extend" in Use Case Diagram
	- Purpose:
		- a use case that has been reused multiple times (login)
		- that show a **detailed alternative path**

Use Case should **only be from the ACTOR POV** (*does not care about the inner-workings*)

Present a Use Case:
1. Summary of User Case
	- Actor/Goal List
		- 2 columns: "Actor", "Use Cases Initiated"
	- UML Use Case Diagram
		- Captures all use cases
2. Writing each Use case
	- Use Case Descriptions

## Use Case Diagram
- **System's Boundary**: a rectangle labelled with the **name of the system** (e.g., "BankingSoftware") that contains the use cases
- **Actor of the system**: stick-figures placed outside the boundary on either side (e.g., "Customer" on the left)
- **Use Case**: an ellipse inside the boundary, labelled with the **name of the use case** (e.g., "Withdraw Money")
- A line connecting each actor to the Use Case they participate
- ![image](attachments/image%202.png)
	- Actors
		- based on a *role*
		- can be a system, human
	
### Use Case Diagram Stereotypes: `<<include>>`
![image-3 2](attachments/image-3%202.png)
- `<<include>>` defines a **mandatory** relationship where a **base** use case explicitly integrates the behavior of another use case
- Diagram example: "Check Balance", "Withdraw Cash", and "Pay Bill" use cases each have a dashed arrow labeled `<<include>>` pointing to a shared "Validate PIN" use case
- Key points:
    - Check Balance includes Validate PIN use case
    - Validation PIN process is **required** in Check Balance (not optional)
    - Validate PIN use case is extracted for reusability since other use cases use it
    - Validate PIN is not created to stand on its own as a use case

- "Validation Pin" use case is required in the "Check Balance" use case. This means that whenever "Check Balance" use case occurs, the entire "Validation Pin" use case must always take place

- It usually only makes **economical sense** to use `<<include>>` when the included use case is **required by more than one use case**. In the example, "Check Balance" and "Withdraw Cash" use cases required "Validation Pin" use case
- used when ***MANDATORY or common to more than 1 use case***

### Use Case Diagram Stereotypes: `<<extend>>`
- `<<extend>>` stereotype defines an **optional** *relationship* where an **extending use case** inserts its behavior into a base use case *only under specific conditions*

![image-4 2](attachments/image-4%202.png)
- Diagram example: the **base use case** "Validate ID Card" has an extension point labeled "Forged ID card"; the **extending use case** "Report Forgery" points into it via a dashed arrow labeled `<<extend>>` (arrow points from the extending use case back to the base use case), annotated "Reports details of forged ID card"
- Key points:
    - "Report Forgery" use case extends "Validate ID Card" use case to add to its functionality
    - An optional use case that usually depends on a set of condition(s) in the Validate ID Card use case
    - Note the arrow direction (it points from the extending use case toward the base use case - opposite direction from `<<include>>`)

- This can also be replaced as an alternative scenario
	- However, if the use case is **used by many, big, important to stakeholder**, should prefer `<<extend>>` instead of alternative scenario

## Use Case Description
**Use Case Description Template (Simplified)**
- **Use Case ID**: a unique identifier
- **Use case Name**: action name
- **Description**: quick overview
- **Primary Actor**: an entity that acts on the system (person, external hardware like a timer, or another system)
- **Pre-conditions**: indicates what the system will ensure is true before letting the use case start
- **Main success scenario**: steps needed for the user to achieve the main goal (assuming success in all steps)
- **Alternative Scenarios**: describe all the other scenarios for this use case - including exceptions
- **Post-conditions**: indicates what the system will ensure is true after the use case is done (can be specific to different scenarios)
- **Priority** (for some companies): Low, medium, high
- **Non-Functional Requirements (if any)(place it here!)**: any specific non-functional dependencies

- Scenario example:
	- ![image-5](attachments/image-5%202.png)
		- Alternative Scenario (condition), and a given action 

## Activity Diagram
describe the workflow behaviour of a system
- useful for analysing synchronous behaviours
- activity diagrams are also used for
	- documenting existing process
	- analysing new process concepts (used for future *improvement*)
	- finding reengineering opportunities

### Components of an activity diagram
![image-10](attachments/image-10.png)
- Note:
	- Decision and Merge nodes *look the same* (diamond-shaped)
	- Difference between merge and join
		- Merge
			- Alternate paths *reconverge*
		- Join
			- Wait for all *parallel paths* to finish

---
# Class and Sequence Diagrams
## Class Diagram
### Classes
- modular
- maintainable
- reusable
- good design technique
- classification of objects known as classes
- OO a more natural mapping real-world objects and system-world objects
- A class is a program template to define data (attributes) maintained by objects and services/operations/behaviours performed by it
- An object is an instance of the class

Consists of:
- names
- attributes
- operations

![](attachments/image%203.png)
- can be with or without signature
	- argument and return types

### Types of **encapsulations** (for attributes/operations)(**UML Class Visibility**):
- `+` Public
	- globally accessible
	- can provide API
- `#` Protected
	- accessible by members of classes in the **same package** and by members of **sub-classes (inheritance)**
- `-` Private
	- accessible from other members of **only the same class**

#### PlantUML
![image-5](attachments/image-5%203.png)
- 2nd column => attributes
- 3rd column => operations

### Relationships between classes:
- ![image-3](attachments/image-3%203.png)**
- **Inheritance**: solid line with a **hollow (unfilled) triangle arrowhead** pointing to the *parent*
- **Realization (Implementation)**: *dashed* line with a **shaded triangle arrowhead** (used for interface implementation) pointing to *parent*
- **Dependency**: *dashed* line with **an open arrowhead** pointing to *supplier object*
- **Aggregation**: solid line with a **hollow (unfilled) diamond** at the "whole" end (*whole object (encompassing object)*)
	- different life time between associated objects
- **Composition**: solid line with a **filled (solid) diamond** at the "whole" end (*whole object (encompassing object)*)
	- life time is dependent on the whole object

### Class Diagram Steps:
1. Write *Solution Abstract*
	- **high-level conceptual text/narrative**
	- kind of like use case 1-liners
2. *Filter raw list of nouns* to extract Entity Classes
	- Nouns identified
	- Exclude nouns *outside problem boundary*
		- exclude not relevant in the solution
		- exclude constant things
	- Exclude *abstract* nouns 
	- Remaining are **candidate classes**
		- can be
			- tangible classes
			- abstract classes
			- role
			- event
3. Determine Attributes & Services of each class
	- Example
		- Class: button
			- Attributes
				- `buttonType`
				- `isIlluminated`
			- Services
				- `press()`
				- `illuminate()`
4. Derive Relationships
	- Group commonalities into **Super Classes**
		- **Sub-classes** will *inherit*

### OO Concepts
- Encapsulation
	- grouping of data and functions into a component
	- selective hiding of attributes and operations
- Inheritance
- Information Hiding (hide, restrict access to internals)
	- apply to
		- methods
		- classes
		- module/components
		- a whole application (e.g. API to google maps)
- Polymorphism (multiple implementations)

### Controller Classes & Multiplicity in Association Relationships
When an association would be many-to-many or requires a decision, objects shouldn't communicate directly. Use **controller classes** to mediate (applies **coordination** logic & sends messages to the right objects. Decouples classes).
- matches the *Control* role in ECB Sequence Diagrams

Association Relationships: Multiplicity (*how many objects of 1 class can be linked to 1 object of another class*):

| Notation         | Meaning                         |
| ---------------- | ------------------------------- |
| `1`              | exactly one                     |
| `0..1`           | zero or one (optional)          |
| `*` or `0..*`    | zero or many                    |
| `1..*`           | one or many                     |
| `m`, `n`, `2m-2` | a specific number or expression |
m and n just refer to placeholder variables for a specific constant
- m elevators * n buttons = mn total buttons

## Sequence Diagrams
visualise a scenario/multiple scenarios from a use case
- visualisation
- clarify behaviours
- bridge between requirements analysis and design
- non-coders can read/create sequence diagrams
- can see many objects/classes at a time on the same page (visual badnwidth)

### Key parts of a Sequence Diagram
![image-8](attachments/image-8%201.png)
- Participants
	- Classes at the top
	- can be Actor or objects
		- Objects (can be represented in multiple ways)
			- ![](attachments/image-10%201.png)
				- `Smith: Patient` -> a specific, named object
				- `:Patient` -> an *anonymous* object of the Patient class
				- `Smith` -> an object of unknown class, just named "Smith"
- Lifeline
	- dashed vertical line below each participants
	- shows **where they exist** throughout the scenario
	- *Lifetime representation*
		- ![image-11](attachments/image-11%201.png)
		- **Creation**: shown as an arrow with 'new' written above it
			- An object created after the start of the scenario appears lower than the others (positioned further down the timeline)
		- **Deletion**: shown as an **X** at the bottom of the object's lifeline
			- Java doesn't explicitly delete objects; they fall out of scope and are garbage-collected
- Horizontal Axis
	- just a list of participants
- Vertical Axis
	- time itself, starting from the top
- Messages (method call)
	- horizontal arrows between lifelines
	- communication between participants
	- **message name and arguments** above the arrow
		- ![image-12](attachments/image-12%201.png)
		- sometimes no need to put arguments
	- Arrow types
		- ![image-13](attachments/image-13%201.png)
		- dashes arrows <--- pointing back indicates **return**
		- Simple solid arrow $\to$ **Flat Flow of control** arrow
			- "this happens next" simple sequence, no nested call and no return drawn
		- Solid arrow $─\blacktriangleright$ Procedure call (**synchronous**)
			- sender *calls and then waits, blocked,* until receiver finishes and returns
		- Arrowhead cut half ──⇀ **Asynchronous** call
			- sender fires the message and carries on immediately *without waiting*. Concurrent
	- Method calls
		- ![image-15](attachments/image-15.png)
		- Thick box drawn over an object's lifeline
		- Drawn when the object's **method** is on the **call stack**
		- It lasts from the moment a method starts until it returns
			- Box **ends when the return arrow leaves**
		- ***Nesting***
			- small box drawn overlapping another box is a **nested activation**
			- ![image-3](attachments/image-3.png)
			- 1st case:
				- **Self**-**call**
				- First method must be still running and then it calls the second method
			- 2nd case:
				- **Recursion**
				- A method calls itself
				- ![image-4](attachments/image-4.png)
			- 3rd case:
				- **Callback** methods
				- Another method from another class calls on top the existing method
				- ![](attachments/image%204.png)
- Selection and Loops
	- **Frame**
		- a box drawn around part of a sequence diagram to **indicate selection or a loop**
		- with a small tab drawn in the corner (naming type and condition)
		- *can show conditions and repetitions*
	- ![image-6](attachments/image-6.png)
		- **`opt` (the amber frame)**
			- This is a plain `if` with no else. opt means optional
			- The messages inside happen only when the guard is true. Otherwise they are skipped.
			- In the diagram, `confirm` is sent to `:Messenger` only when `[needsConfirmation]` is true.
		- **`alt` (the teal frame)**
			- This is `if / else`, where exactly one of the branches runs.
			- The frame is split by a horizontal dashed line, and each section has its own guard.
			- In the diagram, if `[value > $10000]` the order is dispatched via the careful distributor. Otherwise `[else]` sends it via the regular distributor.
		- **`loop` (the purple frame)**
			- The messages inside repeat, with the guard saying for how long or over what.
			- In the diagram, `[for each line item]` means everything inside runs once per line item.
	- **`ref` frame**
		- ![](attachments/image%205.png)
		- ![](attachments/image%206.png)
		- if a sequence diagram is too large, use a *reference frame*
		- name in the `ref` name must match the `sd` name of the other diagram
		- if lifelines/classes are related to this transaction, make sure they are covered in the frame
	- For ***Alternative scenario*** for use cases, either
		1. Add it as an `[else]` in an `alt` frame
			- Use this as an alternative step, replacing a main step
		2. Add a new frame, can be `opt`, `alt` or `loop`, depending on scenario
			- can also put a frame inside another frame
		3. Reference it, `ref`
			- long and complex


---
# Project Management
Process of project management:
- Scoping
- **Planning** (we only focus on this)
- Staffing
- Organising
- Directing
- Controlling

## Mini pointers
Planning & Estimating
- before coding, essential to plan entire project in detail (as much as possible)

**Planning continues** throughout the project lifecycle
- initial planning is not enough
- earliest possible time that detailed planning can take place is after the specs are complete

Importance of duration and cost
- duration lost -> lose creds, money, contract
- cost lost -> lose money, contract
- 1 way is to iteratively (estimate -> plan -> work)
- 1 way to counter is look at **historical project data**
	- repeat success patterns

Software Estimation:
- Flow: Requirements (functional and non-functional) -> **Size estimation** -> **Effort estimation**

Size Estimation:
- the bigger the project -> harder to estimate
1. Decompose into smaller parts
2. Decide on metrics for measuring size
	- Function Points (FP) (Size)
	- Use Case Points (UCP) (Size)
	- Lines of Code (LOC) (Effort)

## Work Breakdown Structure (WBS)
- hierarchical
- deliverable-oriented
- Tree with numbered levels
	- ![image](attachments/image%207.png)
	- Tree-like
	- clearly defined tasks and subtasks
	- Assess quality through performance criteria with each output
	- communication through tree
	- *forgotten tasks* are less likely to occur
	- each subtask is small enough
	- broken down -> easy to track
	- **lowest level** -> should have *durations between 2 and 20 days* & **effort** equate to *not more than 1-person week*
- Forgotten tasks
	-  included tasks for:
	    - Planning the project
	    - Approval cycles
	    - Key project meetings
	    - Management/customer interfaces
	    - Quality inspections/fixing defects
	    - Training
	    - Management
	    - Test planning, development & execution
	    - Project reviews and project closing

## Gantt Chart
takes the WBS and *schedules it over time*

Columns:
- WBS number
	- ID
- task title
- task owner
- start date
- due date
- *DURATION*
	- must supply for each task
	- **estimation** based on size of project
- % of task complete
- calendar grid (by week/day)
	- *bars* showing when **each task should be running**
	- calendar grid by week can be further classified into phases:
		- Requirements Specification
		- Project Definition and Planning
		- Testing

![image-1](attachments/image-1%202.png)

## Cone of Uncertainty
![image-2](attachments/image-2%201.png)

My interpretation:
```
it means if early in the project, i start to estimate the cost, it could be anywhere ranging from 4 mil to 0.25 mil. And over time, it slowly gets re-estimated (because we know more) multiple times to the actual cost of 1 million by the end
```
- old model (1976) but shape of curve is still similar to current trends
- Overestimating is not good because **allocated budget is locked up** in the project not being used. Budget can be used for other business opportunity cost

## Function Points (FP)
- unit for measuring the *size* of an application system based on the **functional view** of the system

Steps:
1. Get **Unadjusted Function Points** (UFP)
2. Get the **Technical Complexity Factor** (TCF)
3. Calculate the **number of Function Points** (FP)

### UFP (Unadjusted Function Points)
Sum of weights that quantifies the size of information processing

Based on the number of the following types of components:
- **External Inputs** (EI): input screens, dialog boxes, tables, form submissions...
- **External Outputs** (EO): output screens, model displays, reports, output files...
- **External Inquiries** (EQ): search requests...
- **Internal Master files / logical files** (ILF): user data or control information - database, files...
- **External Interfaces** (EIF): remote databases, cloud-based apps...

![image](attachments/image.png)
- *tally* the number of for each **category and complexity** 
	- classify category, then classify complexity

UFP calculation:
- ![image-1](attachments/image-1.png)
- Slide **assumes all functions receive simple processing**
	- only simple

$$
UFP=(T_{EI}\times W_{EI})+(T_{EO}\times W_{EO})+(T_{EQ}\times W_{EQ})+(T_{ILF}\times W_{ILF})+(T_{EIF}\times W_{EIF})
$$

### TCF (Technical Complexity Factor)
- Assign a value from 0 to 5, to each 14 factors below ⬇️
- ![image-6](attachments/image-6%202.png)
- accounts for **NON-FUNCTIONAL requirements**

Compute the total Degree of Influence (**DI**):

| #   | Factor                             | Degree of Influence |
| --- | ---------------------------------- | ------------------- |
| 1   | Data communication                 | 0                   |
| 2   | Distributed data processing        | 0                   |
| 3   | Performance criteria               | 4                   |
| 4   | Heavily utilized hardware          | 3                   |
| 5   | High transaction rates             | 2                   |
| 6   | Online data entry                  | 0                   |
| 7   | End-user efficiency                | 2                   |
| 8   | Online updating                    | 0                   |
| 9   | Complex computations               | 5                   |
| 10  | Reusability                        | 1                   |
| 11  | Ease of installation               | 5                   |
| 12  | Ease of operation                  | 2                   |
| 13  | Portability                        | 0                   |
| 14  | Maintainability                    | 3                   |
|     | **Total Degree of Influence (DI)** | **27**              |

$$
TCF = 0.65 + 0.01 \times DI
$$
- IFPUG interpretation (0.65 constant)
- TCF and CAV (Complexity Adjustment Value) are the same. It can range from 0.65 to 1.35

About the constant:
- came from general data from statistics
- accumulate own history data
- adjust values accordingly

### FP Calculation
$$
FP=UFP\times TCF
$$

## Use Case Points (UCP)
- used to estimate *size* early in the project based on the Use Cases
- used when do not have enough details to count Functional Points

$$
\begin{gathered}
UCP = (\text{Number and complexity of Use Cases} + \\
\text{Number and complexity of Actors})\times\\
\text{Non-functional Requirements (TCF)}\times\\
\text{Development Environment (EF)}\\ \\
UCP= (\text{Use Case weight}+\text{Actor weight})\times TCF\times EF
\end{gathered}
$$

### Use Case Weight
Complexity table for a use case:

| Use Case Complexity | Number of Transactions | Weight |
| ------------------- | ---------------------- | ------ |
| Simple              | <= 3                   | 5      |
| Average             | 4 to 7                 | 10     |
| Complex             | > 7                    | 15     |

Each use case:
1. Identify **TRANSACTIONS** in both **Primary and alternative scenarios**
	- *roundtrips* from User to System back to User
2. Count total number of transactions in this use case
3. Classify complexity of the use case (**Gives Weight**)

Repeat calculating weights for *all use cases*, example:

| Complexity (weight) | Number of use cases | Product of weight with number |
| ------------------- | ------------------- | ----------------------------- |
| Simple (5)          | 2                   | 5 x 2 = 10                    |
| Average (10)        | 12                  | 10 x 12 = 120                 |
| Complex (15)        | 20                  | 15 x 20 = 300                 |
Use Case weight = 10 + 120 + 300

### Actor Weight
Actors can be:
- Users (through GUI/CLI)
- Other systems interacting with own API
- Other systems interacting with HTTP, SOAP, TCP/IP

Calculate weight for each actor, **standard table**:

| Type of Actor                                                                                                                                    | Weight |
| ------------------------------------------------------------------------------------------------------------------------------------------------ | ------ |
| **Simple**: components interacting through a well-defined API                                                                                    | 1      |
| **Average**: external system that must interact with the system using standard communication protocols (e.g., SOAP, TCP/IP, FTP, HTTP, database) | 2      |
| **Complex**: human actor using a GUI application interface or text-based interface                                                               | 3      |

Calculating all actors in the case study, example:

| Actor Type  | Number of Actors | Product    |
| ----------- | ---------------- | ---------- |
| Simple (1)  | 2                | 1 x 2 = 2  |
| Average (2) | 4                | 2 x 4 = 8  |
| Complex (3) | 8                | 3 x 8 = 24 |
| **Total**   |                  | **34**     |

Actors weight: 34

### TCF
$$
TCF = 0.6 + 0.01 \times DI_{TCF}
$$

### Environmental Factor (EF)
- aka Development Environment
- factors like team motivation, experience

Example Assessment:

| Environmental Factor              | Effect                                                                | Assessment |
| --------------------------------- | --------------------------------------------------------------------- | ---------- |
| Familiar with development process | Positive (higher experience lowers needed effort)                     | 1.5        |
| Part time workers                 | **Negative** (more part-time staff disrupts focus, increasing effort) | -1         |
| Analyst capability                | Positive (better leadership lowers needed effort)                     | 0.5        |
| Application experience            | Positive (more experience lowers needed effort)                       | 0.5        |
| Object oriented experience        | Positive (more experience lowers needed effort)                       | 1          |
| Motivation                        | Positive (higher motivation lowers needed effort)                     | 1          |
| Difficult programming language    | **Negative** (a harder language increases needed effort)              | -1         |
| Stable requirements               | Positive (more stable requirements lower risk/effort)                 | 2          |
- Note 2 factors are *negatively incremented*
	- Part time workers (more) -> less focus
	- Difficult Programming language -> harder for programmers

Calculate Degree of Influence (DI) and EF:

$$
\begin{gathered}
DI_{EF}=\sum \text{Environmental Factor weights} \\
EF = 1.4 + (-0.03\times DI_{EF})
\end{gathered}
$$

### Final UCP
$$
UCP= (\text{Use Case weight}+\text{Actor weight})\times TCF\times EF
$$

## Lines of Code (LOC)
- code, small part of the total software effort

## Software Effort Estimation
- usually cost and time

COCOMO (Constructive Cost Model) (*Effort estimation for whole project*)
- traditional estimation model
- **Input: uses UCP, LOC**
- then **predicts effort** in months/hours of work for 1 person
- has 3 basic models
	- basic
	- intermediate
	- advanced

Effort Estimation using UCP (*for whole project*)
- creator of UCP give range of **15 to 30 hours per UCP**

$$
UCP\times(15~to~30)
$$

Estimate Task Duration (for *1 WBS task*)
1. Estimate the *minimum time to perform* the task: **optimistic duration (OD)**
2. Estimate the *maximum time to perform* the task: **pessimistic duration (PD)**
3. Estimate the **expected duration (ED)** needed to perform the task
4. Calculate a weighted average of the most likely duration (D):

$$
D=\frac{(1\times OD)+(4\times ED)+(1\times PD)}{6}
$$

Example:
- OD is 15, ED is 25, PD is 30
	- D will be 145/6 = 24.1 hours
	- Each use case will take about 24.1 hours

## Formulae Sheet
### FP (Size Estimation)
$$
UFP=(T_{EI}\times W_{EI})+(T_{EO}\times W_{EO})+(T_{EQ}\times W_{EQ})+(T_{ILF}\times W_{ILF})+(T_{EIF}\times W_{EIF})
$$

$$
TCF_{FP} = 0.65 + 0.01 \times DI
$$

$$
FP=UFP\times TCF_{FP}
$$

### UCP (Size Estimation)

| Use Case Complexity | Number of Transactions | Weight |
| ------------------- | ---------------------- | ------ |
| Simple              | <= 3                   | 5      |
| Average             | 4 to 7                 | 10     |
| Complex             | > 7                    | 15     |

| Actor Complexity                                                                                                                                         | Weight |
| -------------------------------------------------------------------------------------------------------------------------------------------------------- | ------ |
| **Simple**: components interacting through a *well-defined API*                                                                                          | 1      |
| **Average**: *external system* that must interact with the system *using standard communication protocols* (e.g., **SOAP, TCP/IP, FTP, HTTP**, database) | 2      |
| **Complex**: *human actor* using a **GUI** application interface or text-based interface                                                                 | 3      |


$$
\begin{gathered}
DI_{EF}=\sum \text{Environmental Factor weights} \\
EF = 1.4 + (-0.03\times DI_{EF})
\end{gathered}
$$
- could be given

$$
TCF_{UCP} = 0.6 + 0.01 \times DI
$$

$$
\begin{gathered}
UCP = (\text{Number and complexity of Use Cases} + \\
\text{Number and complexity of Actors})\times\\
\text{Non-functional Requirements (TCF)}\times\\
\text{Development Environment (EF)}\\ \\
UCP= (\text{Total Use Case weight}+\text{Total Actor weight})\times TCF_{UCP}\times EF
\end{gathered}
$$

### Effort Estimations

Effort Estimation using UCP:

$$
UCP\times(15~\text{to}~30)
$$

Time Estimation for a WBS Task:

$$
D=\frac{(1\times OD)+(4\times ED)+(1\times PD)}{6}
$$

