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

# Implementation of Continuous Delivery

## Step 1: Architecturally Significant Requirements 

To practice continuous delivery effectively, software applications have to meet a set of Architecturally Significant Requirements (ASRs) such as deployability, modifiability, and testability. These ASRs require a high priority and cannot be traded off lightly anymore.

## Step 2: Tools for Automation 

Continuous delivery takes automation from source control all the way through production. There are various tools that help accomplish all or part of this process. These tools are part of the deployment pipeline which includes continuous delivery. The types of tools that execute various parts of the process include: continuous Integration, application release automation, build automation, application lifecycle management.

Below are the steps that will be carried out to set up the tools:

1. Writing Architecturally Significant Requirements (ASRs)
1. Bamboo installation and initial setup 
1. Google Analytics standard ecommerce tracking 
1. Google Analytics event tracking 
1. Custom scroll tracking tag 
1. Custom outbound link tracking tag 
1. Custom YouTube video tracking tag 
1. Custom file download tracking tag 

## Bamboo Installation and Initial Setup
 
1. Alligator Storage need to setup a Google Tag Manager (GTM) account here https://tagmanager.google.com/?hl=en#/admin/accounts/create (you will need to have a Google Apps account)
2. Enter an account name, optionally select the checkboxes to enable sharing data anonymously with Google and others and click Continue.
3. Enter a container name when prompted in the Setup Container dialog, select the container for Web and click Create.
4. Review the Terms of Service and click “Yes” if you agree to those terms.
5. When your new container first loads, you will be prompted with the container
installation code snippet mentioned earlier. Copy this code.
6. Instruct your developers to add this code snippet just after the opening
<body> tag of every page of the website.
7. Whilst the developers are doing this, Alligator Storage need to click continue
on the website in the bottom left of the container code popup.
8. Click on “Accounts” in the top navigation.
9. Click on the three dots next to your account name, then click on “User
Management”
10. Click the red “New” button to add a new user to your account.
11. In the “Email” field type “seo@gatheringapp.io”.
12. Under the “Container Permissions” section you should see the name of your
newly created container. Click on the dropdown and change the permissions to “View, Edit, Delete, and Publish”.

## Google Analytics Pageview Tracking Tag and Migration 

When moving a site over to use Google Tag Manager that has an already existing GA implementation we need to migrate it without causing any disruptions with the data collection in Google Analytics. Here is the process we will follow when migrating:
1. We will create a new property in Google Analytics. This will be a temporary property for testing, which can be deleted after the migration is complete.
2. Next we will implement a Google Analytics pageview tag via Google Tag Manager using the new test property ID.
3. Then we will refine the implementation until the test property replicates the existing Google Analytics implementation.
4. Lastly, at the same time we do these two things:
a. Remove all existing GA code from the website.
b. Switch the property ID in the GA tags for Google Tag Manager from
the test property to the existing property.

## Google Analytics Standard Ecommerce Tracking 

Whilst this is not currently implemented on the site, we recommend to implement Google Analytics ecommerce tracking. This will allow us to track sales on the site. The code to do this needs to be added on the order confirmation page customers are sent to after they have placed an order, it will need to contain all the information about their order that will need to be pulled from the site’s data. To implement tracking like this, Google Tag Manager supports something called the data layer. This is basically a JavaScript array that contains and stores information that will then be sent to the Google Tag Manager container. After it is sent to the container we can then do something with that information, such as sending it to Google Analytics as a custom dimension or for ecommerce tracking. The script will need to be added above the Google Tag Manager container script.

You can find more information on implementing this in the Google article here. You will notice in the article that it is dataLayer.push, we do not need this as this is only necessary if there is already an existing dataLayer set up and we want to append to it. Once this has been implemented please let us know so we can set up Google Tag Manager to send this information to Google Analytics.
