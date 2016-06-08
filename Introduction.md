### Introduction
This document will explain firstly, what Continuous Delivery is and the benefits of it. Secondly it will specify actions required to implement and fully migrate to Continuous Delivery.

### What is Continuous Delivery?

Continuous Integration is a software development practice where members of a team integrate their work frequently, usually each person integrates at least daily - leading to multiple integrations per day. Each integration is verified by an automated build (including test) to detect integration errors as quickly as possible. Many teams find that this approach leads to significantly reduced integration problems and allows a team to develop cohesive software more rapidly.

Developers used to a long cycle time may need to change their mindset when working in a CD environment. It is important to understand that any code commit may be released to customers at any point. Patterns such as feature toggles can be very useful for committing code early which is not yet ready for use by end users.

### Benefits of Continuous Delivery
* There is no need to make changes to the source code of the site or it’s templates to add a JavaScript tag.
* You can keep track of and organise tags to avoid duplication and mistakes.
* There is built-in debugging, testing and preview tools to make sure the tags you are adding do not adversely affect the site.
* You can use version control to keep track of changes and roll back changes if necessary.
* There are multiple levels of permissions to view, edit and publish tags.

### How Does Continuous Delivery Work?

Continuous delivery is enabled through the deployment pipeline. The purpose of the deployment pipeline has three components: visibility, feedback, and continually deploy.

Deployment Pipeline:
* **Visibility** - All aspects of the delivery system including building, deploying, testing, and releasing are visible to every member of the team to promote collaboration.
* **Feedback** - Team members learn of problems as soon as possible when they occur so that they are able to fix them as quickly as possible.
* **Continually deploy** - Through a fully automated process, you can deploy and release any version of the software to any environment.

![Continuous Delivery](https://upload.wikimedia.org/wikipedia/commons/thumb/c/c3/Continuous_Delivery_process_diagram.svg/731px-Continuous_Delivery_process_diagram.svg.png)