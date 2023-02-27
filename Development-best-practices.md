* Add documentation, including an example session for each function.
* Each file in lib has a corresponding test file in the tst directory. When you add a new function, add some tests. A test file should look like a copied gap session -- when the test is run, GAP verifies that the output matches what is in the file.
* To test a single file (e.g. faces.tst), use TestRamp("faces.tst");
* Before committing your code, run the full test suite by running TEST_RAMP();
* Make your commit messages informative enough that we can easily produce release notes.
* If you are going to work on a big feature that might muck up other code, start a new branch and do your work there. (https://www.w3docs.com/learn-git/git-branch.html). When it's done and tested, then merge it with the rest of the code.