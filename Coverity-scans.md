_intended audience: Varnish developers_

We run the Coverity on the master branch. This is an online tool, free for open-source software, that does static code analysis. Per their qoutas, it is run weekly from the VS jenkins server.

You have to have a coverity user account and be added to the project to receive alerts. Alerts are for the most part kept to members of the core team.

Links:
* https://scan.coverity.com/projects/varnish
* https://jenkins.varnish-software.com/job/varnish-master-coverity-upload/ (will be 404 unless you have access)