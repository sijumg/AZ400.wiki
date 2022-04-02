https://www.freshbrewed.science/devops-stategery-iac-pipelines/index.html

Next, in our development pipeline we can grab those settings in a CD stage via Managed Variables. Because they are pulled in at deployment time, we can be sure the latest values are used.  That is, if the IaC pipeline is fired, it will update the key vault and anytime the dev CD pipeline runs, those latest values will be used.

Further, we can actually chain CD pipelines to launch multiple variants of the same infrastructure for multiple environments.  Below we can see how we can link stages with different settings: