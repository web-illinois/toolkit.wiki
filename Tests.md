## Visual tests

### Running only some visual tests

Running the full suite of visual tests is a time- and resource-intensive process. During development, you may want to only run the tests for the component you're actively working on. To narrow the set of visual tests that are run, you can use the `filter` option, which specifies a regular expression that must match the names of the test.

To run all tests with names beginning with `cards-`, the commmand would be:

````bash
npm run vis-tests -- --filter=^cards-
````