**Travis:**

Travis is triggered by PullRequest, variable TRAVIS_PULL_REQUEST is set in a launch.

Travis call web service with ID of pull request (TRAVIS_PULL_REQUEST).


**Service:**

receive request, do authentication by some means

from TRAVIS_PULL_REQUEST receive all details of PR from github (link for clone).

get from github or cloned code, what files are changed.

get from changed files only "*Check.java" and generate checkstyle config.

Launch report generation by chekstyle-tester on master and on PR code.

compare reports by ashm  tool.

put result folder(s) to public location for users to browse.

new folder need to be clearly named to let user know where is his report (old reports should be removed).

**Attention: implementation should be done in such away to allow reuse diff generation on local PC (offline mode), but yes, all argument should be provided by user.**

Possible hosting:
https://aws.amazon.com/ec2/pricing/

Free hack:
we do Dummy project under checkstyle organization, Travis do push to this repository https://gist.github.com/domenic/ec8b0fc8ab45f39403dd with commit message that contains PR number, openshift do deploy of this project https://www.openshift.com/web-hosting/java.html?sc_cid=70160000000UJArAAO&gclid=CMyb25vH0ckCFUNhfgod2JoHdA that in reality will do what we need see description above (need to be investigated how we can manage deployment process, reports could take a lot of space).