In this proposal just the communications between the Netdata application installed locally and the local monitoring web page. As a monolithic structure, no Contract or Integration tests will be applied among webservices. Only the following tests will be applied:
* Response Code tests: will check return code for the local service;
* Schema tests: will check Json schema for every response from local service;
* Functional tests: will check the functionalities of the local service.

### Method applied
The API tests will be executed through Java code using the libraries httpclient and EverIt Json Schema validator.
Another way of testing the APIs is by Postman, but is better to use it now only as a developer tool.