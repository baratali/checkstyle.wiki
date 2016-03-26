**Travis:**

Travis is triggered by PullRequest, variable TRAVIS_PULL_REQUEST is set in a launch.

Travis call web service with ID of pull request (TRAVIS_PULL_REQUEST).


**Service:**

receive request, do authentication by some means

from TRAVIS_PULL_REQUEST receive all details of PR from github (link for clone).

get from github or cloned code, what files are changed.

get from changed files only "*Check.java" and generate checkstyle config.

Launch report generation by chekstyle-tester on master and on PR code.

compare reports by patch-diff-report-tool .

put result folder(s) to public location for users to browse.

new folder need to be clearly named to let user know where is his report (old reports should be removed).

**Non resolved issue**
It is not clear what configuration to use during execution. Each Check have a lot of options and we need to run Checkstyle with some options to test behaviour. Example of problem: https://github.com/checkstyle/checkstyle/pull/2686#issuecomment-163725113

What we can do:
- test at least default config (not all Checks have options)
- keep ready to use configs and test on the set of configs (time consuming)
- generate config from PR changes :) , crazy idea. But config is specified at UTs - https://github.com/liscju/checkstyle/commit/0b824e0ca62eaf6fe0f0a4f66991cba42b94156f#diff-6dc0e4032af1d856736e0109511b48e6R76
- if new option is introduced there should be two reports: 1) regression testing for mode as without new option 2) diff report with activated new option


**Attention: implementation should be done in such away to allow reuse diff generation on local PC (offline mode), but yes, all argument should be provided by user.**

Possible hosting:
https://aws.amazon.com/ec2/pricing/

Free hack:
we do Dummy project under checkstyle organization, Travis do push to this repository https://gist.github.com/domenic/ec8b0fc8ab45f39403dd with commit message that contains PR number, openshift do deploy of this project https://www.openshift.com/web-hosting/java.html?sc_cid=70160000000UJArAAO&gclid=CMyb25vH0ckCFUNhfgod2JoHdA that in reality will do what we need see description above (need to be investigated how we can manage deployment process, reports could take a lot of space).