Getting started
===============

This page describes how you can start writing unit tests using pawn-test in a matter of minutes.

Downloading the code
--------------------

The first step to using a software library is getting it properly installed. You can download the
latest version of pawn-test from the [releases](https://github.com/marcellp/pawn-test/releases)
page of this repository.

If you're interested in the latest code base, you can either clone the git repository:

    git clone https://github.com/marcellp/pawn-test.git

or download the ZIP archive:

    curl -OL https://github.com/marcellp/pawn-test/archive/master.zip

Using the library
-----------------

To use pawn-test in a PAWN project, copy the `src` directory into your project's
`pawno/include` directory. Rename the directory to `pawn-test`.

To run pawn-test with the default configuration, simply include the bootstrapper in
your project:

    #include <pawn_test/pawn_test>
  
If you want to provide your own configuration, edit the configuration file
(`config.inc`) and change your settings there.

A simple test run
-----------------

Let's create a simple function and a unit test.

    forward CheckAnswer();

    stock AddOne(x)
    {
        return x + 1;
    }

    public CheckAnswer()
    {
        return PawnTest_Assert( AddOne(5) == 7, "AddOne(5) != 7" );
    }

    main()
    {
        new TestSuite = PawnTest_InitSuite("My First Unit Test");

        PawnTest_AddCase(TestSuite, "CheckAnswer");
        PawnTest_Run(TestSuite);

        PawnTest_DestroySuite(TestSuite);
    }

This code, when run, produces the following output:

    [==========] running test suite "My First Unit Test" w/ 1 test case(s)...
    [ RUN      ] test "CheckAnswer" (100%)
                 assertion "AddOne(5) != 7" failed.
    [     FAIL ] test "CheckAnswer" (1 ms, 0.001 s in total).
    [==========] test suite "My First Unit Test" (#0) finished, 1 test(s) ran.
    [  FAILED  ] 1/1 test(s) failed.
    [==========] testing stopped.

Our test case failed because the test function did not return 7.

Check the version of pawn-test
------------------------------

The `PAWNTEST_VERSION` constant contains the version of the
pawn-test environment you're running.