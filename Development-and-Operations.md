The Production CxFlow source code is managed in the following repository under the enterprise github account (Checkmarx-ltd):
[https://github.com/checkmarx-ltd/cx-flow](https://github.com/checkmarx-ltd/cx-flow)

The repository is linked to the Azure DevOps Project for WorkItems and Pipeline integration (under the CxSDLC project):
[https://dev.azure.com/CxSDLC/CxFlow](https://dev.azure.com/CxSDLC/CxFlow)

## Code Management/Branching Strategy
* Code is managed according to the GitFlow methodology - [https://datasift.github.io/gitflow/IntroducingGitFlow.html](https://datasift.github.io/gitflow/IntroducingGitFlow.html)
* Branches will be created for Fixes (fix/xxxx), where xxxx is an identifier that can be used to find the intended bug being fixed (i.e. Azure DevOps WorkItem #1234)
  * Fixes must be derived from the master branch
  * Fixes must be merged into develop as they are introduced to master
* Features are developed according to the following
  * Branch names are feature/xxxx, where xxxx is a short name reflecting the enhancement or feature.  Alternatively an internal code name can be applied 
  * If a large number of changes and functionality are to be worked on, it must be created as a release branch - release-xxxx, where xxxx is a release identifier or name.  A feature branch can then be created associated with the release specific branch. 
  * Will be derived from the develop branch
  * Continual re-merge of updates from develop must occur to account for any fixes applied to production, or any other features that have been rolled into the branch
* Releases are derived from the develop branch, but has larger set/group of features and enhancements 
* **develop** branch will be used as the active code base for developing new features and the starting point for new releases (if applicable)
  * Features branch from develop, 
  * Fixes are merged into develop as they are applied to master
  * Automated testing and any quality checks must occur against develop branch (push/pull)
  * Field developed contributions (pull) occur to this branch
  * A formal review is required to pull requests that occur to this branch
* **master** branch is the production/latest version
  * Code is introduced via pull requests from the develop branch or fixes
  * Code requires formal review as it is introduced to the master via pull requests
  * As code is pushed (after a successful merge after pull review and approval)
* Releases/Tags
  * As code is merged into master branch it should be versioned/tagged accordingly and a new release created 
  * The release is saved on GitHub releases
  * The version increment strategy must be considered for all new versions applied.
* Product version streams (i.e. 8.x / 9.x SAST) - The intention is to support both streams with the same code base.  In the event this is not possible, the entire workflow can be replicated per stream:
8.x-develop | 9.x-develop (...fix/, release/, etc)

## Field Development Code Management
The github organization Checkmarx-ts has been created as a structured location for field developed tools and utilities.  It serves also as the structured location for field-developed contributions to R&D developed repositories (CxRepositories/CxRepo/Checkmarx/and many more).

[https://github.com/checkmarx-ts](https://github.com/checkmarx-ts)

* Originating repository will be forked to Checkmarx-TS
* Changes are managed according to the branching strategy outlined above
* Pull Requests are initiated from Checkmarx-TS to Checkmarx-ltd
* PSA team is accountable to the Organization and all changes in the field for R&D repositories are vetted by them first
* PSA team is owner of the protected branches (master and develop)
* PSA team initiates necessary pull requests to R&D repositories and coordinates code reviews

## Backlog/Feature Management
* Development Backlog are maintained in Azure DevOps 
* Backlog / Feature requests channel through the Product Manager as per the operating model
* Backlog are prioritized according to a collaborated effort between Product/Architects
  * Field development contributions to be coordinated across Architects/PS Managers
  * VP level approval are required for escalated requests or overrides to our determined priorities
* Backlog management and Issue / Defect Management must be managed in Azure DevOps defect/issues for proper development prioritization
  * Issues can surface through SFDC support, GitHub Issues (Checkmarx-ltd and Checkmarx-ts)
* All commits must contain Azure DevOps WorkItems with which the change is associated

## Issue Management/Support
* Support is not provided to customers that did not engage PS for their implementation
  * Best effort basis is applied in this scenario
* As bugs are identified, the issue is added to the [Azure DevOps WorkItems board](https://dev.azure.com/CxSDLC/CxFlow/_workitems)
  * Originating source of the issue can be from SFDC support ticket, GitHub issue, Azure DevOps
  * Issues are consolidated to one location in Azure DevOps as an Issue
* All commits must contain Azure DevOps WorkItems with which the change is associated
* Support is handled according to the [operating model](https://checkmarx.atlassian.net/wiki/spaces/PTS/pages/1320747488/CxFlow+Operational+Model)

## Automated Testing
All new changes required to complete unit testing for new components.  A backlog item exists to complete the unit testing for the existing code base.
Automated Integration testing is a focus going forward, but is part of a separate repository for automated test suites.  This is a TBD.

## Release Management
* Docker - docker image is published under the checkmarxts github organization available at [https://hub.docker.com/r/checkmarxts/cxflow](https://hub.docker.com/r/checkmarxts/cxflow): 
**docker pull checkmarxts/cxflow**
* GitHub Releases - binaries (jar) are published to GitHub according to the release number and release descriptor
 **https://github.com/checkmarx-ts/cx-flow/releases/tag/<X.X.X>**
* Release descriptions are maintained in the 
* Automated Unit testing must be defined
* Automated Integration testing must be defined
  * Checkmarx integration
  * Jira Integration 
  * GitHub / GitLab / BitBucket Integration