Test fixtures
=============

A test fixture is a set of initial resources and values that need to be
set in order for a test to operate **correctly** and **independently**
from other tests.

In this document, the term *test fixture* will refer to the functions
and methods that are used to perform this particular task.

In most cases, test fixtures are functions that run before and after a batch
of tests. Their job is to provide hooks for developers to set up and destroy
an environment where different tests can be run. They're also useful for
setting up a uniform environment for testing.

Setup and teardown functions
----------------------------

pawn-test has two fixture methods: a *setup* function and a *teardown*
function. They're run *before* and *after* test cases in a given test
suite.

Each test suite can have one setup and one teardown function. They can be
added to a suite using `PawnTest_SetSetup()` and `PawnTest_SetTeardown()`.

These functions need not be specific to one test suite: the ID of the
test suite is passed to them when they're run by pawn-test.

pawn-test can also deal with errors in fixtures. The return values
`PAWNTEST_SETUP_SUCCESSFUL`/ `PAWNTEST_TEARDOWN_SUCCESSFUL`
and `PAWNTEST_SETUP_FAILED`/`PAWNTEST_TEARDOWN_FAILED` are used by
pawn-test to determine whether the test environment was successfully
created/destroyed.

If the setup or the teardown process fails, the test run will be stopped by
pawn-test.

Using test fixtures
-------------------

The following demonstration uses SA:MP's built-in file functions to illustrate
how test fixtures work. We will set up a setup function, a teardown function and
two test cases for testing `fwrite()` and `fread()`. These functions expect a file
handle, which will be created in the setup method and deleted in the teardown
function. The file will also be deleted when the test run is finished:

    new File:file;

    forward Setup();
    forward Tear();
    forward WriteToFile();
    forward ReadFromFile();

    main()
    {
        new TestSuite = PawnTest_InitSuite("SA:MP file functions");

        PawnTest_SetSetup(TestSuite, "Setup");
        PawnTest_SetTeardown(TestSuite, "Tear");

        PawnTest_AddCase(TestSuite, "WriteToFile");
        PawnTest_AddCase(TestSuite, "ReadFromFile");
        
        PawnTest_Run(TestSuite);

        PawnTest_DestroySuite(TestSuite);
    }

    public Setup()
    {
        file = fopen("file.txt", io_readwrite);

        return (file) ? PAWNTEST_SETUP_SUCCESSFUL : PAWNTEST_SETUP_FAILED;
    }

    public Tear()
    {
        fclose(file);
        fremove("file.txt");
        return PAWNTEST_TEARDOWN_SUCCESSFUL;
    }

    public WriteToFile()
    {
        new len = fwrite(file, "foo bar foo bar");
        return PawnTest_Assert( len == strlen("foo bar foo bar"),
                                "writing failed" );
    }

    public ReadFromFile()
    {
        new buf[50];
        
        fseek( file, _, seek_start );
        fread(file, buf);
        
        return PawnTest_Assert( !strcmp(buf, "foo bar foo bar"),
                                "reading failed" );
    }

Let's run our test:

    [==========] running test suite "SA:MP file functions" w/ 2 test case(s)...
    [----------] the test environment was successfully set up.
    [ RUN      ] test "WriteToFile" (50%)
    [       OK ] test "WriteToFile" (0 ms, 0.001 s in total).
    [ RUN      ] test "ReadFromFile" (100%)
    [       OK ] test "ReadFromFile" (0 ms, 0.002 s in total).
    [----------] the test environment was successfully torn down.
    [==========] test suite "SA:MP file functions" (#0) finished, 2 test(s) ran.
    [  PASSED  ] 2 test(s).
    [==========] testing stopped.

As you can see, two new lines have been added to the output, these report on the
execution of our test fixtures.