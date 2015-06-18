= Working with CORS

When you are developing separately Javascript client and server application is usually you have to deal with cross domain issues. We have to do request from a origin domain distinct to target domain and browser does not allow this things. 

In Devon and Devon Sencha layer we have develop a solution to resolve this issue. The solution resolve this problems:

* Possibility to make request from distinct origin and target domain.

* Sending security cookies. In the request we need to send the flag `withCredentials` to true to say to the browser "We also want send the security cookie in our request".

* Preconfiguration to accept headers like `X-CSRF-TOKEN` or `correlationId.`

== Activating CORS support

=== Sencha Layer

In `Global.js` file, you have to define a `CORSEnabled` propertie to true value and add the full path to the server in the `server` propertie. These are the only things you need to configure to have CORS support. If you are not using Sencha layer, you need to add `withCredentials` flag to true in your request.

