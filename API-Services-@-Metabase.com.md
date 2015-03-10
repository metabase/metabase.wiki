# Overview

This document describes the APIs and functionality exposed by services.metabase.com. It is intended to offer dynamic functionality to the static www.metabase.com website which we will continue hosting from github pages as well as anything that all installations of metabase in the wild will connect to for shared functionality. 

# Services

## Contact Us forms
This endpoint will allow for the contact form on the website to be submitted and for metabase.com employees to access. The actual fields in the form will be tweaked with time, but the below is an expected starting point:
* Name
* Email
* Organization
* Phone Number (optional)
* Type - one of ["Information", "Support", "Training", "Hosting", "Press", "Jobs", "Other"]
* Text


## User Account Registration
This endpoint will allow for a user accounts that provide centralized functionality
### Register
This allows for a new user to be registered. 

Required Information (In POST)
* Name
* Email
* Organization
* Password

Recorded Information
* Registering IP
* createdAt (timestamp)

### Login
Required Information
* email
* password
Returns an auth token that can be used for future API calls

## Send email
This endpoint will let us end emails to users
Required Information (In POST)
* Recepient (must be a registered user)
* Auth token (must be a valid auth token for a registered user)
* Subject
* HTML Body
* Text Body

Recorded Information
* sentAt (timestamp)
* Status ["received", "sent", "failure", "rate limited"]

No rate limits to be set up initially, but would like to have the foundation in place in the event that we need it.

