This document provides an overview of CxFlow, its architecture and implementation.
## Implementations
All implementations should involve PS.  During PS engagement(s) the following should be completed
* Provide DevOps/Development and secure code scanning consulting
* Map out use cases for
  * Scanning approach
  * Feedback channels / results consumption
* Assess if and how CxFlow can be leveraged to meet their desired use case
* Based on the desired use case, PS should assist with the setup to ensure it is done correctly
* Support is provided to customers who choose to leverage PS for their implementation/setup

## Features/Enhancements

[[https://github.com/checkmarx-ltd/cx-flow/settings/Architecture_Diagram_1.png|alt=Architecture Scheme]]

### Workflow
* Clients will engage in discussions around enhancements to CxFlow through 
  * Discussions with RSM or SE
  * PS/Solution Architecture discussion or engagement
  * TAMs and CSM leads
  * Technical Leads
* SE and/or PS will assess the validity of the use case
  * If the request is considered a valid scenario to enhance CxFlow, then the request must be logged in Saleforce as a Feature request and should be passed to the Product Manager
  * If the request does not seem to be a valid use case for enhancing CxFlow, then an alternative approach/solution should be proposed to the client
    * If unsure, discuss with Architect
* Product Manager will have the final say if the enhancement will be added to the backlog, and if so can be prioritized.
* Product Manager discuss architectural feasibility with Architect, and establish a design/approach.
* Work Items will be logged into Azure DevOps 
* Based on priority of the request, R&D will size the efforts and allocate resources to complete the work
  * In the event no resources are available to complete changes within a reasonable time, PS can be used to augment development activities
  * If PS is used to complete development activities, the work efforts will be coordinated with PS Manager(s) and Architect
  * Field development contributions will follow this process
* Once development is completed, testing should be conducted and a release should be packaged and published to GitHub releases
  * Release notes and internal documentation should be updated to reflect necessary changed/configuration elements
* Client can be notified of the new release with their enhancement along with any necessary instructions

**NOTE:**  This operating model should function within a customers region (i.e. North American SE/PS/SA will handle North American clients)


## Support - Phase 1 [Interim]

### Workflow
* Clients will raise a support ticket through normal channels.
  * A new CxFlow support category should be created
* If the issue is easy to fix or is part of the common / known problems, then support (tier 2) can resolve directly
* Tier 3 will be handled by the regional PS team.  Tier 2 will need to route the issue accordingly
* PS will debug/troubleshoot issues with the client and attempt to resolve
* Tier 4 escalation will be to an Architect
* If a bug is suspected or identified, the development process should be invoked for the fix/changes
* Solution or new release should be provided to customer as soon as it can be available

**NOTE**: Most inquiries will be due to misconfiguration/misunderstanding - these do not require review from Architect for the proposed solutions.

## Support - Phase 2 [End State]


### Workflow
The steady-state process should exclude PS and Architect from Tier 3 and 4 support.  This will be transitioned to SEG and R&D accordingly.
* Clients will raise a support ticket through normal channels.
  * A new CxFlow support category should be created
* If the issue is easy to fix or is part of the common / known problems, then support (Tier 3) can resolve directly
* Tier 4 will be handled by the SEG team.  
* SEG will debug/troubleshoot issues with the client and attempt to resolve
* Final escalation will be to R&D
* If a bug is identified, the development process should be invoked for the fix
* Solution or new release should be provided to customer as soon as it can be provided.




## Actors and Responsibilities
| **Role** | **Responsibility** |
| ---- | -------------- |
| RSM  | Speak at a high level the capability that CxFlow can offer to aid in integrating Checkmarx into many DevOps and Development practices |
|      | Set expectations with the client around implementation and support |
| SE   | Speak at a detailed level the capability that CxFlow can introduce and how it can integrate DevOps and Development practices with Checkmarx |
|      | Understand customer needs and assess if CxFlow is right for them |
|      | Understand if what customer requires can be done with CxFlow, and if not, assess the validity of enhancing CxFlow to meet their needs |
|      | Work with PS on any of the above to ensure use cases and capabilities are aligned with the solution |
|      | Set expectations with the client around implementation and support |
| PSE  | Provide development augmentation/support for enhancements |
|      | Speak to capabilities at a detailed level |
|      | Perform implementation engagements |
|      | Act as Tier 3 support |
| Architect | Provide Architectural oversight |
|      | Provide input into backlog and client request prioritization |
|      | Perform implementation consulting (best practices, architecture and integration discussions) |
|      | Perform development activities as required |
|      | Act as Tier 4 support (Interim) |
|      | Work closely with R&D to manage code from field development |
| Support | Understand basic / common troubleshooting techniques |
|      | Route issues to appropriate PS team |
|      |  NA Clients → NA PS |
|      |  EMEA → EMEA PS |

## Tracking Customer Use Cases
Customers and their use cases are being maintained here

### Gaps
* RSM/SE Global Enablement - how to position the solution
* Global PS Enablement - how to implement all of the use cases within a client site | how to develop / add capabiliies
* Support Enablement
* Expectation setting with client around implementation and support