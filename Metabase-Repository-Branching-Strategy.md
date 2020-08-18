## Branching Strategy:
1) All bug fixes go into last `release-0.XX.x` branch. If the bugfix requires a dependency upgrade, do it on the `release-0.XX.x` branch with your code change. If it's a "nice to have", the dependency upgrade goes into `master`.
2) Regularly merge `release-0.XX.x` back into `master` (weekly?)
3) Refactoring, new features, test improvements, UX polish changes all go into `master`

### Why? 
*Bug fixes on a release branch?*

So we can cut bi-weekly bug fix patches without worrying about things that might break the build or otherwise change the user experience such that someone might not want to deploy a new build.

Users upgrading to patch releases shouldn't be at risk of anything breaking, so unnecessary dependency upgrades should not happen in a patch.

*Regularly merge release back into master?*

So that any bug fixes that conflict with master get merge conflicts sorted and that master has all the new code at once. This allows us to notice when different changes result in odd bugs cropping up by having master constantly on stats.

*Refactoring, etc goes into master?*

So that all new work gets merged to master asap, and we see what it looks like on master
