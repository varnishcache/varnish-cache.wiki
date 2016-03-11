# Synopsis

A facility for collecting and reporting test runs from remote machines.

# Why ?

The architectural overhead of Jenkins like setups is excessive compared to what we actually need.

This is an attempt to make a light-weight, in-tree solution for getting continuous-integration input from as many platforms as possible, via volunteer contributions of machine(-time).

# How ?

In the varnish-cache source tree, add a make target called
"report-test" which does something like:

        (
        make reporthead
        make distclean || true
        sh autogen.des
        make
        make tests
        ) | sendmail testreport@varnish-cache.org

The intent is that we can convince people with odd-ball platforms
to run cronjobs along the lines of:

        "git pull ; make report-test"

The received emails are parsed by a script and the most recent N 
reports are presented github-chronologically one line at a time,
something like:

    platform                     branch  commit    Status
    Linux 3.2.0 x86_64           trunk   655aade   OK
    FreeBSD 11.0-CURRENT amd64   trunk   655aade   c00054 v00010 r01823 
    FreeBSD 10.2-RELEASE amd64   4.1     32afe32   Build

The words in the Status field should be links to the relevant part of the logfile.

Clicking on the "platform" part should give to a history page for that platform (all contributing hosts)

Clicking on the "branch" part should give a history for that branch

... you get the idea.

