## Branches

* **main**: this is the latest code. If there is a patch, it will most likely be a branch that comes from main. 
* **develop**: this is the code that is going to be the next release. It will be merged to main. 
* **components/xxxxxxx**: this is work on a specific component. This may or may not be in the next release. 

## Development

When you are done working on code that is planned to go to the next release, merge that code to the develop branch. This will update the /dev/ code on the AWS server. You will need a code review or administrator access to bypass code review. 

**Do not deploy code to the develop branch that is not going to the next release.** 

## Beta Testing

When you are ready for beta testing, first make sure all the code has been pushed to the develop branch. Mark the code in the develop branch with a "vx.y.z-betaX" release with the same tag name. Use the format from [the Semantic Versioning specification](https://semver.org/). This will deploy the code matching the release on the AWS server. Do not reuse release names or tag names. Make a note in the wiki saying the new pre-release is done. 

You may deploy code from a branch outside develop by releasing it as a "vx.y.z-featureX" with a matching tag name. However, please talk with the team before doing this. Do not reuse release names or tag names.

## Production

When you are ready to deploy to production, create a pull request from develop to main. Then, mark the code in the main branch with a "vx.y.z" release with the same tag name. This will deploy the code matching the release on the AWS server, and it will also overwrite the major and minor version. Do not reuse release names or tag names.

Once you have done this, 
* Make a note in the wiki saying the new release is done. 
* Create codepens from the develop to the new release if you are updating a major or minor release. 