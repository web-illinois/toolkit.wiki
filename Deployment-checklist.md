This is the process for releasing a new version of the toolkit.

In the release branch:

* Make sure visual tests have been updated
* Make sure all unit tests have been run and have passed
* Make sure all accessibility tests have been run and have passed
* Update the `package.json` file with the new version number
* Update the `CHANGELOG.txt` file with release information
* Commit all changes

In the main branch:

* Merge changes from the release branch
* Merging the changes to main will trigger the major version deploy. Confirm this action succeeded. 
* Commit changes and tag the commit with the release version. 
* Creating the tag will trigger the minor and patch version deploy. Confirm this action succeeded. 

In the develop branch:

* Merge changes from the main branch
* Commit all changes

After the release:

* Add release information to the wiki
* Send a release announcement email to the toolkit mailing list
* Update Codepen to use the new release version
* Update the builder

If anything goes wrong with the deploys:
* Re-run the deploy by clicking on the "Re-run all jobs" button. 
* Run the deploy_production_workflow workflow by choosing it and click the "Run workflow". You will be prompted to choose the branch and enter the version number. You will need to run this for each deploy you are doing (major, minor, patch). 

