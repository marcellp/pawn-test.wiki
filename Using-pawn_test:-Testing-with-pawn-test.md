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

pawn-test supports two types of assertion. The `PawnTest_Assert()`
function takes a boolean expression and returns
`PAWNTEST_CASE_PASSED` if the expression evaluates to `true`
and `PAWNTEST_CASE_FAILED` if the expression evaluates to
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