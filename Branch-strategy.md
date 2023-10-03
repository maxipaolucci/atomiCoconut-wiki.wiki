- **master**: production branch, it is linked to production AWS app. Whenever we push changes here, these will be deployed to production via TravisCI pipeline.
- **testing**: testing branch, it is linked to testing AWS app. Whenever we push changes here, these will be deployed to production via TravisCI pipeline.
- any other branch: are feature branches. Must be created from testing branch. Push to this branches will trigger travisCI pipeline but will not deploy to AWS.

The idea is to create features branches from testing branch, once the feature is done and successfully rebased with testing it can be merged to testing (--ff-only).

After testing the app (testing deployment), if all good we can rebase testing with master and merge testing to master (--ff-only)

From here to work in a new or existing feature branch again, we can go to testing, rebase master, go to the feature branch (rebase testing if it is an existing branch) and start developing again.

Something like the following image but testing instead of develop
![](https://miro.medium.com/max/2000/1*tnvRls6Dg7vFt0zGdtfu_w.png)
