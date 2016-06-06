# Grades Wiki

This is the official Wiki for Grades Web Application.

## Grades User Guide

This guide aims to get users up and running with using Grades. Detailed user guide will be presented for each main category of users (for example: students, administrators, professors). Keep in mind that this is a use-case aimed user guide. For a more technical approach to what Grades is, read the [Documentation](http://students.info.uaic.ro/~ovidiu.pricop/index.html).

To consult the Grades development progress log, please go to [Grades Development Log](http://students.info.uaic.ro/~ovidiu.pricop/raport-activitate.html).

### Authentication

Each user must authenticate via one of the supplied providers. 
To authenticate, go to Grades Home (LINK) and click the "Authenticate" button. You will be redirected to one of the available social credential providers where you can enter your authentication details and authorize Grades to access basic information about your account.
After successful authentication with the social provider, you will be redirected to the registration page or your assigned dashboard, depending on whether your account is complete or not.

### First time using Grades

If this is your first time using grades, after authenticating, you will be required to complete your account registration.
Firstly, you will need to enter your assigned faculty identity. You can find out your faculty identity by contacting a faculty representative. Your faculty identity needs to be configured by an administrator prior to using it. 
The the faculty identity gives you permissions to access various application components, so associating a faculty identity to your account is an essential step in order to effectively use the application.

The faculty identity will be an email address. To confirm that you are the owner of that email address, you will need to enter a 6-digit confirmation code which you will receive by email, shortly after submitting a "Register identity" request. If you did not receive the email, you can submit a "Register identity" request again to receive a new confirmation code.

If you submitted a valid confirmation code, your account will be confirmed and associated with the supplied faculty identity and the rights associated with it.

You can watch the first part of the [following video](https://www.youtube.com/watch?v=D1IwnlWJ0QE&feature=youtu.be) to see a new account registration example.

### Grades for Administrators

If you are an administrator, after authentication, you will be redirected to your Dashboard. Administrators usually have the following rights, which can vary, based on what permissions you were given as an administrator, when your account was configured:
* add new roles to the application
* add new registrations to the application

You can watch the second part of the [following video](https://www.youtube.com/watch?v=D1IwnlWJ0QE&feature=youtu.be) to see an example of an administrator workflow.

#### 1. Roles

Roles are a prerequisite for Registrations. Roles are simple components that specify what a user is allowed to do in terms of which application resources he/she is allowed to access. Configuring a new role involves the following steps:

1. Specify the title of the role (the role title needs to be unique across all other already-configured roles);

2. Specify the actions which the new role is allowed to take on the application's resources (the actions are composed of a verb and a resource and each one has a special meaning inside the application - more info can be found in the register role form).

#### 2. Registrations

Registrations are the mechanism through which an authenticated user is assigned permissions to use the application. Every account, in order to use the application, needs to have an associated Registration. When registering a new user, you actually create a faculty-associated identity for a new user. Creating a Registration involves the following steps:

1. Specify the faculty identity of the new user (an email address which will be used to confirm that the user who claims to have the specified faculty identity is, indeed, the owner of that faculty identity);

2. Specify the roles associated with the faculty identity (the roles will give the user with the associated identity permissions in the application);

3. Specify the faculty statuses associated with the faculty identity (the faculty statuses will be used for the sole purpose of redirecting the user to the web application pages that are suitable for his position: student, professor, developer, etc.).





