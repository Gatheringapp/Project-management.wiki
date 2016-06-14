Architectural Mechanisms are common solutions to common problems that can be used during development to minimize complexity.  They represent key technical concepts that will be standardized across the solution.  Architecture mechanisms facilitate the evolution of architecturally significant aspects of the system. They allow the team to maintain a cohesive architecture while enabling implementation details to be deferred until they really need to be made.

Architectural Mechanisms are used to satisfy architecturally significant requirements. Usually those are non-functional requirements such as performance and security issues. When fully described, Architectural Mechanisms show patterns of structure and behavior in the software. They form the basis of common software that will be consistently applied across the product being developed. They also form the basis for standardizing the way that the software works; therefore, they are an important element of the overall software architecture. The definition of architecture mechanisms also enable decisions on whether existing software components can be leveraged to provide the required behavior; or whether new software should be bought or built.

The value in defining architecture mechanisms is that they:

1. Explicitly call out aspects of the solution mechanics that are common across the system. This helps you plan.
2. Put down markers for the developers to build those aspects of the system once and then re-use them. This reduces the workload.
3. Promote the development of a consistent set of services. This makes the system easier to maintain.


## Analysis

The purpose of this category is simply to identify the need for an Architectural Mechanism to be designed and implemented; and capture basic attributes for that mechanism.

Deciding whether a specific requirement is architecturally significant is often a matter of judgment. The selection of requirements that are considered "architecturally significant" is driven by several key factors:

* The benefit of the requirement to stakeholders: critical, important, or useful.
* The architectural impact of the requirement: none, extends, or modifies. There may be critical requirements that have little or no impact on the architecture and low-benefit requirements that have a big impact. Low-benefit requirements with big architectural impacts should be reviewed by the project manager for possible removal from the scope of the project.
* The risks to be mitigated: performance, availability of a product, and suitability of a component.
* The completion of the coverage of the architecture.
* Other tactical objectives or constraints, such as demonstration to the user, and so on.

### Example
* The system must record every modification to customer records for audit purposes.
* The system must respond within 5 seconds.
* The system must deploy on Microsoft Windows XP and Linux.
* The system must encrypt all network traffic.
* The ATM system must dispense cash on demand to validated account holders with sufficient cleared funds.


## Design

The purpose of this category is to guide precise product or technology selection. Deployability, modifiability and testability must be addressed in this step. 


## Implementation

This specifies the exact implementation of each mechanism, it can be presented as a design pattern or example code.