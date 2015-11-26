pawn-test
=========

pawn-test is an automated testing framework for PAWN code. Its job is to help you write better code by creating an environment that's easy to use and live with on a daily basis.

pawn-test makes it easy to do both simple unit testing but it's also powerful enough to support more robust test suites as well.

Getting started
---------------

Getting started is a matter of downloading the last stable version of pawn-test,
copying the `src` directory into your editor's include directory and re-naming it
to `pawn-test`.

Writing a simple unit test is also very simple, let's create a simple test file
with a single test function:

    #include <a_samp>
    #include <pawn-test/pawn-test>

    forward TestAnswer();

    main()
    {
        new TestSuite = PawnTest_InitSuite("AddOneToX unit test");

        PawnTest_AddCase(TestSuite, "TestAnswer");
        PawnTest_Run(TestSuite);

        PawnTest_DestroySuite(TestSuite);
    }

    AddOneToX(x)
    {
        return (x+1);
    }

    public TestAnswer()
    {
        return PawnTest_Assert( AddOneToX(5) == 6, "5+1 != 6" );
    }

You can execute this test immediately:

    [==========]	running test suite "AddOneToX unit test" w/ 1 test case(s)...
    [ RUN      ]	test "TestAnswer" (100%)
    [       OK ]	test "TestAnswer" (0 ms, 0.000 s in total).
    [==========]	test suite "AddOneToX unit test" (#0) finished, 1 test(s) ran.
    [  PASSED  ]	1 test(s).
    [==========]	testing stopped.

Failures
--------

Let's create a test chase that will fail. Just to demonstrate how you can
add multiple test cases to your test suite, we'll create a test case
that *will* pass:

    #include <a_samp>
    #include <pawn-test/pawn-test>

    forward TestAnswer1();
    forward TestAnswer2();

    main()
    {
        new TestSuite = PawnTest_InitSuite("ReturnFirstChar unit test");

        PawnTest_AddCase(TestSuite, "TestAnswer1");
        PawnTest_AddCase(TestSuite, "TestAnswer2");
        PawnTest_Run(TestSuite);

        PawnTest_DestroySuite(TestSuite);
    }

    ReturnFirstChar(str[])
    {
        return str[0];
    }

    public TestAnswer1()
    {
        return PawnTest_Assert( ReturnFirstChar("foo") == 'f', "\"foo\"[0] = 'f'" );
    }

    public TestAnswer2()
    {
        return PawnTest_Assert( ReturnFirstChar("bar") == 'f', "\"bar\"[0] = 'f'" );
    }

This will give you the following output:

    [==========]	running test suite "ReturnFirstChar unit test" w/ 2 test case(s)...
    [ RUN      ]	test "TestAnswer1" (50%)
    [       OK ]	test "TestAnswer1" (0 ms, 0.001 s in total).
    [ RUN      ]	test "TestAnswer2" (100%)
                    assertion ""bar"[0] = 'f'" failed.
    [     FAIL ]	test "TestAnswer2" (1 ms, 0.005 s in total).
    [==========]	test suite "ReturnFirstChar unit test" (#0) finished, 2 test(s) ran.
    [  FAILED  ]	1/2 test(s) failed.
    [==========]	testing stopped.
