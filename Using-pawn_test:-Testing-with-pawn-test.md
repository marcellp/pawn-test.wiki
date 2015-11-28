Testing with pawn-test
======================

A testing framework like pawn-test would be completely useless without
functions designed to aid testing. This document describes a few useful
patterns for testing in pawn-test.

Test cases
----------

The test runner's primary job is to run test cases, which are public PAWN
functions. The test runner must be able to determine whether a test case
was successful or not.

A test case should return with one of the following values:

   + `PAWNTEST_CASE_FAILED`: the test case failed.
   + `PAWNTEST_CASE_PASSED`: the test case passed.
   + `PAWNTEST_SUITE_FAILED`: the test case failed and the test suite should be stopped.
   + `PAWNTEST_CASE_SKIPPED`: the test case was not run.

If the test case does not return with a value, it is counted as a failure.
If the return value is different from these, it's counted as a pass but
the test runner will display `???` instead of `PASS` in the output.