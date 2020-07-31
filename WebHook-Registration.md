* [Namespace WebHooks](#webhook)
* [GitHub](#github)
* [GitLab](#gitlab)
* [Azure Devops](#azure)
* [Bitbucket Server](#bitbucketserver)
* [Bitbucket Cloud](#Bitbucketcloud)


The url/endpoint for all webhook registrations are as follows:
<br>http://cxflow | https://cxflow 
<br>http://cxflow/cx | https://cxflow/cx 
<br>/cx is an applicable context that can be used, but the default / root context will
<br>**Note** replace cxflow with end point/port that you are running the webservice (i.e. localhost:8080)

## <a name="webhook">Namespace WebHooks</a>
WebHooks can be registered at the namespace level (Organization in GitHub, Group within GitLab, Team in Bitbucket).  This will apply the WebHook configuration globally for all Repositories underneath within the hierarchy.

## <a name="github">GitHub</a>
<br>When registering the webhook in GitHub, ensure the application/json Content type is selected.  Form URL Encoded is not supported. 
<br>The secret must be the pre-shared token that the CxFlow webservice is using to validate and authenticate requests.
<br>The supported events are Pull Request, which will by default produce feedback within the pull request itself, and Push Event, which will execute the desired bug tracker implementation. 
<br>Starting with version 1.6.0, Branch or tag deletion events are supported and will delete corresponding projects in CxSAST when scanned branches are deleted (which is frequently done after a pull request is successfully merged).
[[/Images/webhookGithub.png|Example of GitHub webhook registration]]

## <a name="gitlab">GitLab</a>
[[/Images/webhookGitLab.png|Example of GitLab webhook registration]]

## <a name="azure">Azure Devops</a>
<br>Azure DevOps requires a different endpoint for Pull and Push events due to the fact the payload and headers cannot be differentiated. 
  * When registering Pull Create Events, use http://<cxflow>/ado/pull 
  * When registering Push Events, use http://<cxflow>/ado/push 
**Note** Only Push/Pull Create events are currently supported. Token should be sent as Basic Authentication Header.

## <a name="bitbucketserver">Bitbucket Server</a>
Similar to cloud, but requires a shared secret field, which is used to sign/authenticate the request.

## <a name="bitbucketcloud">Bitbucket Cloud</a>
Bitbucket cloud does not support a shared key/secret for digitally signing and verifying the request, so we require the token paramater to be passed:
<br> example: http://cxflow?token=XXXXX)
<br>XXXX is the pre-shared token that the CxFlow webservice is using to validate and authenticate requests.


