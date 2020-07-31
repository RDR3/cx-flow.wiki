# CxFlow
[[/Images/cxLogo.PNG]]
## What is it?
CxFlow is a springboot application that can run anywhere Java is installed. CxFlow glues together Checkmarx CxSAST, CxSCA, and CxOSA scans with feedback to issue tracking systems via webhooks triggered by SCM events. CxFlow can also run as a CLI tool embedded in CI/CD pipelines. 

## Quick Start
This quick start guide describes how to trigger a CxSAST scan on a Pull Request and a Push to a protected Github branch. Pushes to a protected branch will create GitHub Issues from the scan results.

Requirements:
1. Create a folder called CxFlow
1. Into this folder, download the latest CxFlow .jar for JDK8
<br>https://github.com/checkmarx-ltd/cx-flow/releases
<br>**Note** This guide is using CxFlow version 1.5.4, if you download another version, input your version in the command below
1. In the folder create a file titled application.yml
1. Add the text below to the application.yml file replacing any values enclosed in ###\<\>### with your appropriate value 
<br> Under the Checkmarx heading, you should enter your service account's username, password, and confirm the base-rul. Under the Github heading please enter your token and web-hook token if you have entered a value other than this guide's 12345. Finally, enter another port if you are using a port other than 8982.
<br>**Note** This .yml file is for CxSAST version 8.9. Navigate to the 9.0 link on the side bar ->
<br>**Note** The client-secret value included here is the correct value for CxSAST and is not actually a secret value. It is the OIDC client secret used for API login to Checkmarx.

```
server:
  port: 8982
logging:
  file: flow.log

cxflow:
  bug-tracker: GitHub
  bug-tracker-impl:
  - GitHub
  branches:
  - master
  filter-severity:
  filter-category:
  - SQL_Injection
  - Stored_XSS
  - Reflected_XSS_All_Clients
  filter-cwe:
  filter-status:
  #   - Urgent
  #   - Confirmed
  #mitre-url: https://cwe.mitre.org/data/definitions/%s.html
  #wiki-url: https://custodela.atlassian.net/wiki/spaces/AS/pages/79462432/Remediation+Guidance
  codebash-url: https://checkmarx-demo.codebashing.com/courses/

checkmarx:
  username: ###<username>###
  password: ###<password>###
  client-secret: 014DF517-39D1-4453-B7B3-9930C563627C
  base-url: ###<CxSAST url or http://localhost>###
  team: \CxServer\SP\Company
  url: ${checkmarx.base-url}/cxrestapi
  #WSDL Config
  portal-url: ${checkmarx.base-url}/cxwebinterface/Portal/CxWebService.asmx
  sdk-url: ${checkmarx.base-url}/cxwebinterface/SDK/CxSDKWebService.asmx
  portal-wsdl: ${checkmarx.base-url}/Portal/CxWebService.asmx?wsdl
  sdk-wsdl: ${checkmarx.base-url}/SDK/CxSDKWebService.asmx?wsdl


github:
  webhook-token: 12345
  token: ###<githubtoken>###
  url: https://github.com
  api-url: https://api.github.com/repos/
  false-positive-label: false-positive
  block-merge: true
```
1. If following this guide for demo purposes, you can use ngrok to generate a resolvable address for your CxSAST manager. This guide includes ngrok in its examples
    1. Download ngrok from https://ngrok.com/download and unzip to the CxFlow folder
    1. Start ngrok on port 8982 by opening CMD and entering the following command:
```
ngrok http 8982
```
1. Create an account at www.github.com
1. Create a public repository titled CxFlowGithub
1. Import code from your favorite small demo codebase on github. This guide will use <br>https://github.com/psiinon/bodgeit
1. Create a token by clicking on your profile in upper right corner > settings
    1. Click Developer settings > Personal Access Tokens > Generate New Token
    1. Give the token a name, for example cxFlow-minimal, and both repo:status and public_repo scopes. 
    1. Ensure "Issues" are enabled on the project Settings > Options > Features > Issues
