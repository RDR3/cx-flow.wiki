# CxFlow
[[/Images/cxLogo.PNG]]
## What is it?
CxFlow is a springboot application that can run anywhere Java is installed. CxFlow glues together Checkmarx CxSAST, CxSCA, and CxOSA scans with feedback to issue tracking systems via webhooks triggered by SCM events. CxFlow can also run as a CLI tool embedded in CI/CD pipelines. 

## Quick Start
This quick start guide describes how to trigger a CxSAST scan on a Pull Request and a Push to a protected Github branch. Pushes to a protected branch will create GitHub Issues from the scan results.

Requirements:
1. Create a folder called CxFlow
1. Into this folder, download the latest CxFlow .jar for JDK8 
https://github.com/checkmarx-ltd/cx-flow/releases
1. This guide is using CxFlow version 1.5.4, if you download another version, input your version in the command below
1. In the folder create a file titled application.yml
1. Add the text below to the application.yml file replacing any values enclosed in ###\<\>### with your appropriate value
1. Create an account at www.github.com
1. Create a public repository titled CxFlowGithub
1. Import code from your favorite small demo codebase on github. This guide will use https://github.com/psiinon/bodgeit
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
