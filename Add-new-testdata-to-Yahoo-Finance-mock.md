When you add a new converter, of make a change to an existing one, you need to ensure the test coverage stays up to date. The tests in this repository make use of a mock for Yahoo Finance. This way the tests can be run consistently and the result will always be the same. There also isn’t a dependency on the live Yahoo Finance endpoint. 

The mock makes use of two JSON files that contain the responses of Yahoo Finance. Whenever you need to update a test, you need to add new securities to the JSON files. Use the guide below to add new data to the mock:
