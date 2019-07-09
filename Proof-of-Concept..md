A working Proof of Concept is being included and performs the following operations in Java:
* Perform Schema tests in the local API;
* Perform Status code;
* Perform some functional tests;
* Perform page navigation and verifying;
* Perform monitor data verification;
* Perform side menu navigation.

Also some tests are included in Postman (<project>/src/test/resources/postman):
* Perform Schema tests in the local API;
* Perform Status code;
* Perform some functional tests;

### Preconditions.
Java 8, Maven 3.6, latest Netdata, Firefox version 67.0.4.

### Instructions.
1. Clone project from https://github.com/glaucoalmirramalho/netdataatf.git;
2. In the command line type `mvn clean verify`
3. The test results will be included in the path `<project>/target/serenity/index.html`

Serenity Report example:
![](http://thucydides.info/docs/serenity-staging/images/serenity-aggregate-report.png)