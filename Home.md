Welcome to the CovidCode-Service wiki!

# **CovidCode API**

## Technical Description

**Introduction**

This documentation describes the CovidCode-Service API and its purpose.

The CovidCode-Service is part of the backend system of the proximity tracing app. The PT-app has a main data backend and an authorization code generation backend (this service) with an associated user interface.<br>
Physicians can use the UI to generate a 12-digit authorization code for their infected patients. A patient can enter the code in his app to notify other app users, who were close enough for a possible transmission of the virus in the past few days since the first symptoms of the infection occurred.<br>
The 12-digit authorization code serves as security to ensure no other person than the infected patient can notify other app users.

#
**Installation**

Clone the repository with the provided github-url or download zip-File and make an import into your favorite IDE.
Set up Maven project. Download all dependencies by running Maven lifecycle goals ‘clean install’.
Make sure in advance that all required plugins are available i.e. Lombok, Docker, etc.

#
**Running the Application**

To start the service you can either configure a run configuration in your IDE or use the command line:<br>
<blockquote>mvn spring-boot:run -Dspring-boot.run.profiles=local</blockquote>

The service connects to a Postgres database on startup. It is possible to run a Postgres database service on a docker container. To do so the project source provides a docker-compose.yml file with a basic setup.
In addition, CovidCode-Service uses Keycloak as identity and access management service. Keycloak can also be configured and run on a docker container or even be mocked for testing.

#
**API**

The CovidCode-Service provides two REST API-Endpoints:
* /v1/authcode
* /v1/onset

<code>/v1/authcode</code> generates a 12-digit authorization code with the symptom date as input. To notify other affected users, the PT-app user has to enter the code in the app. Then the system verifies the code and on success immediately sends notification messages.

<code>/v1/onset</code> verifies the authorization code. It queries the database and checks for existence. For security reasons it is only possible to use the verification request for a specific code once. Therefore, on subsequent requests the same code will be invalid.

#
**Example Requests**
###### Authorization code generation:
<blockquote>
 POST /v1/authcode HTTP/1.1<br>
 Host: localhost:8113<br>
 Content-Type: application/json<br>
 Authorization: Bearer <i>jwt-token</i><br><br>
 Body:<br>
 <code>{ "onsetDate": "2020-01-01" }</code>
</blockquote>

###### Authorization code verification:
<blockquote>
 POST /v1/onset HTTP/1.1<br>
 Host: localhost:8113<br>
 Content-Type: application/json<br>
 Authorization: Bearer <i>jwt-token</i><br><br>
 Body:<br>
 <code>{ "authorizationCode":"123456545654" }</code>
</blockquote>

* Note: <i>jwt-token</i> is a placeholder for a valid jwt format.
#
**Technical Systems View**

![pts-app2](https://user-images.githubusercontent.com/65292624/81917352-5da6b300-95d5-11ea-93c0-a76a97c4f163.png)
