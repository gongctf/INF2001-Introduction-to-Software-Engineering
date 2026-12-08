# Component Diagrams & Software Engineering Design
## Component Diagrams
![image 8](attachments/image%208.png)

**Software Components:**
- Components are independent unit within a system that *encapsulates a collection of data and functions* that are **semantically related**
	- can be a collection of classes (packages)
	- a Web service
	- a resource (hardware or software)
- Differences between objects
	- *higher-level abstractions*
		- easier with customer
	- *encapsulates* their internal structure

In terms of levels of software design:
- ![image-2 2](attachments/image-2%202.png)

Traits of good components:
- modular
- portable
- replaceable
- reusable

Components collaborate with other components through:
- well-defined interfaces
- ![image-1 3](attachments/image-1%203.png)
- Notation for an interface between 2 components:
	- ![image-3 4](attachments/image-3%204.png)
		- Component A is providing an Interface I
			- Interfaces can also have names
			- ***Facet* shown as circle** on the component's boundary
		- "A is providing an interface for other components to collaborate with it"
		- "A can define exactly how it accepts collaboration"
		- Component B requires Interface I
			- ***Receptable* shown as Socket/Semi-circle** on the component's boundary
		- ***Connector***:
			- the **line** or relationship that links a receptacle of 1 component to a facet of another component

Difference between interfaces in components and class diagrams:
- Class Diagrams
	- A class interface as contract emphasises the _implementation obligation_: "What must I promise to do?" It's about behavioural commitments.
		- Think about contracts - what behaviour am I committing to, what can I rely on from others?
- Component Diagrams
	- A component interface as API emphasises the _consumer's view_: "What can I call?" It's about the boundary and what's publicly available.
		- Think about APIs - what services do I expose, what do I need from others?

Nested Components:
- ![image-4 3](attachments/image-4%203.png)
	- uses **sub-components**
	- shows a hierarchical structure or composition relationship

Ports and Delegates:
- Ports
	- A **specific connection point** on a component where interfaces are attached
- Delegates
	- A **relationship** that *maps to an external interface to an internal sub-component's interface*
- ![image-7](attachments/image-7.png)
- ![image-5](attachments/image-5.png)
- ![image-6 3](attachments/image-6%203.png)

Overall examples:
- ![image-8](attachments/image-8.png)
- ![image-9](attachments/image-9.png)
	- The client collection system requires a collection schedule interface ISchedule, which provides the information for activating sensor and video nodes to being collection
		- This is delegated to Port2
	- The client collection system provides a client data interface IClientData, which provides the collected data to the external system
		- reprovides information to external components via Port1 IClientData interface
		- *Responsibility* of *realising IClientData interface* to provide the information is *delegated to ClientManager component* 
	- ClientManager controls SensorManager and VideoManager through ISensorControl and IVideoControl
- ![image-10 2](attachments/image-10%202.png)
	- might be wrong

Grouping classes in a class diagram to components in component diagrams:
- ![image-11 2](attachments/image-11%202.png)

Components **encapsulate** their internal structure; therefore, *collaboration* with other components is **achieved through well-defined interfaces**.

Common mistakes:
1. Do not provide too much details. Components are higher level abstractions
2. There should not be any 'dangling' lollipop or socket
3. Do not share lines in the notation
	- each connector should represent 1 explicit relationship between a receptable and a facet
	- separate lines for separate interfaces
4. Use Port when representing a specific point of interaction provided by an encapsulated component
5. Double check the modelling. Sometimes, it might be the wrong interface or something is missing.
6. User interface/dashboard do not need to be a separate component.
7. A component can have both a required interface and provided interface
8. A ball can be shared by more than 1 component.

## Software Engineering Design
is defined as:
1. "The **process** of **identifying, evaluating, validating and specifying** the *architectural, detailed and construction* models required to build software that meets its intended functional and non-functional requirements; and"
2. "The **result/product** of such process."

Importance of Software Design & its benefits:
- From **PRODUCT DEVELOPMENT PERSPECTIVE**
	- Requirements mapping:
		- *Requirements are mapped to conceptual models* of software, that *represent the system's structure and behaviour*
	- Component Identification
		- Design *identifies the main components and interfaces the system needs*, creating a clear blueprint
	- Quality foundation
		- design establishes *how quality will be measured*
			- methods/metrics to evaluate attributes like performance, security and usability
	- Solution Reusability
		- good design creates *solutions that can be reused* in other projects, saving time and effort
	- **Development enablement**
		- design *serves as the foundation for all downstream work* (construction, testing and maintenance all depend on solid design)
