Netdata uses huge Mutant DOM in its web pages, so it is necessary to use a library compatible with such elements. Also we need a BDD framework and a good report system. So the [Serenity framework](http://thucydides.info/docs/serenity-staging/#introduction) will be used here. This framework allows to manipulate mutant DOM elements (AngularJs, Native, React), Cucumber scripts and good reports support. Some working Cucumber tests example is being provided which does the following:
* Navigate to landing page and check navigation;
* Get System Overview monitors and check if they are visible;
* Navigates to CPU, Memory and Swap panels through side menu and check navigation.

No Docker images are being used right now, but I can provide it easily upon request as a POC. To run these tests inside Docker the headless option is ready to be used.