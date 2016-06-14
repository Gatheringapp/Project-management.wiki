### Introduction
This document will explain firstly, what Continuous Delivery is and the benefits of it. Secondly it will specify actions required to implement and fully migrate to Continuous Delivery.

### What is Continuous Delivery?

Continuous Integration is a software development practice where members of a team integrate their work frequently, usually each person integrates at least daily - leading to multiple integrations per day. Each integration is verified by an automated build (including test) to detect integration errors as quickly as possible. Many teams find that this approach leads to significantly reduced integration problems and allows a team to develop cohesive software more rapidly.

Developers used to a long cycle time may need to change their mindset when working in a CD environment. It is important to understand that any code commit may be released to customers at any point. Patterns such as feature toggles can be very useful for committing code early which is not yet ready for use by end users.

### Benefits of Continuous Delivery

* **Accelerated Time to Market:** CD lets an organization deliver the business value inherent in new software releases to customers more quickly. This capability helps the company stay a step ahead of the competition.
* **Building the Right Product:** Frequent releases let the application development teams obtain user feedback more quickly. This lets them work on only the useful features. If they find that a feature isn’t useful, they spend no further effort on it. This helps them build the right product.
* **Improved Productivity and Efficiency:** Significant time savings for developers, testers, operations engineers, etc. through automation.
* **Reliable Releases:** The risks associated with a release have significantly decreased, and the release process has become more reliable. With CD, the deployment process and scripts are tested repeatedly before deployment to production. So, most errors in the deployment process and scripts have already been discovered. With more frequent releases, the number of code changes in each release decreases. This makes finding and fixing any problems that do occur easier, reducing the time in which they have an impact.
* **Improved Product Quality:** The number of open bugs and production incidents has decreased significantly.
* **Improved Customer Satisfaction:** A higher level of customer satisfaction is achieved.

### How Does Continuous Delivery Work?

Continuous delivery is enabled through the deployment pipeline. The purpose of the deployment pipeline has three components: visibility, feedback, and continually deploy.

Deployment Pipeline:
* **Visibility** - All aspects of the delivery system including building, deploying, testing, and releasing are visible to every member of the team to promote collaboration.
* **Feedback** - Team members learn of problems as soon as possible when they occur so that they are able to fix them as quickly as possible.
* **Continually deploy** - Through a fully automated process, you can deploy and release any version of the software to any environment.

![Continuous Delivery](https://upload.wikimedia.org/wikipedia/commons/thumb/c/c3/Continuous_Delivery_process_diagram.svg/731px-Continuous_Delivery_process_diagram.svg.png)