## Releases

We are using the [Semantic Versioning specification](https://semver.org/) for our versioning methodology. This means:
* Once we deploy a specific version, it will not change. If for some reason, _2.0.0_ breaks the entire university website, we'll upgrade to _2.0.1_. 
* Our naming convention for our toolkit is _{major}.{minor}.{patch}_.
* The minor version will change when we add new, backwards compatible functionality. 
* The major version will change when we add new functionality that is not backwards compatible or if we remove existing functionality. 

## Toolkit paths

The toolkit has the following paths:

* ht<span>tps</span>://cdn.toolkit.illinois.edu/x <br>The latest major version. This is the recommended path for users that want new functionality without changing their HTML code. *Use this if you don't know which path to use.*
* ht<span>tps</span>://cdn.toolkit.illinois.edu/x.y <br>The latest minor version. This is the recommended path for users that want to work with a specific minor version but don't want to change their HTML code to get patch releases / bug fixes. 
* ht<span>tps</span>://cdn.toolkit.illinois.edu/x.y.z <br>A specific version. Use this if you are concerned about upgrades and will not change the website, or you are coding with the intent that specific bugs will be in the code. 
* ht<span>tps</span>://dev.toolkit.illinois.edu/latest <br>The latest development version. Use this if you are testing new features for an upcoming release. 

We may also deploy pre-release versions, like ht<span>tps</span>://cdn.brand.illinois.edu/toolkit/x.y.z-beta1

All the toolkit paths have the following:

* /toolkit.js
* /toolkit.css
* /examples/index.html <br>A site with toolkit examples.

For versions before 2.3, you should use the alternate domain "ht<span>tps</span>://cdn.brand.illinois.edu/toolkit"
* ht<span>tps</span>://cdn.brand.illinois.edu/toolkit/x
* ht<span>tps</span>://cdn.brand.illinois.edu/toolkit/x.y
* ht<span>tps</span>://cdn.brand.illinois.edu/toolkit/x.y.z
