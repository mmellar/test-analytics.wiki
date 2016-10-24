Welcome to the test-analytics wiki!

To get this running locally run...


    mvn compile
    mvn package
    mvn gae:unpack //first time only
    mvn gae:run


Then point your browser at the specified URL.

You should also be able to run as an appscale service (using either Docker or Vagrant). I havent got this working yet but a tutorial can be found here https://github.com/jplambert/test-analytics-on-appscale