[[/Images/guide1.png|Example name and scope for GitHub token]]
    1. Copy this token and keep it safe. It should be posted into the token \<\> of the application.yml
1. Once the .yml is completely filled out, start CxFlow in webhook mode by opening CMD prompt/shell, navigate to your CxFlow directory (created above) and entering the following, after updating the path\to\CxFlow folder:
```
java -jar cx-flow-1.5.4.jar --spring.config.location="<path\to>\CxFlow\application.yml" --web
```
1. Create a webhook by selecting your profile and selecting the repo you just created
    1. Navigate to Settings > Webhooks > Add Webhook and fill in the details
        1. Payload URL: ngrok example: http://4d91e7ed.ngrok.io
        1. Content type:  application/json
        1. Secret: Webhook token from .yml file, in this example 12345
        1. Select Events:  Pull Requests, Pushes
    1. Click Add Webhook, there should be a checkmarx next to the hook name now
1. Open your IDE of choice. This demo will use IntelliJ
    1. Check out code using Check out from Version Control, input the URL for your repo example:
<br>https://github.com/\<username\>/CxFlowGithub
    1. Open README.md and add a line, example: CxFlowMasterPush-Test1
    1. Commit to local git repo and push to origin with comments by clicking the following: VCS > Git > Commit File enter a message like CxFlow push to a protected branch
    1. Click commit and push
    1. Click Push and enter Github credentials on popup. Username is your username, password is the token you created above.
1. Navigate to the Checkmarx web portal. You should see a new scan in the CxSAST queue
<br>Notice the project name is the RepoName-Branch
<br>Notice the team is the Github organization. This is set by the team line in the .yml file. It auto creates a team if it does not exist. This can be overridden in the config file with the multi-tenant setting. Please see the CxFlow configuration page for more information.
1. When the scan finishes, you should see issues on the Issue tab of your Github repo https://github.com/\<username\>/CxFlowGithub/issues
1. Examine the following issue CX SQL_Injection @ roost/basket.jsp [master]
1. Open the Checkmarx link and examine the finding
1. We will now trigger CxFlow from a Pull Request to a protected branch, from branch security-fix to master
1. Open IntelliJ and create a new local branch called security-fix VCS > Git > Branches > New Branch
1. Type security-fix and click ok
1. Open basket.jsp under the root folder and replace lines 53-55 with the following
```Java
//Statement stmt = conn.createStatement();
//Security Fix
PreparedStatement preparedStatement = con.prepareStatement(sql);
try {
//ResultSet rs = stmt.executeQuery("SELECT * FROM Baskets WHERE basketid = " + basketId);
String sql = "SELECT * FROM Baskets WHERE basketid =?");
preparedStatement.setString(1, basketId);
ResetSet rs = preparedStatement.executeQuery();
```
1. add the following to line 7 to import the correct package
```Java
<%@ page import="java.sql.PreparedStatement" %>
```
1. Save the file, commit to the local repo and push to origin:
    1. File > Save All
    1. VCS > Git > Commit File and add commit message like added prepared statement on line 55
    1. Click Commit and Push, then Push
1. Navigate to Github
    1. Navigate to Pull Requests
    1. Click Compare and Pull Request > Create Pull Request
    1. Alternatively you can create the pull request through the IDE. In IntelliJ click VCS > Create Pull Request
1. In Github there will be some checks that have not finished yet - Checkmarx Scan
1. In the Checkmarx web portal there will be a new CxSAST scan where the project name is RepoName-Branch
    1. Once the scan finished you can see the post in the Github merge pull request comments with all the vulnerabilites found
    1. The basket.jsp SQLi is gone
    1. Click Merge Pull Request > Confirm Merge to accept the risk CxSAST has posted in the comments
1. After confirming the pull request, there will be a new CxSAST scan in the Checkmarx web portal for the master branch
1. In Github Issues there will be one fewer vulnerability
1. In the Checkmarx web portal, the CxFlowGithub-master project will now have both solved and recurrent issues. 