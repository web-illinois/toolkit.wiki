## Running only some functional tests

Running the full suite of functional tests is a time- and resource-intensive process. During development, you may want to only run the tests for the component you're actively working on.

### Running only some functional tests

To narrow the set of functional tests that are run, you can use the `testPathPattern` option, which specifies a string that must be present in the test paths.

To run all tests in the `components/navigation` directory, the commmand would be:

````bash
npm run func-tests -- --testPathPattern=components/navigation
````

### Running only some visual tests

To narrow the set of visual tests that are run, you can use the `filter` option, which specifies a regular expression that must match the names of the test.

To run all tests with names beginning with `cards-`, the commmand would be:

````bash
npm run vis-tests -- --filter=^cards-
````