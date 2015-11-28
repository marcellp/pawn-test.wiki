Test suites and test cases
==========================

Test cases are the basic units of pawn-test. A test case is a function that
operates on a single **unit** of a particular segment of code and checks a
single assumption about the behavior of that unit.

Test cases are grouped into test suites. A test suite is a collection of
related test cases that (usually) share the same
[[test fixture|Using-pawn_test:-Test-fixtures]] and, as a whole, test
that your project behaves in a certain way.

Test suites
-----------

A test suite is a necessary component in pawn-test: every test case
has to be in a test suite. A test suite is initialized using
`PawnTest_InitSuite()`. This function returns with suite ID that
is used by other API functions:

    new TestSuite = PawnTest_InitSuite("Test suite API test");

`PawnTest_GetSuiteName()` gets the name of a test suite:

    new name[25];
    GetSuiteName( TestSuite, name );

If you don't need a test suite anymore, you can use
`PawnTest_DestroySuite()` to get rid of it:

    PawnTest_DestroySuite(TestSuite);

Test cases
----------

A test case is added to a suite using the `PawnTest_AddCase`
function. A test case must be a `public` function and thus
has to be forwarded.

    PawnTest_AddCase(TestSuite, "Test1");

This returns with another ID, which is then used to refer to
an *instance* of that test case in the given *test suite*.

These two IDs are used to uniquely identify a test. They can
be referenced by test functions when they're called by the
test runner.

    forward Test1(suiteid, caseid);
    public Test1(suiteid, caseid)
    {
        printf("Test1 was called by suite #%d. It is case #%d in that suite.", suiteid, caseid);
        return PAWNTEST_CASE_PASSED;
    }