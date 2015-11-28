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

Assertions
----------

Assertions are the most important part of any testing framework.
The `PawnTest_Assert()` function takes a boolean expression and
returns `PAWNTEST_CASE_PASSED` if the expression evaluates to
`true` and `PAWNTEST_CASE_FAILED` if the expression evaluates to
`false`. If the assertion fails, a message gets displayed
when the test case is run.

If your test case has only one assertion, you can simply use the
return value of `PawnTest_Assert()` as the return value of your
test case:

    forward Test();

    public Test()
    {
        return PawnTest_Assert( 15+6 == 18,
                                "15 + 6 != 18");
    }

### Additional arguments

This function accepts two additional arguments that changes the behavior
of the function. The first one specifies the return value if the Boolean
predicate fails and the second one corresponds to the return value if it
evaluates to true. For example, the expression:

    PawnTest_Assert( x + 6 == 18, "x + 6 != 18",
                     false, true);

will return `false` if `x != 12` and `true` if it does.

### `PawnTest_AssertEx()`

In fact, this pattern is so common that pawn-test includes a built-in
function that does just this: it's called `PawnTest_AssertEx()` and
it's particularly useful for daisy-chaining assertions in the
following manner:

    new bool:ok = true;
    
    ok &= PawnTest_AssertEx( true != true, "true == true" );
    ok &= PawnTest_AssertEx( true == false, "true != false" );
    ok &= PawnTest_AssertEx( !!true != true, "!!true == true" );

    return (ok) ? PAWNTEST_CASE_PASSED : PAWNTEST_CASE_FAILED;

Note that in this specific case, an assertion failure will **not**
automatically prevent the rest of the assertions from being checked.
If that behavior is desired, one can use the `if` statement or the
ternary operator (`expr1 ? expr2 : expr3`), which provide
short-circuit evaluation:

    return (    PawnTest_AssertEx( true != true, "true == true" )
            &&  PawnTest_AssertEx( true == false, "true != false" )
            &&  PawnTest_AssertEx( !!true != true, "!!true == true" )
            ) ? PAWNTEST_CASE_PASSED : PAWNTEST_CASE_FAILED;

