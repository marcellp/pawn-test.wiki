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
`PawnTest_InitSuite()`. This function returns with the suite ID that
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
test runner. Let's write a piece of code that utilizes this
feature:

    new TestSuite, TestSuite1;

    forward Test1(suiteid, caseid);

    public Test1( suiteid, caseid )
    {
        return PawnTest_Assert( suiteid == TestSuite, "suiteid != TestSuite" );
    }

    main()
    {
        TestSuite = PawnTest_InitSuite("A random test suite.");
        TestSuite1 = PawnTest_InitSuite("Another random test suite.");

        PawnTest_AddCase(TestSuite, "Test1");
        PawnTest_AddCase(TestSuite1, "Test1");
        
        PawnTest_Run(TestSuite);
        PawnTest_Run(TestSuite1);
        
        PawnTest_DestroySuite(TestSuite);
        PawnTest_DestroySuite(TestSuite1);
    }

Let's run this program:

    [==========] running test suite "A random test suite." w/ 1 test case(s)...
    [ RUN      ] test "Test1" (100%)
    [       OK ] test "Test1" (0 ms, 0.001 s in total).
    [==========] test suite "A random test suite." (#0) finished, 1 test(s) ran.
    [  PASSED  ] 1 test(s).
    [==========] testing stopped.

    [==========] running test suite "Another random test suite." w/ 1 test case(s)...
    [ RUN      ] test "Test1" (100%)
                 assertion "suiteid != TestSuite" failed.
    [     FAIL ] test "Test1" (1 ms, 0.001 s in total).
    [==========] test suite "Another random test suite." (#1) finished, 1 test(s) ran.
    [  FAILED  ] 1/1 test(s) failed.
    [==========] testing stopped.

Our test case only failed when it was called by
"Another Random Test Suite." (`TestSuite1`). This is the primary method of
parametrization in pawn-test.