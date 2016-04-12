## Release time schedule (rough)

* The merge window for a new release is usually around a month.
* At the end of the merge window, the first beta release will be tagged.
* The beta release starts a 14 day long beta period. This may be extended if the betas needed significant improvement.
* Minor (forgotten) patches may be added early on in the beta period. No code changes towards the end of the period.
* Usually there are 2-3 betas before a release.

On some occasions technology preview (tp) releases have been made. These are pre-beta and for the early adapters.

## Source release steps

* If you use multiple git checkouts, make sure you do a "git pull" initially so you don't miss any commits pushed elsewhere.
* Update doc/changes.rst, and add a new section for the new release.
* Run "rst2html --halt=2 changes.rst >> /dev/null" to detect syntax errors before commiting. (they will fail make distcheck)
* Writing a changelog that is both exact and understandable for non-devs isn't easy. Consider running the draft by #varnish-dev and get feedback.
* Update configure.ac with the new version number.
* Commit these to files under a "Preparing for y.x.z release" message.
* Do a complete rebuild and distcheck: "./autogen.sh && make distcheck"
* Push the changes, and make sure that the jenkins jobs (both source and packaging) build successfully.
 https://jenkins.varnish-software.com/view/VC-4.1/
* If all jobs pass, you are ready to tag the release.
  "git tag -a varnish-x.y.z" with commit message "Releasing x.y.z."
  "git push --tags"
adding such a tag does not alter the commit id, so you can use the files already made in jenkins.
* Download the release tarball from the right -src job in jenkins and use that from now on.
* Add the tarball to repo.v-c.o:
  "scp varnish-x.y.z.tar.gz repo.varnish-cache.org:/srv/repo.varnish-cache.org/www/source/"
  ssh to repo.v-c.o and do "sha256sum varnish-x.y.z.tar.gz >> SHA256SUM" in the source/ folder.
* Make sure that the tarball is world readable. "chmod 0644 varnish-x.y.z.tar.gz"
* Make a GPG signature of SHA256SUM with the repo GPG key. Put the signature file back as SHA256SUM.gpg in the source/ folder. This is done on a different server (script in ~lkarsten) and not documented publicly.
* Add the new release version number to trac:  https://www.varnish-cache.org/trac/admin/ticket/versions
* Add the release to www.varnish-cache.org. Log in on  https://www.varnish-cache.org/user/.
* click the wrench in the top left corner. In the new menu: "Add content" => "Release".
  fill out the fields as best as you can. Use HTTPS towards repo.v-c.o in the source link.
* Send announcement email to varnish-announce@. Email should contain link to the tarball and a link to the changelog.
you'll need to approve the post here:  https://www.varnish-cache.org/lists/mailman/admindb/varnish-announce

## Deploying packages

We currently make official packages for 64bit EL6 and EL7, as well as a set of Ubuntu and Debian releases.

This is done from an assorted set of jenkins jobs, which uses mock (for el6/el7) and sbuild + chroots for the ubuntu/debian builds.

* Make sure that the artifact file names are correct on el6/el7 jobs.
 https://jenkins.varnish-software.com/view/VC-4.1/job/varnish-4.1-rpm-el6/
 https://jenkins.varnish-software.com/view/VC-4.1/job/varnish-4.1-rpm-el7/
* Run the varnish-4.1-rpm-deploy job. This will collect artifacts from el6/el7 jobs, sign them and upload them to the repository.
 https://jenkins.varnish-software.com/view/VC-4.1/job/varnish-4.1-rpm-deploy/
* Most likely you need to rebuild the Debian/Ubuntu? jobs to get non-snapshot ("+daily") file names.
 https://jenkins.varnish-software.com/view/VC-4.1/job/varnish-4.1-deb-debian-wheezy-amd64/
UPSTREAMVERSION=4.1.1 , DEBVERSION=1. (4.1.1-1)
* Run the varnish-4.1-deb-deploy job to upload the resulting files to the repository.
 https://jenkins.varnish-software.com/view/VC-4.1/job/varnish-4.1-deb-deploy/

All done!