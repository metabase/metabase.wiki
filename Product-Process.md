

## Working with Issues:

Issues should be named (or re-named) to reflect the top level feature or bug they tackle. A github issue is the primary place to store information about the context, and current thoughts regarding a feature or bug. All conversation regarding issues should happen in the issue or referenced wiki pages.

Sensitive issues that should not be discussed in public (read: security issues) should be discussed via email or slack with the maintainers.


### Bugs

All bugs should have a priority *P1*, *P2*, *P3*

*P1* should be used sparingly and should signify an extremely important bug that affects a significant 
number of users. *P2* is a significant bug that impacts user functionality for a significant number of users. *P3* bugs are bugs that can linger without damaging the product, and will be fixed as time allows

It’s expected that ~10% of bugs will be P1 and 30-40% will be P2.

P1 bugs should be scheduled immediately if technically feasible. A P1 bug that is fixable with moderate work today should be scheduled immediately by definition. If it’s not important enough to be scheduled in the current or next milestones, it must not actually be P1 and should be marked P2. 

In very rare cases (eg. critical security issues or showstopper bugs), a bug can be marked *Hotfix* indicating it should go out immediately.

### Features

A feature issue is either assigned to a near-term milestone or is effectively in a backlog. Any feature dependencies should be explicitly spelled out in the issues.

Any feature on a milestone further out than the current one or the next one should be considered tentatively scheduled

Feature issues should be tagged as Improvements, Features or Feature Concepts by a maintainer. 
Improvements are fully self contained and described in an issue and are expected to be implemented directly. 

#### Features 

Features are improvements that will require a dedicated design (product, interaction visual and/or technical design). All conversation regarding the feature should occur in the issue. Depending on the complexity of the feature and it's impact on other portions of the application, a design doc might be required.

#### Feature Concepts

Feature Concepts are complicated partially fleshed out improvements
They may spawn other features or improvements as either pre-requesites or side effects
They almost certainly require a design doc or in-depth conversation on the issue
Any significant decisions should be signed off on by a maintainer. A working PR is no guarantee they will be merged, especially for complicated Feature Concepts that have significant impact on other areas of the product.



## Milestone Principles:

Milestones should be done 3 in the future and should encompass approximately 1 month of work. 

Features or P1 bugs should not be removed from the current or next milestone without consultation with anyone informed the bug/feature was “on deck” including the reporter or any stakeholders. It may need to be bumped to the next minor milestone if not finished in time.

The presence of a feature in a milestone is an intention to work on the feature/bug not a promise to fix it in that time frame.


## Prioritization Framework:
TBD