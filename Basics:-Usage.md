Usage
=====

This document will teach you the basics of using pawn-test in a
production environment.

Check the version of pawn-test
------------------------------

The `PAWNTEST_VERSION` constant contains the version of the
pawn-test environment you're running.

Stop after N failures
---------------------

The `PawnTest_Run()` function has a `fail_after = 0` argument which
instructs pawn-test to stop testing after `n` failures.

For example, if you want `pawn-test` to stop after 2 failed test
cases, you can use:

    PawnTest_Run(TestSuite, 2 );

Check if code is being tested
-----------------------------

The global variable `PawnTest_testing` is set to `true` at the beginning
of every testing session and set to `false` when the test runner quits.

The following code uses this global variable to check whether there is
an active testing session running.

    forward Test1();

    public Test1()
    {
        if( PawnTest_testing )
            printf("Testing is currently in progress.");
        else
            printf("Testing is not in progress.");

        return PAWNTEST_CASE_PASSED;
    }

    main()
    {
        Test1();

        new TestSuite = PawnTest_InitSuite("Testing the 'pawntest_testing' global variable");
        PawnTest_AddCase(TestSuite, "Test1");
        PawnTest_Run(TestSuite);
        PawnTest_DestroySuite(TestSuite);
    }

This piece of code produces the following output:

    Testing is not in progress.
    [==========] running test suite "Testing the 'pawntest_testing' global variable" w/ 1 test case(s)...
    [ RUN      ] test "Test1" (100%)
    Testing is currently in progress.
    [       OK ] test "Test1" (0 ms, 0.001 s in total).
    [==========] test suite "Testing the 'pawntest_testing' global variable" (#0) finished, 1 test(s) ran.
    [  PASSED  ] 1 test(s).
    [==========] testing stopped.

Check which test suite/case called the test case
------------------------------------------------

Every test case is passed two arguments, the first one is the ID of
the test suite and the second one is the ID of the test case. Let's
write a piece of code that utilizes this feature:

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
