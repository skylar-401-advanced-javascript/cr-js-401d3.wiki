* modularization - breaking things down into modules to make the code more readable
* CRUD - create, read, update, destroy/delete
* express is a HTTP web server in node
* OSI model - shows what is displayed on the screen (high end) to the physical things to run it (low end)
* npm install -D = sets up dependencies as developer dependencies, as in it is not needed to run the application
* supertest- allows you to test application with superagent things along with a .expect
* supertest tests the server without actually starting the server
* test pyramid - shows how much you should test of each part of your application (unit tests, component tests, integration tests, api tests, and gui tests/acceptance tests)(bottom is fast and gets slower as you move up the pyramid)
* supertest allows to write user tests for the application
* middleware - something that is in between the server and client(usually use a next)(always a function)
* it doesn't need next if there is nothing to run after it