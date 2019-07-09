In this proposal just the communications between the Netdata application installed locally and the local monitoring web page. As a monolithic structure, no Contract or Integration tests will be applied among webservices. Only the following tests will be applied:
* Response Code tests: will check return code for the local service;
* Schema tests: will check Json schema for every response from local service;
* Functional tests: will check the functionalities of the local service.

### Method applied
The API tests will be executed through Java code using the libraries httpclient and EverIt Json Schema validator.
Another way of testing the APIs is by Postman. Postman is no my personal choice for complete API testing due to following reasons:
* Some difficulties integrating it to CI/CD;
* Hard to maintain big number of tests;
* Add more things to the test stack.

Although, Postman is very useful to perform local tests before pushing code to repository, and also is a good manner of keeping developers and QA working together keeping a central repo for the Json Schemas to be used. Both Java code and Postman tests are included in the POC.