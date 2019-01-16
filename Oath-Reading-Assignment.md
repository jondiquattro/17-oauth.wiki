Roles:
Third party application
-the application attempting to access users data

resource server
-server used to access users data

Auth Server
-Where the user approves or denies request
-can be included in the resource server, but for larger systems it should be its own component

The User/Resource Owner
Person giving access to their account

Web Server Applications
-The most common type of OAth servers, since they are written in a server side language on a server where the source code is not available to the public.

From what I can tell Oauth is often used for API's, and the way it works is that you register your account with the api where you are then granted an access token that is encrypted using one way encryption, which allows you to then access the api's resources via that token.