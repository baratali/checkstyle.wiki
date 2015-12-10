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

