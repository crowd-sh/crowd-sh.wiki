# WorkMachine

## Introduction

What we have learned from crowdsourcing technologies such as Humanoid, CloudCrowd, ClowdFlower and etc. is that people want products which are not crowdsourcing. No one cares about crowdsourcing as a platform they one it one step removed. Can we help tag images, extract audio, can we fix existing faults in data and fix it? This is what becomes important to the customer.

## Integrations

As a way to build this I propose to initially build a database of curated open images. These images will be reviewed and tagged appropriately. They will be under a collection under license to anyone who wants access. This will be a site which will be updated regularily with collection of images. These open collections will be sold for a flat fee. To make this happen the collections need to be subdivided into multiple sections and categories.

## Worker

The first method of making it work is to have an app which lets people curate these images. This should be a cursory treatment. But one of the main things to do is have an Android app where the worker can do the work. This work should just directly interface with DynamoDB and get the work directly. DynamoDB should also serve as the backbone of the worker reputation. 

Basically this should happen:

	• Run the workflow
		○ Connect this workflow to a DynamoDB which contains the actual data.
		○ When assigning to a worker check their reputation.
		○ Reputation is calculated whenever they submit.
		○ A new review task is created. These are higher in the queue.
		○ The workflow engine should have an API which is hit and stores the relavant information.
	• Android/iOS/Web apps connect to the workflow.
		○ The app should get the url to access from a service discovery endpoint. 
		○ Login should happen through Facebook (Cognito should be used?)
		○ Use Paypal to get user's email information
			§ Store it in Dynamo
		○ Have a page for work rejected and accepted
	• Have a task which sends out the payments once a week
