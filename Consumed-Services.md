# Common Hosted Form Service (CHEFS)


# GC Notify
[GC Notify](https://notification.canada.ca/) is a notification system offered through the Government of Canada. It offers both email and text notifications based on customizable templates.

Upon receiving a request to the GC Notify REST API, templates are activated and sent to recipients specified in that request. These templates allow for injection of text. SPR uses that functionality to include links to submitted requests. 

## Pros
- The service is free.
- Maintaining the service is not our responsibility.
- Quick to set up and easy to use.

## Cons
- In compliance with organizational policies on personally-identifying information, any content injected into a template must be carefully scrutinized for information that may reveal information about an individual.

# Keycloak (Pathfinder SSO/Common Hosted SSO)
The Keycloak service offers authentication using the existing IDIR system within BCGov. Employees can log in to applications using their existing credentials. 

An in-house solution for React and Express applications has been created to more easily interface with Keycloak. Although it is still under development, the SPR project uses that solution to expedite Keycloak integration.

To use this service, developers must first obtain a client ID and client secret from the Keycloak service team. 

Read more about this service [here](https://digital.gov.bc.ca/bcgov-common-components/pathfinder-sso/).

## Pros
- No user info has to be stored within the SPR application.
- Risk for authentication transferred to existing service.
- One less credential for users to remember.

## Cons
- Documentation is sparse, outdated, and sometimes difficult to follow.
- Outside authentication complicates testing, especially when a testing account has not been provisioned.

# CSS API
A Common Hosted Single Sign On API exists for obtaining user information within a project's existing Keycloak realm. Keycloak users must apply for access to this service from within the Keycloak dashboard.

[A Swagger page](https://api.loginproxy.gov.bc.ca/openapi/swagger) has been created to facilitate its use.

Note that there are two steps when calling on this API service. 
1. Provide the client ID and secret given when applying for this service to an authentication route. This will return a token necessary for part 2.
2. Make the appropriate HTTP call to the API, providing that token from step 1. 

# Code Climate

# BCGov Backup Container

# JIRA API