- From **PROJECT MANGEMENT PERSPECTIVE**
	- *Helps improve project management capabilities*
		- by providing tools and frameworks that make planning, scheduling, and resource allocation more effective
		- clear visibility into scope and complexity upfront
		- realistic timelines estimates
		- better ability to track progress
	- *Minimises effects of requirements' volatility*
		- When requirements change, a well-designed system can absorb changes with less disruption
		- changes are isolated to specific components rather than cascading through the entire system
		- OO
		- modular structure makes it easier to adapt
	- *Increases efficiency in human resource allocation* through *decomposition*
		- Decomposition of the system = separate concerns and define interfaces
		- multiple teams can work on different components simultaneously without constant coordination
		- developers work on different parts and only need to understand through interfaces
		- reduce bottlenecks and improve overall team productivity
		- allow better skill matching (assign specialists to appropriate components)
	- *Shields the project from 1 big system risk*
		- design protects against single point of failure risks (1 person have stake in multiple responsibilities of the system
		- multiple personnel owns multiple components
		- Knowledge isn't concentrated in one person
		- If someone leaves, the project isn't derailed
		- Reduces dependency on key individuals and improves company resilience

Software Design **CHALLENGES**:
- Requirements Volatility
	- when project requirements change frequently or unexpectedly
- Inconsistent development processes
	- lack of standardised, uniform practices across a project or organisation
	- different approaches to coding, testing, documentation or deployment
- Fast, and ever-changing technology
- Ethical and professional practices
- Manging design influences
	- controlling and balancing the various external and internal factors that shape software design decisions
		- stakeholder expectations
		- technical constraints
		- quality requirements
		- competing priorities
		- organisational factors
		- scope creep

### Software Design Process
"A software design process is a *set of activities and controls* that specify **how resources work together for the production of software design artefacts**."
- set of ...
	- structured, deliberate way of doing things
- how resources...
	- people, tools, time, knowledge, skills coordinate effort to output some software design stuff (diagrams, specs, blueprint, decisions)
- **set of processes that outlines how a team uses resource to systematically produce the blue prints and specifications that guide how software will be built**

AI's role as a *supporter* in Software Design Process:

| Stage           | Clarify Needs               | Explore Options           | Evaluate Designs           | Refine Design                   |
| --------------- | --------------------------- | ------------------------- | -------------------------- | ------------------------------- |
| AI suggests     | Questions and missing cases | Components and interfaces | Risks and test ideas       | Design revisions and prototypes |
| Engineer checks | Real needs and constraints  | Fit and trade-offs        | Evidence of system quality | Changes and                     |
- **Cycle repeats as requirements and evidence change**
- design decisions *still need evidence and human review*, AI can only provide suggestions and support but engineers make the final validated decisions at each stage

#### Design Activities
Software Requirements -> **Software Design** -> Software Construction
1. What needs to be built (Architecture Design)
2. How to build it (Architectural & Detailed Design)
3. Actually building it (Detailed & Component Design)

The catch on this process:
- activities are not carried out in an orderly way. *Iterations can happen between these activities*
- each stage still elaborates the one before it

![image-12 2](attachments/image-12%202.png)
- Activities within design process
	- *Software Architecture* (highest level)
	    - Architectural Views
	    - Architectural Patterns
	    - **Defines the overall system structure and major components**
	- *Detailed Design* (middle level)
	    - Interface Design
		    - design the contracts between components
	    - Component Design
		    - design the internal structure and logic of the components
	    - **Specifies how components interact and internal component details**
	- *Construction Design* (lowest level)
	    - Flow-based Design
		    - activity diagrams
	    - Table-Based Design
		    - decision tables: conditions and their corresponding actions
		    - State machines: Current state + input -> next state + output
	    - **Provides the blueprint for actual coding**
- Additional:
	- Consideration of HCI (Human-Computer Interface) design
		- optimised user experience, attractiveness
	- Keeping good documentation and managing resources (budget and schedule constraints) effectively

Explanation Table:

| Level                 | What It Does                                                                                                                                                                                                                | Key Focus                                                                           | Output                                                                                                                                                                                                                                     |
| --------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Software Architecture | A macro-level approach for creating models that depict the quality and function of the software system<br><br>Answers: "**What is the overall structure and how will it meet non-functional needs?**"                       | *Non-functional requirements* (performance, security, maintainability, scalability) | Black-box (can only see its inputs, outputs and interfaces but not how it works inside) models that show the system's predicted capabilities and **lay the foundation** for all downstream work<br><br>Database specification goes in here |
| Detailed Design       | Builds on software architecture to provide white-box design elements (*internal details*) of the structure and behaviour<br><br>Answers: "**How do the components interact and what are the specifics of each component?**" | *Functional requirements* (what the system actually does)                           | Refined architecture with specific detail. Gets the software design and architecture to a point where it's ready for construction                                                                                                          |
| Construction Design   | Details the system's quality attributes, such as performance, maintainability, and testability<br><br>Answers: "**What do developers need to know to actually code this?**"                                                 | *Preparing for actual coding*                                                       | Two major tasks: Flow-based Design & Table-Based Design                                                                                                                                                                                    |

##### Software Architecture
Pillars of Software Architecture:
1. **Structural**
	- Focus: System components and their organisation
	- What It Does: Defines how the major *building blocks of the system are arranged and relate to each other*
2. **Communication**
	- Focus: How components interact
	- What It Does: *Specifies the messaging, networking and analysis tools* that enable components to work together and the system to grow
3. **Quality**
	- Focus: System attributes and properties
	- What It Does: Addresses *non-functional requirements* like performance, security, reliability, and usability that the design must achieve
4. **Foundation**
	- Focus: Underlying engineering practices
	- What It Does: Establishes the *foundational principles and standards* that *guide all subsequent work* in the software engineering lifecycle
		- what principals, what practices to use

##### Detailed Design
Pillars of Detailed Design:
1. **Internal Design**
	- Focus on the *internals of those components and interfaces*
2. **White-Box**
	- White-box approach to design the structure and behaviour of the system
	- *examine its internal structure and logic*
	- Builds on top of the software architecture
3. **Functional**
	- *Focus on functional requirements*
4. **Follows Architecture**
	- *refines the architecture*
	- until the overall design is complete for construction to begin

### Software Design Fundamentals
1. Modularisation
2. Abstraction
3. Encapsulation
4. Coupling and cohesion
5. Separation of interface and implementation
6. Sufficiency
7. Completeness

#### Modularisation
process of **continuous decomposition of the software system** until fine-grained components are created
- fueled by:
	- abstraction
	- encapsulation
- ![image-13 2](attachments/image-13%202.png)

#### Coupling and Cohesion
- Coupling
	- the *degree of interdependence* between 2 or more classes, modules or components
	- tight coupling is bad and loose coupling is good (interfaces in Java)
- Cohesion
	- the *degree to which all elements of a module, class or component work together* as a functional unit
	- high cohesion is good and low cohesion is bad

#### Separation of interface and implementation
- this principle involves defining a component by **specifying a public interface** that is separate from the details of how the component is realised (fulfilling the interface contract)

#### Completeness and sufficiency
- Completeness *measures* **how well designed units** provide the required services to achieve the intent
	- ***no less***
- Sufficiency *measures* **how well the designed units** are at providing only the services that are sufficient for achieving the intent
	- ***no more***

# Software Architecture & Detailed Design
## Software Architecture
### Definitions
IEEE 1471 - "Software architecture is the **fundamental organisation of a system**, embodied in *its components, their relationships to one another and the environment*, and *the principles governing its design* and evolution."
- can be defined as an **abstract description of entities** in a system and **the relationships between them**
	- this step involves a series of ***decision-making processes***
		- can be the choice of programming language, database type and version, libraries, frameworks
- Architecture defines the relations between elements, amongst features and the surrounding elements
	- **Between elements**: how the components connect
	- **Amongst features**: how the system's capabilities depend on each other
	- **With surrounding elements**: how the system connects to things outside it (users, browsers, databases, or other company systems)
- "Software architecture encompasses the organisation of a software system, structural elements, behavioural elements, and the composition of those elements ***into larger subsystems***."
	- Organisation: how the system is arranged overall (e.g. full web stack)
	- Structural elements: the parts includes components, modules and data stores
	- Behavioural elements: how those parts interact at runtime, such as requests, messages
	- **Composition into larger subsystems:** small elements grouped into bigger units

### Importance in regards to different stakeholders
It allows *different stakeholders* with **various backgrounds and expertise** to evaluate the design and ensure that the software architecture is addressing their concerns.

Example stakeholders:
1. Clients
2. Project managers
3. Engineers (software & hardware)
4. QA
5. Operation Team

### Software Architecture Process
The steps involved in designing software architecture.

![image-14](attachments/image-14.png)
1. Understand and evaluate requirement
2. Identify the subsystems and components. Design the architecture
3. Evaluate the architecture
4. Document the architecture
5. Monitor, control implementation & update the design

### Software Architecture Diagrams
Importance:
**1. The architecture outlasts the team and the code**
- Team members and even the programming language may change, but the architecture almost always remains.
- So the diagram is what preserves the design knowledge.
**2. They help people understand the system**
- **Onboarding:** new developers can learn the system quickly.
- **Refreshing:** people who haven’t worked on a part for a while can catch up.
- **Shared view:** the core components and high-level architecture should be available to the whole team.
**3. They support decision-making**
- They help with high-level decisions about all aspects of the project.
- They’re useful when discussing requirements that might need structural changes, because you can see what a change would affect.

Aspects of a good architectural diagram:
1. **Contain core components**
2. **Highlight critical system interactions and relationships**
3. *Ease of access* & shareability
4. Maintain a *consistent* style
5. Make it easier to *identify potential flaws* or *areas for improvement* in the software architecture

**Communication Considerations** before making a architectural diagram:
1. Breakdown communication barriers
2. Reach a consensus
3. Decrease ambiguity

#### C4 model
Context, Container, Component, Code model
- simple starting point
- informal model
- easier for software developers to describe and understand how a software system works
- architectural documentation standard for software systems that breaks a software system down into 4 levels:
	- Context
	- Container
	- Component
	- Code (not down to this level because it is almost at a construction level)
	- system context and container diagrams are usually sufficient for most software development teams

![image-16](attachments/image-16.png)

#### 4+1 View of Architecture
A model for **documentation** of software architecture

Organised around 4 views:
1. Logical View
	- functionality for end users
2. Development View
	- development factors from Programmers POV (code organisation)
3. Physical View
	- which software runs on which hardware for System engineers
4. Process View
	- what runs at the same time and how parts talk at runtime: concurrency, performance, scalability. For integrators

![](attachments/image-40.png)

For each view, they are illustrated by a few use cases

### Architectural patterns
An architectural pattern is a proven, reusable way of organising a whole system.
- **generic, reusable solutions to common architectural problems**
- architectural patterns are used to design specific architectural elements of a system

Aspects:
1. Patterns cannot be turned directly into code
2. Software Architecture is the basis for decomposition and analysing the structure of systems
	- this is essential for constructing **high-quality systems**
	- **By breaking down and analysing the system, we can achieve higher quality systems**
3. There is no single best pattern
	- Choosing a pattern ***depends on 3 things***:
		- **System Type**: a web app suits client-server and layered patterns
		- **Requirements**: what the system has to do
		- **Desired quality attributes**: *which is prioritised?*
			- attributes like: maintainability or performance, reliability, security, scalability

#### Architectural Pattern Classification & Examples
| Type              | Description                                                                                                                                             | Examples                                   | Suitable Patterns                                                            |
| ----------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------ | ---------------------------------------------------------------------------- |
| **Data-Centered** | Systems that *serve as a centralised repository for data*, while allowing clients to access and perform work on the data                                | IDE, Student Information Management System | Blackboard Pattern                                                           |
| **Data flow**     | Systems oriented around the *transport and transformation of a stream of data*                                                                          | Sensor Data Processing System              | Pipe and Filter Pattern                                                      |
| **Distributed**   | Systems that primarily *involve interaction between several independent processing* units connected via a *network*                                     | Email System                               | 1. **Client-Server Pattern**<br>2. Peer-to-peer Pattern<br>3. Broker Pattern |
| **Interactive**   | Systems that *serve users* or user-centric systems                                                                                                      | E-shopping website                         | **Model-View-Controller Pattern**                                            |
| **Hierarchical**  | Systems where components can be *structured as a hierarchy* (vertically and horizontally) to reflect different levels of abstraction and responsibility | Android Operation System                   | **Layered Pattern**                                                          |

#### Layered Software Architecture Pattern (Hierarchical)
- Most common architecture pattern
- each layer perform a specific role within the application

Most-used layers:
1. **Presentation Layer**
	- Logic focuses on *user interface concerns*
		- a presentation layer devoid of business logic will be easier to test
			- this layer should only display data and communicate user actions only
			- all rules/logic should be kept in business layer
			- this makes it easier to test because testing only need to directly call methods without having to run UI
2. **Application / Business Layer**
	- *holds implementation for the business logic* of the application
		- business rules (organisation's policies)
		- validations (check the input is acceptable)
		- calculation logic (e.g. computing analytics)
	- also contains *business entities*
		- basically the **entity classes**
3. **Data / Persistence Layer**
	- provides *functionality to access and managed data*
		- contains a data store for persistent storage

![](attachments/image-19.png)
- Each Layer
	- is a level of abstraction around a role
	- *not concerned with the "how"* of the other layers
- **Movement must go from layer to layer in order**
- **Any changes made to a layer is isolated within that layer**

Disadvantages:
- More code will be necessary for layered applications
	- because of interfaces and other logic that are necessary for the communication between multiple layers
- diligent about placing code in the correct layer
	- so to not leak logic to a layer that belongs to another layer
- inefficiencies in having a request go through multiple layers

#### Client-Server Pattern (Distributed)
- popular architectural pattern present in modern systems
- decomposes software systems into 2 main components
	- the client and the server
		- can have multiple clients connected to 1 server

![](attachments/image-20.png)

Example:
- email system similar to Outlook
- 2 **components**: EmailClient and EmailServer Components
- EmailServer Component provides 2 separate services to the client
	- implemented by 2 Sub-Components: Retrieval and Transport
		- **Retrieval component** provides facilities for the client to access and download emails stored on the server **via the IMAP interface** (email protocol)
		- **Transport component** allows the client to submit emails for delivery to other users **via the SMTP interface** (another email protocol)
- ![](attachments/image-21.png)

#### Model-View-Controller (MVC) Pattern (Interactive)
- MVC pattern widely used in **interactive applications** that *require flexible incorporation* **of human-computer interfaces**
- MVC decomposes the application into 3 main components that handle independently the system's **input**, **processing** and **output**
- Popular web & app development frameworks use this, including, Ruby on Rails, ASP.NET MVC and Spring MVC

![](attachments/image-22.png)
- bottom arrows swapped maybe (?)

<font color="#92d050">Model</font>:
- *Contains domain-specific knowledge*
	- **holds the data and rules** of the subject area the app is about
	- Example: `Newsletter`, `Subscription` and a rule to check for duplicate subscriptions all belong to Model
- often *read/write to a database*
- *1 model can link to different views*
	- the same data can be displayed in several ways (several views) at once
	- when the model changes, all Views showing it can update
		- (MVC often uses the Observer pattern to notify the View)
- *multiple layers* can be used at the model side
	- **code here can be organised into more layers** such as business layer for rules and a data access layer for database

<font color="#00b0f0">View</font>:
- presents data to the user
- allows user interaction
- does no processing

<font color="#f79646">Controller</font>:
- Controls the flow of information **between the model and the view**
- *Receives messages/events from the view*
	- Event (click, form submission) from View passes to Controller, **controller receives the event and decides what happens next**
	- Original Desktop MVC (event is passed as a direct method call). Web MVC (event is passed as an HTTP request from the browser to the server, a JS click handler catches the click and sends the POST with `fetch()`)
	- Example: student clicks a button on the webpage -> the View does not handle that click, the View *sends the event to the Controller* 
- *Sends messages to the model*
	- tells what data to display
	- Example
		- Controller calls the Model: `subscribeStudent(studentID, "N123")` to update the data
		- then, fetches what the page needs, such as `getSubscriptions(studentID)`
		- then, the View will be updated with the new subscriptions list with the button changed to "Subscribed"
- **Difference between control classes**
	- MVC Controller *handles UI input* (events from the View) and decides what to show next, sitting in the presentation layer; a control class («control») carries out a use case’s business logic in the business layer and knows nothing about the UI.

##### Example
an online bookstore where the user clicks **"Add to cart"**:
1. **Sends user actions:** the user clicks the button in the **View**, and the click goes to the **Controller**.
2. **Updates model:** the Controller tells the **Model** to add the book to the cart (and checks the stock).
3. **Sends state changes:** the Model's cart has changed, so **Model** notifies the **View**, and the *cart count* in the header refreshes.
4. **Selects view:** the **Controller** *picks which screen to show next*, such as the "Added to cart" confirmation or the cart page.

## Detailed Design
### Definition
Definition by IEEE:
- "The process of refining and **expanding the preliminary design phase** aka software architecture of a system or component to the extent that the design is sufficiently complete **to be implemented**"
	- aka a bridge between Software Architecture & Construction Design

The detailed design **fill the gaps in the design** and provide a complete picture of how the system *achieves its functional requirements* within the quality framework established by software architecture.

### Differences between Software Architecture & Detailed Design
|                        |                          Software Architecture<br>(macro-level)                          | Detailed Design<br>(micro-level)                                                                     |
| ---------------------- | :--------------------------------------------------------------------------------------: | ---------------------------------------------------------------------------------------------------- |
| Target?                |                      Identifies the major components of the system                       | Identifies the internal structure of components                                                      |
| Working code?          |                         Cannot be translated directly into code                          | Provides enough detail to create working code                                                        |
| What kind of patterns? | Patterns are associated with specific kinds of applications (**Architectural Patterns**) | Patterns can be used in many different components of many diverse applications (**Design Patterns**) |

### Detailed Design Tasks
 - Interface Design (**agreed way 2 parts communicate**)
	 - external interface design
	 - internal interface design
 - User Interface Design
	 - covered in Human Computer Interaction modules (not here)
 - Internal Component Design (**back to class diagram**)
 - Data design
	 - covered in database modules (not here)

### Detailed Design Process
A generic process for developing and choosing a detailed design:
- ![image-15 1](attachments/image-15%201.png)
1. **Generate candidate solutions**
	- use generic problem-solving strategies
	- *apply the principles of detailed design* 
		- such as abstraction, encapsulation, loose coupling and high cohesion
	- *use design patterns*
2. **Validate the candidates**
	- Check whether each candidate meets the requirements. If it doesn’t, revise it and validate it again.
3. **Evaluate and select**
	- Compare the valid candidates and pick the best, asking questions like:
		- Which is most efficient?
		- Which is easiest to implement?
		- Which will be easiest to maintain?
- **4 properties to be evaluated**:
	- *Completeness*: does it *satisfy every* requirement?
	- *Correctness*: does it meet the requirements *correctly*?
	- *Testability*: how much effort is required to test the design?
	- *Maintainability*: how difficult might it be to update or fix the code in the future?

### Accomplishing Good Design with SOLID principles & design patterns
- S.O.L.I.D Principles
	- S - Single-responsibility Principle
	- O - Open-Closed principle
	- L - Liskov Substitution Principle
	- I - Interface Segregation Principle
	- D - Dependency Inversion Principle
- Software Design Patterns Examples (tested)
	- **Creational**: Factory, Abstract Factory, Builder, Singleton
	- **Structural**: Composite, Adapter, Decorator
	- **Behavioural**: Observer, Iterator, Strategy

### Design Patterns
popularised by Erich Gamma, Richard Helm, Ralph Johnson and John Vlissides 
- known as "the Gang of Four", GoF
- Book: "Design Patterns: Elements of Reusable Object-Oriented Software (1995)"
- divided patterns into 3 groups: creational, structural, behavioural

Creational
- for instantiating objects
- 5

Structural
- for managing relationships between objects
- 7

Behavioural
- for implementing common behaviours
- 11

Design Pattern Template:
- Intent
- Applicability
- UML Diagram
- Code Example

#### Creational - Factory
**Intent**
- Define an interface for creating an object, but let subclasses decide which class to instantiate
- Client code asks the factory for an object instead of calling `new ConcreteClass()` itself

**Applicability**
- A class can't know in advance which class of object it needs to create
- You want subclasses to decide which objects get created
- You want to avoid hard-coding concrete classes in client code, so new types can be added without changing it (Open-Closed principle)
- e.g. creating the right notifier (email, SMS) depending on how a user wants to be contacted

**UML Diagram**
```mermaid
classDiagram
    class Notifier {
        <<interface>>
        +send(message: String) void
    }
    class EmailNotifier {
        +send(message: String) void
    }
    class SmsNotifier {
        +send(message: String) void
    }
    class NotifierCreator {
        <<abstract>>
        +createNotifier()* Notifier
        +notifyUser(message: String) void
    }
    class EmailNotifierCreator {
        +createNotifier() Notifier
    }
    class SmsNotifierCreator {
        +createNotifier() Notifier
    }
    Notifier <|.. EmailNotifier
    Notifier <|.. SmsNotifier
    NotifierCreator <|-- EmailNotifierCreator
    NotifierCreator <|-- SmsNotifierCreator
    NotifierCreator ..> Notifier : creates
```
- Product: `Notifier` (interface), Concrete Products: `EmailNotifier`, `SmsNotifier`
- Creator: `NotifierCreator` (declares the factory method `createNotifier()`), Concrete Creators: `EmailNotifierCreator`, `SmsNotifierCreator`

**Code Example**
```java
interface Notifier {
    void send(String message);
}

class EmailNotifier implements Notifier {
    public void send(String message) { System.out.println("Email: " + message); }
}

class SmsNotifier implements Notifier {
    public void send(String message) { System.out.println("SMS: " + message); }
}

abstract class NotifierCreator {
    public abstract Notifier createNotifier();   // the factory method

    public void notifyUser(String message) {
        Notifier notifier = createNotifier();    // doesn't know which concrete class it gets
        notifier.send(message);
    }
}

class EmailNotifierCreator extends NotifierCreator {
    public Notifier createNotifier() { return new EmailNotifier(); }
}

class SmsNotifierCreator extends NotifierCreator {
    public Notifier createNotifier() { return new SmsNotifier(); }
}

// Usage
NotifierCreator creator = new EmailNotifierCreator();
creator.notifyUser("New hackathon announced");   // Email: New hackathon announced
```

#### Creational - Singleton
**Intent**
- Ensure a class has only one instance, and provide a global point of access to it

**Applicability**
- There must be exactly one instance of a class, shared by all clients
- e.g. a logger, application configuration, a database connection pool
- Drawbacks to remember
	- it acts like a global variable, which hides dependencies
	- harder to unit test (can't easily swap it for a fake)
	- needs care when several threads may create it at the same time

**UML Diagram**
```mermaid
classDiagram
    class AppConfig {
        -instance$ AppConfig
        -settings: Map
        -AppConfig()
        +getInstance()$ AppConfig
        +get(key: String) String
    }
```
- Private constructor `-AppConfig()`: no other class can call `new AppConfig()`
- Static (underlined) attribute `instance` holds the only object
- Static method `getInstance()` creates the object the first time, then always returns the same one

**Code Example**
```java
import java.util.HashMap;
import java.util.Map;

class AppConfig {
    private static AppConfig instance;                 // the one instance
    private final Map<String, String> settings = new HashMap<>();

    private AppConfig() {                              // private: blocks `new AppConfig()` outside
        settings.put("smtpHost", "mail.example.com");
    }

    public static synchronized AppConfig getInstance() {   // synchronized = thread-safe
        if (instance == null) {
            instance = new AppConfig();                // created only on first call
        }
        return instance;
    }

    public String get(String key) { return settings.get(key); }
}

// Usage
AppConfig a = AppConfig.getInstance();
AppConfig b = AppConfig.getInstance();
System.out.println(a == b);   // true: same object
```

#### Structural - Composite
**Intent**
- Compose objects into tree structures to represent part-whole hierarchies
- Let clients treat individual objects and groups of objects in the same way

**Applicability**
- The data forms a tree, where a group can contain single items and other groups
- You want clients to ignore the difference between a single object and a group
- e.g. files and folders, menus with sub-menus, an organisation chart

**UML Diagram**
```mermaid
classDiagram
    class FileSystemItem {
        <<interface>>
        +getName() String
        +getSize() int
    }
    class File {
        -name: String
        -size: int
        +getName() String
        +getSize() int
    }
    class Folder {
        -name: String
        -children: List~FileSystemItem~
        +getName() String
        +getSize() int
        +add(item: FileSystemItem) void
        +remove(item: FileSystemItem) void
    }
    FileSystemItem <|.. File
    FileSystemItem <|.. Folder
    Folder o-- "0..*" FileSystemItem : children
```
- Component: `FileSystemItem` (the common interface)
- Leaf: `File` (has no children)
- Composite: `Folder` (holds children, and passes the work on to them)

**Code Example**
```java
import java.util.ArrayList;
import java.util.List;

interface FileSystemItem {
    String getName();
    int getSize();
}

class File implements FileSystemItem {
    private final String name;
    private final int size;
    File(String name, int size) { this.name = name; this.size = size; }
    public String getName() { return name; }
    public int getSize() { return size; }
}

class Folder implements FileSystemItem {
    private final String name;
    private final List<FileSystemItem> children = new ArrayList<>();
    Folder(String name) { this.name = name; }
    public void add(FileSystemItem item) { children.add(item); }
    public void remove(FileSystemItem item) { children.remove(item); }
    public String getName() { return name; }
    public int getSize() {                       // a folder's size = sum of its children
        int total = 0;
        for (FileSystemItem item : children) total += item.getSize();
        return total;
    }
}

// Usage
Folder root = new Folder("root");
Folder docs = new Folder("docs");
docs.add(new File("notes.md", 10));
root.add(docs);
root.add(new File("photo.png", 200));
System.out.println(root.getSize());   // 210: same call works for a File or a Folder
```

#### Behavioural - Observer
**Intent**
- Define a one-to-many dependency between objects, so that when one object (the subject) changes state, all its dependents (the observers) are notified and updated automatically

**Applicability**
- A change to one object requires changing others, and you don't know how many there are
- An object should notify others without knowing who they are (loose coupling)
- e.g. event listeners in UIs, updating views in MVC, sending news to subscribers

**UML Diagram**
```mermaid
classDiagram
    class NewsPublisher {
        <<interface>>
        +addListener(l: NewsListener) void
        +removeListener(l: NewsListener) void
        +publishNews(newsletterID: String, item: NewsItem) void
    }
    class NewsListener {
        <<interface>>
        +onNewsPublished(newsletterID: String, item: NewsItem) void
    }
    class NewsService {
        -listeners: List~NewsListener~
        +addListener(l: NewsListener) void
        +removeListener(l: NewsListener) void
        +publishNews(newsletterID: String, item: NewsItem) void
        -notifyListeners(newsletterID: String, item: NewsItem) void
    }
    class NotificationService {
        +onNewsPublished(newsletterID: String, item: NewsItem) void
    }
    NewsPublisher <|.. NewsService
    NewsListener <|.. NotificationService
    NewsService o-- "0..*" NewsListener : notifies
```
- Subject: `NewsPublisher`, Concrete Subject: `NewsService`
- Observer: `NewsListener`, Concrete Observer: `NotificationService`

**Code Example**
```java
import java.util.ArrayList;
import java.util.List;

class NewsItem {
    private final String headline;
    NewsItem(String headline) { this.headline = headline; }
    public String getHeadline() { return headline; }
}

interface NewsListener {                        // Observer
    void onNewsPublished(String newsletterID, NewsItem item);
}

interface NewsPublisher {                       // Subject
    void addListener(NewsListener l);
    void removeListener(NewsListener l);
    void publishNews(String newsletterID, NewsItem item);
}

class NewsService implements NewsPublisher {    // Concrete Subject
    private final List<NewsListener> listeners = new ArrayList<>();

    public void addListener(NewsListener l) { listeners.add(l); }
    public void removeListener(NewsListener l) { listeners.remove(l); }

    public void publishNews(String newsletterID, NewsItem item) {
        // (save the item through the repository first)
        notifyListeners(newsletterID, item);
    }

    private void notifyListeners(String newsletterID, NewsItem item) {
        for (NewsListener l : listeners) l.onNewsPublished(newsletterID, item);
    }
}

class NotificationService implements NewsListener {   // Concrete Observer
    public void onNewsPublished(String newsletterID, NewsItem item) {
        System.out.println("Emailing subscribers of " + newsletterID + ": " + item.getHeadline());
    }
}

// Usage
NewsService news = new NewsService();
news.addListener(new NotificationService());
news.publishNews("N123", new NewsItem("Boot Camp registration opens"));
// Emailing subscribers of N123: Boot Camp registration opens
```



![image-17](attachments/image-17.png)

# Software Testing
Process of **examining the functionality and behaviour** of software through *verification and validation*. Its goal is to ensure that the software is
- *bug-free*
- *meets technical requirements*
- *fulfills user requirements*

## Definitions
### Verification
- the process of determining if the software is designed and developed **as per the specified requirements**
- focuses on checking if the software is **built correctly**
	- whether it is **well-engineered** and it is **error free**
- ***cater towards specification/requirements***
- *ongoing process* throughout the lifecycle from start of development to release
- *saves time* by detecting it early
- *reduces or eliminates defects* that may occur later in the SDLC

### Validation
- process of checking if the software has **met the client's true needs and expectation**
- ensures that the software is the right product for the client
	- ensures *the expectation of all stakeholders* is fulfilled
- ***cater towards client's needs***
- quickly *aligns mismatches* between actual product and anticipated product
- improves reliability of end product
	- validation puts the software in front of real users with realistic data and workflows
		- this will uncover failures the specifications never anticipated
	- finds mismatches (specification changes) before release

### Quality Assurance
Perform **both verification and validation**
- ensure the software meets the required quality standards
- aims to minimise defects and improve the reliability of the final product

### Leading Principle
Leading Principle in software testing
- "*Quality cannot be tested into the software*"
- Testing finds defects, it does not add quality
- If it isn't built right in the first place, it will never be right
- **Quality must be built in from the start** and *not left to testing* near towards the end

### Goals of testing
1. Minimise number of defects inserted
	- Imperfection: cannot be no defects due to inherent complexity of software
2. Maximise number of defects discovered and removed
	- Imperfection: may not be able to find all
3. Minimise time span between insertion, discovery and removal of defects
	- Don't take too long: it will be more expensive the longer it takes

### 3 Principles of testing
- **Exhaustive testing is not possible**
	- the problem lies in the number of possible inputs and paths through a program is very big
- Provide the strongest guarantees about the system at minimum effort (cost)
	- **Choose the tests that get the most confidence that the system works, for the least testing effort**
- **Shouldn't test our own code**
	- If a person knows the code, they tend to avoid their own bugs
	- A person that does not own the code, will test it more thoroughly

## Software Testing Techniques
### Non-Execution Based Testing
- check for quality **without running test cases**

Underlying principles:
- should not review our own work
	- *non-authors should review the code instead*
- group synergy
	- a group finds more faults together, each reviewer brings different knowledge

Techniques
- walkthroughs
- Inspections
- technical review (aka Peer Review)

#### Walkthroughs
- Static analysis technique where *a programmer leads other developers through a software product* and
	- the participants ask questions
	- make comments about possible errors, violation of development standards and other problems

2-step informal process
1. Preparation
2. Analysis

Objectives:
1. Find **anomalies**
2. **Improve** the software product
3. Consider **alternatives**
4. **Evaluate conformance to standards** and specifications

#### Inspections
Detect and identify software product anomalies
- **Systematic examination**

5-step *formal* process
1. Overview
2. Preparation
3. Inspection
4. Rework
5. Follow-up

Objectives:
1. verifies that it *satisfies its specifications*
2. verifies that it *satisfies specified quality attributes*
3. verifies that it *conforms to applicable regulations*, standards, guidelines, plans and procedures
4. *identifies deviations from standards* and specifications
5. collects software engineering *data* (anomaly and effort data) (optional)
6. Uses the collected software engineering data to *improve* the inspection process and its supporting documentation (checklists) (optional)

**Metrics** for inspections:
- inspection rate (e.g. pages inspected per hour)
- fault density (e.g. faults per thousand lines of code {KLOC})
- fault detection rate (e.g. faults detected per hour)
	- fault detection efficiency (calculate on number of major, minor faults detected per hour)

Sample inspection log:
- ![](attachments/image-18.png)

### Execution Based Testing
- testing via **running code**
- can be automated
- no false positives (in contrast to non-execution based testing)
	- actual behaviour of the code
- process of inferring certain behavioural properties of the product based on
	- the results of executing the product in a known environment with selected inputs

Check for:
- *correctness*
	- a product is correct if it satisfies its specifications
- *utility*
	- the extent to which the product meets the user's needs
	- ease of use
	- useful functions
- *reliability*
	- measure of the frequency and criticality of failure
		- mean time between failures
- *robustness*
	- a function the range of operating conditions
	- a function of the effect of invalid input
- *performance*
	- the extent to which space and time constraints are met
	- may affect correctness, robustness, reliability

Techniques:
- Blackbox testing
	- test the **observable functionality of an application**

- Whitebox testing
	- test *based on* **internal structures or workings of an application**

### Black Box Testing
- Other Names
	- functional testing, behavioural testing
- Validates conformity to the specifications
- uses a **series of inputs to a system** and **compares the outputs** against the pre-defined test specification
- cannot reveal errors due to implementation details (refer to white-box testing)
- applicable to all forms of testing
	- unit
	- integrations
	- system
	- acceptance
- tests are architecture independent
	- **black box testing** stay valid when the internals change
- Tests can be functional or non-functional
	- *test* either the **functional and non-functional requirements**
- requires no knowledge underlying system
	- does not require a software engineer or programming skills

Black-box testing techniques (bold ~ tested):
- **Equivalence partitioning**
- **Boundary value analysis**
- **Decision table testing**
- All-pairs testing (and N-wise testing)
- State transition analysis
- Cause - Effect graph
- Error guessing

#### Equivalence Partitioning
*divide input values* into **valid and invalid partitions** 
- then, **selecting representative values** from each partition as test data
- inputs should be divided into different equivalent *data classes*

![](attachments/image-23.png)

To determine data classes/partitions:
- depend on range of all possible input values
- testing what function
- but, goal is to *come up with as few partitions as possible* that cover the whole range of possible input values

To determine the test value from each partition:
- random, as long as the test value is within that partition

 Example:
 - testing for AN INPUT FORM that requires user to enter a percentage
 - the form ACCEPTS VALUE BETWEEN 50-90%
	 - there needs to be data classes testing all test cases
- ![](attachments/image-24.png)
- Test:
	- choose 30 from invalid Partition 1 - System should reject
	- choose 60 from valid Partition - System should accept
	- choose 100 from invalid Partition 2 - System should reject

#### Boundary Value Analysis
Similar to equivalence partitioning, but **test values at the boundary**
- more application errors occur at the boundaries
- ![](attachments/image-25.png)

Example:
- same example as above
- ![](attachments/image-26.png)
- Choose 49 - System should reject
- Choose 50 - System should accept
- Choose 51 - System should accept
- Choose 89 - System should accept
- Choose 90 - System should accept
- Choose 91 - System should reject

#### Decision Table
a tabular form that *presents a set of cause* and their *corresponding effects*
- not suitable for systems that have large number of inputs

1. List all causes in the decision table
	- **causes = inputs**
2. Calculate the number of **total possible combinations**
	- $\text{NumOfValuesOfCause}_{1}\times \text{NumOfValuesOfCause}_{2}\times\dots \times\text{NumofValuesOfCause}_{3}$
3. Fill columns with all possible combinations
4. Add effects to the table
	- each combination should produce a result, **result = expected output**
5. Reduce test combinations
6. Check covered combinations

Example (after step 4):

|                      | Values | 1     | 2     | 3   | 4   |
| -------------------- | ------ | ----- | ----- | --- | --- |
| C1: Email correct    | Y, N   | **N** | **N** | Y   | Y   |
| C2: Password correct | Y, N   | N     | Y     | N   | Y   |
| E1: Accept           |        |       |       |     | X   |
| E2: Reject           |        | X     | X     | X   |     |

Example (after step 5)
- Reduce Test Combinations: if there are no email, then whatever outcome for password, does not matter, so reduce 4 columns to 3

|                      | Values | 1-2   | 3   | 4   |
| -------------------- | ------ | ----- | --- | --- |
| C1: Email correct    | Y, N   | **N** | Y   | Y   |
| C2: Password correct | Y, N   | -     | N   | Y   |
| E1: Accept           |        |       |     | X   |
| E2: Reject           |        | X     | X   |     |

Another Example:
- ![](attachments/image-27.png)
- ![](attachments/image-28.png)
- ![](attachments/image-29.png)

##### Test Cases
After reducing decision tables, can come up with specific test cases to be passed to Software Testing Engineer/QA Engineer
- tester does not need to be a programmer or even technical, just need to be able to follow a test case

![](attachments/image-30.png)
- will still need to fill in the actual results for the rest

### White Box Testing
- looks at code
- other names: structural testing, logic driven testing, clear/open/glass box testing
- cannot reveal errors due to missing paths (missing scenarios due to coding mistakes) (refer to black-box testing for testing based on requirements which will cover scenario-based testing)
- **uncover as many bugs as possible** in a small but carefully selected *subset of the input domain*

Testing can be done at many different levels:
1. *Unit Testing*
	- Testing *Individual Modules*
2. Integration Testing
	- Tests between *units, interactions among modules*
3. Regression Testing
	- tests that are performed *every time the system change* to ensure changes behave as expected and unchanged code does not behave any differently
- Others:
	- Acceptance Testing
	- Load Testing
	- Alpha/Beta Testing

#### Coverage Testing
Coverage in this context means coverage of the code base

##### Coverage Criteria
Coverage criteria are **standards** used to *measure how thoroughly the code has been tested*
- provides **systematic** way to ***design test cases***
- helps find gaps in testing and improve software reliability
	- measuring coverage shows which parts of the code the tests never ran
		- untested parts are the gaps in bugs
- defined in the terms of Test Requirements
	- **a coverage criterion is a list of test requirements**

3 types of coverage criteria, which will help us produce test requirements:
1. Statement Coverage
	- each statement is a test requirement
2. Branch Coverage
	- each branch (each true and false outcome) is a test requirement
3. Path Coverage
	- each path through the code is a test requirement

Test requirement will produce:
- Test specification
	- what **inputs** must be to get the interesting cases to be executed
- Test Case
	- *concrete values* and **expected output** based off the test specification

Criterion -> Test requirement -> Test specification -> Test Case

##### Statement Coverage
- **Test requirement**: Statements in the Program
	- each line of practical code/instruction is a statement
- Highlight each line of code that is executed based on a test case
	- the scope of the test case is purposefully chosen, it can be a function, a package.., so this applies to the denominator in the formula: `total lines of code`
- Focuses on verifying **whether each statement in the code executes at least once**
	- does not guarantee coverage of all possible execution paths
		- as there are different permutations of conditions that might influence program flow

Coverage Measurement Formula:

$$
\frac{\text{lines of code covered by tests}}{\text{total lines of code}} \times 100
$$

- lines here mean statements

Example test case:
- test case: `hours = 30`
```java
String workloadLabel(int hours) {
    String label = "normal";        // ✅ highlighted (runs)
    if (hours > 40) {               // ✅ highlighted (condition is checked; 30 > 40 is false)
        label = "overloaded";       // ❌ not highlighted (skipped)
    }
    return label;                   // ✅ highlighted (runs)
}
```
- Result: 3/4 = 75% statement coverage
- **note that the condition statement is highlighted** and counted towards statement coverage

##### Control Flow Graph (CFG)
visualise *both statements* and the *flow of control in a module*
- *statements* are represented as **nodes**
- flow of control within the code are represented with **edges**
- A node with more than 1 outgoing edge, each edge is referred to as a **branch**
- A flow from start to finish is called a **path**

Importance:
- Branch and Path Coverage uses it
- Statement coverage can use it but doesn't need it because highlighting lines is enough

Common structured programming constructs:
- ![](attachments/image-31.png)
	1. Sequence
	2. **Pre-test loops** (while and for loops) (condition is checked first for every iteration)
	3. **Post-test loops** (do while)
	4. If
		- **MAKE SURE THERE IS A BRANCH FROM the NON-IF RESULT**
	5. if Else
	6. Switch case

Example:
```java
void CheckSavings(int income, int expenses) {
	int result = income - expenses;
	if (result >= 500)
		Console.WriteLine("Not bad, you save this much:", result);
	else if (result < 500)
		Console.WriteLine("Reduce those expenses, your savings is this much:", result);
}
```
- CFG:
	- ![](attachments/image-32.png)
- **REMEMBER THAT EACH STATEMENT IS 1 NODE, they don't have to part of a flow control**
- Test Specification should be:
	1. Requirement #1: `income - expense` greater than or equal to 500
	2. Requirement #2: `income - expense` less than 500
- Test Cases should be:
	1. `(income=[1000], expenses[200]), (output_text=“Not Bad, you save this much: 800”, output_value=[800]))`
	2. `(income=[400], expenses[400]), (output_text=“Reduce those expenses, your savings are: 0”, output_value=[0]))`

Another example:
```java
void TruthLoop(int greatness) {
	for (int i = 0 ; i < 10 ; i ++) {             //for loop
		if (greatness > 10)                       //if
			Console.WriteLine("I am so great!");
		else                                      //else
			Console.WriteLine("I am not so great!");
	}
}
```
- CFG:
	- ![](attachments/image-33.png)
- Test Specifications
	1. Requirement #1: `greatness` greater than 10
	2. Requirement #2: `greatness` less than or equal to 10
	- loop condition is not an input, so we cant put it as a test specification
- Test Cases
	1. `((greatness=[20]), (output_text="I am so great!" printed 10 times))`
	2. `((greatness=[5]), (output_text="I am not so great!" printed 10 times))`

###### Cyclomatic Complexity (M)
- software *metric* used to **indicate the complexity** of a program
- Number of linearly independent paths through the CFG

Formula:

$$
\begin{gathered}
M=E-N+2P \\
\text{Cyclomatic Complexity}=\text{Edges}-\text{Nodes}+2(\text{Connected Components})
\end{gathered}
$$

- `E` - Number of edges
- `N` - Number of nodes
- `P` - Number of connected components, **usually 1 for single CFG**

Examples calculation:
- ![](attachments/image-34.png)
- ![](attachments/image-35.png)

##### Branch Coverage
- test requirement: branches in the program
- attempts to **explore all possible branches**
	- *is every edge been taken at least once?*
	- in theory (some branches are not feasible to achieve in testing: impossible paths that no input can reach, branches that are hard to trigger, or branches that cost more to test than they're worth)
- statement testing may not reveal all possible paths that the code

Calculation:

```math
\text{Branch Coverage (\%)} = \frac{\text{Number of Branches Executed \& Tested}}{\text{Total Number of Branches}} \times 100\%
```

- Numerator
	- Coverage of the branch = *execute the test case* and count which of those branches were actually executed (albeit pass/fail)
- Denominator
	- Mapping all branches = Draw the CFG and list every branch

Example:
```java
void CheckSavings(int income, int expenses) {
	int result = income - expenses;
	if (result > 500)                        //this got changed
		Console.WriteLine("Not bad, you save this much:", result);
	else if (result < 500)
		Console.WriteLine("Reduce those expenses, your savings is this much:", result);
}
```
3 branches:
1. `result > 500`
2. `result < 500`
3. Remaining Uncovered values: `result == 500`
- CFG:
	- ![](attachments/image-36.png)

##### Path Coverage
Path = 1 complete route from the entry point to the exit point
- it **requires every possible route to be tested**, stricter than branch coverage
	- How it differs:
		- Branch coverage: is every edge been taken at least once?
		- Path coverage: *is every combination for edges, in order, been taken*?

ideal but impractical coverage method
- expensive
	- any non-trivial program may have a virtually infinite number of paths
- can't be drawn even when there is a simple loop (`i = 10` with if/else => 2^10 combinations)

#### Basis Path / Control Flow Testing
a type of white-box testing
- tests **all possible independent paths in the CFG** of a program
- best executed for *procedures*
	- procedures meaning individual functions/methods or single units of code
	- best because the CFG can stay manageable (& Cyclomatic complexity (M) is usually measured per method)
- this testing **will ensure EVERY STATEMENT of the program executes at least once** and *every transition will be tested*
	- every statement = 100% statement coverage
	- every transitions = every CFG edge = 100% branch coverage
- helps with crafting how many test cases and how to construct them

##### Basis Paths
A set of paths, such that any other path can be "constructed" out of a combination of the basis paths
- like basis vectors
- they test a small set of independent paths
	- *linearly independent*
		- includes at least 1 edge that others do not
	- every other path can built by combining them
- **will include all edges** of the CFG (all the lines between nodes)

**Cyclomatic complexity**;
- this number is an **upper bound** for the number of paths in the set of basis paths
- Same formula as before: $M=E-N+2P$

Process of determining a set of basis paths:
1. *Pick a "baseline" path*, corresponding to normal execution
	- aim to have as many decisions as possible
2. Back-track the baseline path *until the first decision node*, *flip the decision* and continue as much of the baseline as possible
	- choose the decision node **closest to the exit** (via backtracking)
3. *Repeat this until all decisions have been flipped*. When M of basis paths is reached, it ends.

Example:
- ![](attachments/image-37.png)
- cyclomatic number: `9-8+2=3`
- 3 basis paths
	- `ABDEFH`
	- `ABDEGH`
	- `ACDE`

Example:
- ![](attachments/image-38.png)
- Path 1: `ABCEFGJKL`
- Path 2: `ABCEFHJKL`
- Path 3: `ABCEFIJKL`
- Path 4: `ABCDKL`
- `M = 14 - 12 + 2 = 4`, 4 basis paths

##### Control Flow Testing
- translate basis paths to test cases

```
Code -> Flow graph -> Basis Paths -> Test Cases
										^^^
```

IEEE's definition on a test case:
- "A set of test inputs, execution conditions, and expected results developed for a particular objective, such as to exercise a particular program path or to verify compliance with a specific requirement."
- a set of instruction for running a specific test

#### White box Testing Overview
![](attachments/image-39.png)

Whitebox testing **advantages**:
- attempts to test all functionalities
- identifies error in hidden code and makes debugging process quicker
- removes extra lines of code which are not required in the program, optimising and increasing efficiency
	- white box will identify dead logical code, code never called
	- real benefit is maintainability
- helps in evaluating all the loops and paths
- provide stability and usability of the test cases
	- test cases are systematic, useful for debugging, can be rerun after every change (regression testing)
- thoroughness achieved in whitebox testing is far more than black box testing
	- white-box testing can test the code more completely because the tester can see inside it

Whitebox testing **disadvantages**:
- testers must have knowledge of programming
- 100% coverage is rarely possible, bugs may still occur
- changes in code may require all scenarios to be tested again or redeveloped
- developing test cases takes time
- if application is large => complete testing through white box techniques may not be feasible

## User Acceptance Testing (UAT)
- Technopedia's definition: "User Acceptance Testing is the *last phase of the software testing process*. During UAT, *actual software users* test the software to make sure it can handle required tasks in real-world scenarios, according to specifications. UAT is 1 of the final and critical software project procedures that must occur before newly developed software is rolled out to the market"
- **Between Testing and Deployment Stage**
- who should perform this tests: Subject Matter Expert (SME), who know the requirements, know the system and be able to work from those expectations
- not looking for errors
- not system testing (system testing = both black-box and white-box testing)

## Application Packaging
Preparing the final deliverable so it can be installed and run reliably

Why:
- consistent, stable and reliable environment for every install
- faster, smoother deployment (including any customisation)
- fewer security issues
- lower risk of business disruption
- lower ongoing admin and support costs

What to include:
- **installation guide** (Read-Me, Wiki), covering all supported technology and devices
- **all prerequisites** bundled in the install package
- **auto-installer**: one-click installation
- **supporting documents and manuals**, included or easy to find
- **licensing agreements** clearly visible to the user