pawn-test produces two very different outputs depending on the
pattern used:

    [==========] running test suite "PawnTest_AssertEx() test" w/ 2 test case(s)...
    [ RUN      ] test "Test_ok" (50%)
                 assertion "true == true" failed.
                 assertion "true != false" failed.
                 assertion "!!true == true" failed.
    [     FAIL ] test "Test_ok" (1 ms, 0.002 s in total).
    [ RUN      ] test "Test_ternary" (100%)
                 assertion "true == true" failed.
    [     FAIL ] test "Test_ternary" (0 ms, 0.004 s in total).
    [==========] test suite "PawnTest_AssertEx() test" (#0) finished, 2 test(s) ran.
    [  FAILED  ] 2/2 test(s) failed.
    [==========] testing stopped.

### Helper macros
pawn-test also includes a number of macros for common testing patterns.
They generally take three arguments (`p1`, `p2` and `p3`) and they're
wrappers for `PawnTest_AssertEx`.

  + `PAWNTEST_ASSERT_EQ` asserts that `p1 == p2`.
  + `PAWNTEST_ASSERT_NQ` asserts that `p1 != p2`.
  + `PAWNTEST_ASSERT_LT` asserts that `p1 < p2`.
  + `PAWNTEST_ASSERT_LE` asserts that `p1 <= p2`.
  + `PAWNTEST_ASSERT_GT` asserts that `p1 > p2`.
  + `PAWNTEST_ASSERT_GE` asserts that `p1 >= p2`.
  + `PAWNTEST_ASSERT_STR_EQ` asserts that `!strcmp(p1, p2)`.

If the assertion fails, `p3` is displayed.

There are two additional macros for comparing an expression
to `true` and `false`. These macros only take two arguments
(`p1` and `p2`):

  + `PAWNTEST_ASSERT_TRUE` asserts that `p1 == true`.
  + `PAWNTEST_ASSERT_FALSE` asserts that `p1 != true`.

If the assertion fails, `p2` is displayed.

These macros aren't very useful for comparing floating-point
values because of precision issues. For this reason, pawn-test
also includes two macros for comparing `float`s:

 + `PAWNTEST_ASSERT_AEQ` tests that the supplied arguments are
   *approximately* equal. It calculates the difference between
   `p1` and `p2` and asserts that the difference is less than
   or equal to 2<sup>-11</sup>. It displays `p3` if the
   assertion fails.
 + `PAWNTEST_ASSERT_AEQ_D` tests that the supplied arguments are
   *approximately* equal. It calculates the difference between
   `p1` and `p2` and asserts that the difference is less than
   or equal to `p3`, the delta value supplied by the user.
   It displays `p4` if the assertion fails.

`PAWNTEST_ASSERT_AEQ_D` is also useful for comparing values other
than floats.

Expected failures and forced results
------------------------------------

pawn-test is able to modify test results on-the-fly.

### Expected failures
pawn-test can mark a test as an *expected failure*. A test case like
that need not fail, but if it does, it should not be counted as a
failure. Expected failures can be set up using the
`PawnTest_ExpectFailure()` method. This takes effect when the test
case is next run, so it can be set in the setup function or in the
test case itself. Let's take the following test case as an example:

    forward Expect_Fail(suiteid, caseid);

    public Expect_Fail(suiteid, caseid)
    {
        PawnTest_ExpectFailure(suiteid, caseid);
        return PAWNTEST_CASE_FAILED;
    }

    main()
    {
        new TestSuite = PawnTest_InitSuite("Testing expected failures");
        PawnTest_AddCase(TestSuite, "Expect_Fail");
        PawnTest_Run(TestSuite);
        PawnTest_DestroySuite(TestSuite);
    }

Expected failures are reported by the test runner as `EFAIL`s but
they're counted as passes:

    [==========] running test suite "Testing expected failures" w/ 1 test case(s)...
    [ RUN      ] test "Expect_Fail" (100%)
    [    EFAIL ] test "Expect_Fail" (0 ms, 0.002 s in total).
    [==========] test suite "Testing expected failures" (#0) finished, 1 test(s) ran.
    [  PASSED  ] 1 test(s).
    [==========] testing stopped.

### Forced results
pawn-test can also override the test results of test case functions.
This can be used to force a certain test result to fail or to skip
test cases on the fly. Forced results are set up using the 
`PawnTest_MakeReturnWith()` function:

    forward Fail(suiteid, caseid);
    forward Skip(suiteid, caseid);

    public Fail(suiteid, caseid)
    {
        PawnTest_MakeReturnWith(suiteid, caseid, PAWNTEST_CASE_FAILED);
        return PAWNTEST_CASE_PASSED;
    }

    public Skip(suiteid, caseid)
    {
        PawnTest_MakeReturnWith(suiteid, caseid, PAWNTEST_CASE_SKIPPED);
        return PAWNTEST_CASE_PASSED;
    }

    main()
    {
        new TestSuite = PawnTest_InitSuite("Testing forced skips and failures");
        PawnTest_AddCase(TestSuite, "Fail");
        PawnTest_AddCase(TestSuite, "Skip");
        PawnTest_Run(TestSuite);
        PawnTest_DestroySuite(TestSuite);
    }

The first case will fail and the second will pass, irrespective of
their return values:

    [==========] running test suite "Testing forced skips and failures" w/ 2 test case(s)...
    [ RUN      ] test "Fail" (50%)
    [     FAIL ] test "Fail" (0 ms, 0.002 s in total).
    [ RUN      ] test "Skip" (100%)
    [     SKIP ] test "Skip" (0 ms, 0.004 s in total).
    [==========] test suite "Testing forced skips and failures" (#0) finished, 2 test(s) ran.
    [  FAILED  ] 1/2 test(s) failed.
    [==========] testing stopped.

The return value of the test function is replaced by the forced result
after the function is run but **before** pawn-test checks for expected
failures. This means that if a test function is marked as an
expected failure, passes *but* is forced to fail, the function will be
dealt with as an expected failure.

There are two macro wrappers for `PawnTest_MakeReturnWith()`. They both
take two arguments (`p1` and `p2`, the test suite ID and the test
case ID):

  + `PAWNTEST_MAKE_FAIL`: forces the test case to return
    `PAWNTEST_CASE_FAILED`.
  + `PAWNTEST_SKIP`: force the test case to return
    `PAWNTEST_CASE_SKIPPED`. This is useful if you want to
    skip test cases on the fly.

Check if the program is being tested
------------------------------------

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

Stop after N failures
---------------------

The `PawnTest_Run()` function has a `fail_after = 0` argument which
instructs pawn-test to stop testing after `n` failures.

The following test suite:

    forward Test1();
    forward Test2();

    public Test1()
    {
        return PAWNTEST_CASE_FAILED;
    }

    public Test2()
    {
        return PAWNTEST_CASE_PASSED;
    }

    main()
    {
        new TestSuite = PawnTest_InitSuite("Testing forced abortions");

        PawnTest_AddCase(TestSuite, "Test1");
        PawnTest_AddCase(TestSuite, "Test2");

        PawnTest_Run(TestSuite, 1);
        PawnTest_DestroySuite(TestSuite);
    }

will stop after the first failure, skipping the second test
altogether:

    [==========] running test suite "Testing forced abortions" w/ 2 test case(s)...
    [ RUN      ] test "Test1" (50%)
    [     FAIL ] test "Test1" (0 ms, 0.001 s in total).
    [----------] test run halted due to 1 failure(s).
    [==========] test suite "Testing forced abortions" (#0) finished, 1 test(s) ran.
    [  FAILED  ] 1/1 test(s) failed.
    [==========] testing stopped.

Force test suite to stop
------------------------

You can use `PawnTest_Stop()` to force a test suite to terminate.
This signal is checked after a function from the given test suite
is run by pawn-test.

You might be wondering what the difference is between this function
and other similar methods:

  + `PAWNTEST_SUITE_FAILED` marks the test case as
    a failure.
  + `PawnTest_Run()`'s optional argument only stops
    testing after a specified number of failures.
  + `PawnTest_Stop()` can be called from **any function**
    (even one that has nothing to do with pawn-test)
    and it doesn't modify test cases. It's therefore a
    way to gracefully end testing.

The output of a suite like this:

    forward Test1(suiteid);
    forward Test2();

    public Test1(suiteid)
    {
        PawnTest_Stop(suiteid);
        return PAWNTEST_CASE_PASSED;
    }

    public Test2()
    {
        return PAWNTEST_CASE_PASSED;
    }

    main()
    {
        new TestSuite = PawnTest_InitSuite("PawnTest_Stop() test");

        PawnTest_AddCase(TestSuite, "Test1");
        PawnTest_AddCase(TestSuite, "Test2");

        PawnTest_Run(TestSuite, 1);
        PawnTest_DestroySuite(TestSuite);
    }

looks like this:

    [==========] running test suite "PawnTest_Stop() test" w/ 2 test case(s)...
    [ RUN      ] test "Test1" (50%)
    [       OK ] test "Test1" (0 ms, 0.001 s in total).
    [----------] test run halted by API.
    [==========] test suite "PawnTest_Stop() test" (#0) finished, 1 test(s) ran.
    [  PASSED  ] 1 test(s).
    [==========] testing stopped.