### API
As requested, the developers need a way to test their new code before pushing it. Postman is not my personal choice for complete API testing due to following reasons:

* Some difficulties integrating it to CI/CD;
* Hard to maintain big number of tests;
* Add more things to the test stack.

Although, Postman is very useful to perform local tests before pushing code to repository, and also is a good manner of keeping developers and QA working together keeping a central repo for the Json Schemas to be used. Both Java code and Postman tests are included in the POC.

### WEB
To speed up the developing process here, the developers responsible to create the web page needs a form of mocking the webservices to test their new functionalities before pushing. To do so Postman may be a choice, but I would suggest using a simple mock server in Java using [Fixture Factory](https://github.com/six2six/fixture-factory) as template manager, which allows better control over the data being used.