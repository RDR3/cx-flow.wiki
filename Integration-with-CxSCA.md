CxSCA scans can be triggered based on WebHooks using CxFlow. 
For instructions on registering CxFlow to WebHook, refer to [WebHook Registration](
https://github.com/RDR3/cx-flow/wiki/WebHook-Registration).
<br>**Note Once this wiki moves to checkmarx-ltd the link above needs to be adjusted and this note can be deleted**

## Adding the CxSCA Configuration
Select the vulnerability scanner by adding the following property to the CxFlow section. You can choose to trigger a CxSAST scan a CxSCA scan or both. The example below has been set to trigger both CxSCA and CxSAST.

`enabled-vulnerability-scanners:`
> `- sca`

> `- sast`

[[/Images/SCA1.png|YML example demonstrating enabled vulnerability scanners]]

In addition, add a CxSCA section with the following properties:

`sca:`

> `appUrl: [https://sca.scacheckmarx.com](https://sca.scacheckmarx.com)`

> `apiUrl: [https://api.scacheckmarx.com](https://api.scacheckmarx.com)`

> `accessControlUrl: [https://platform.checkmarx.net](https://platform.checkmarx.net)`

> `tenant: your tenant name`

> `username: userxx`

> `password: pasxx`

[[/Images/SCA2.png|YML SCA example]]

## Opening Tickets in Jira
CxFlow can open Jira tickets according to the CxSCA scan results.
Currently, CxFlow opens a limitation per vulnerability severity found in a package.

**+++ The section below is till under development +++**

CxFlow opens a separate ticket for each vulnerability type found in a package of a specific project.

The ticket is structured as follows:
<Severity> Risk Vulnerability:  <**vulnerabilityId**> in <**package name and version**> @ <**Repo.branch**>

CxFlow SCA scans Jira's tickets based on both **vulnerabilityId & PackageId**.

This means that each vulnerabilityId with a different packageId has its own ticket.

The following correlation exists between pull requests processed via GitHub and Jira:

[[/Images/SCA3.png|GitHub pull request summary example]]

* **Red section**: There are two vulnerabilities, each with the same Id, but each one has a different package. Therefore two matching tickets are expected on the Jira side.
* **Blue section**:There are four vulnerabilities, each with a different Id, but each one has the same package. Therefore four matching tickets are expected on the Jira side. 

Jira ticket example:
[[/Images/SCA4.png|Jira ticket example]]