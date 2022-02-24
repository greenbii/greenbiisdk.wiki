# Welcome to the greenbiisdk documentation!
This documentation is for greenbii developers who wishes to integrate the greenbiisdk into their own application to make it part of the greenbii ERP ecosystem.
The SDK will give integrating application access to user's data 

## Getting Started
As a developer who has created an awesome product and will like to list your application in our app market you will need to firstly submit an app listing request on our developer portal `https://developer.greenbii.com`.

After review of your application, you will be notified via the provided email. The email will contain a link to enable you setup your developer account and begin integration.

## Requirement
This is a javascript sdk which encapsulates set of functions and logic to interact with the greenbii API hence, will only be applicable to web version of your application. It is expected that your application has a publicly accessible URL.

## Setting up your app
After you setup your developer account, login to your account to enable you setup. You will need to provide the following details for your application:
* App Name
* Description
* Base URL
* Logo

### App Name
This is the name with which your application will be identified. It will be used for search purpose across our platform hence, should not contain any description.

### Description
Describe the primary feature of your application and how it can help customers solve their business needs. These description should be precise, straight-forward and understandable. Avoid statements about your app comparison.

### Base URL
Your application will need to provide a publicly accessible URL to which the _access_token_ which will be generated from the greenbii to be sent to your application for SDK initialization. This URL is the first point of contact between your application and greenbii and should enable you handle authentication of your app users.

### Logo
The image that helps users identify your application. Should meet the following criteria:
* Should be a square image of 400x400, 250x250 or 800x800 
* Must be a transparent .PNG Image type
* Must not be more than 1MB in size

### Pricing
We understand that pricing varies accross different applications. The Developer dashboard allows the developer to setup different pricing plans to conform with the existing pricing plan of their application.
This will enable them determine the pricing plan greenbii users subscribed to for the determination of the features they'll be having access to.