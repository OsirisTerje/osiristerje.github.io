---
title: "NUnit3TestAdapter AgentMode: less noise, fewer tokens for your AI agent"
date: 2026-12-23
author: terje
layout: post
categories:
  - nunit
  - dotnet
  - AI
---

When an AI coding agent runs your tests, everything the test run prints goes into the agent's context. Every line costs tokens, and the agent has to read all of it to find the few lines that matter. Most of it is not useful to an agent: progress messages, discovery information, and console output from tests that passed.

From version 6.4.0, the NUnit3TestAdapter has an **AgentMode**. When the adapter sees that an AI agent runs the tests, it cuts the output down to what the agent needs. You don't have to do anything to get it.

<!--more-->

## How it works

AI coding tools set environment variables in the shell they run commands in, for example `CLAUDECODE` for Claude Code. The adapter checks for these, using the same list as Microsoft.Testing.Platform. Claude Code, Copilot, Cursor, Codex, Gemini CLI, Windsurf, Cline, Aider and many more are covered.

When it finds one, AgentMode turns on and changes three defaults:

1. The adapter's own progress lines are not shown.
2. Console output is only shown for tests that fail.
3. Stack traces are filtered, so runtime and NUnit internal frames are removed and your own code stays.

Failures are shown in full, with the error message and the stack trace. That is what the agent needs.

## Starting simple

You only need NUnit3TestAdapter 6.4.0 or later in your test project:

```xml
<PackageReference Include="NUnit3TestAdapter" Version="6.4.0" />
```

Then ask your agent to run the tests. It runs a plain:

```cmd
dotnet test
```

That's it. No settings, no runsettings file.

## The example: 108 tests, all passing

To show the difference, I used a repro project from the NUnit issue repository, from [issue 5011](https://github.com/nunit/nunit/issues/5011). It has 108 tests, and several of them write diagnostic information to the console. That's quite common in real test suites too.

Without AgentMode, this is what you get (shortened, there are 46 lines in all):

```txt
NUnit Adapter 6.4.0.0: Test execution started
Running all tests in C:\repos\nunit\nunit.issues\Issue5011\lastversion\bin\Debug\net8.0\lastversion.dll
   NUnit3TestExecutor discovered 108 of 108 NUnit test cases using Current Discovery mode, Non-Explicit run
Found 17 EqualTo methods:
  EqualConstraint EqualTo(Object expected)
  EqualConstraint EqualTo<T>(T expected)
  EqualStringConstraint EqualTo(String expected)
  ...
🔍 This assembly was compiled against NUnit: 4.3.2.0
🚀 Currently loaded NUnit version: 4.3.2.0
✅ No version mismatch detected
...
NUnit Product Version: 4.3.2+cca65aaf8eeef3c6d97ef78c48ce9e478ea0f395
  lastversion test net8.0 succeeded (1.2s)
Test summary: total: 108, failed: 0, succeeded: 108, skipped: 0, duration: 1.2s
Build succeeded in 1.3s
```

With AgentMode, this is all of it:

```txt
  lastversion test net8.0 succeeded (1.2s)
Test summary: total: 108, failed: 0, succeeded: 108, skipped: 0, duration: 1.2s
Build succeeded in 1.3s
```

Everything passed, and that is all the agent needs to know.

## The example: 204 tests, two failing

The second project from the same issue has 204 tests, and two of them fail. With AgentMode, the output is the two failures and the summary:

```txt
  currentversion test net8.0 failed with 2 error(s) (1.3s)
    ...\currentversion.dll : error TESTERROR:
      ThatClientIdForProductionIsDifferentThanTest (8ms): Error Message: System.MissingMethodException : Method not found: 'NUnit.Framework.Constraints.EqualConstraint NUnit.Framework.Constraints.ConstraintExpression.EqualTo(!!0)'.
      Stack Trace:
         at Fhi.ClientCredentials.TestSupport.ClientCredentialKeyPairsConfigConsistencyTests.ThatClientIdForProductionIsDifferentThanTest()
         ...
    ...\currentversion.dll : error TESTERROR:
      ThatPrivateJwkKeyForProductionIsDifferentThanTest (< 1ms): Error Message: System.MissingMethodException : ...
      ...
Test summary: total: 204, failed: 2, succeeded: 202, skipped: 0, duration: 1.2s
Build failed with 2 error(s) in 1.3s
```

The console output from the 202 passing tests is gone. The agent goes straight to the two failures.

## The numbers

| Project                     | Tests | Failed | Lines, off | Lines, on | Tokens, off | Tokens, on | Saved |
|-----------------------------|------:|-------:|-----------:|----------:|------------:|-----------:|------:|
| 108 tests, all passing      |   108 |      0 |         46 |         3 |        ~745 |        ~36 |   95% |
| 204 tests, two failing      |   204 |      2 |        129 |        32 |       ~2200 |       ~615 |   72% |

The token numbers are estimated as characters divided by four.

These are small projects. The saving grows with the size of the test suite, because the output that AgentMode removes grows with every test, while the output it keeps only grows with the failures. An agent often runs the tests many times during a task: after each change, and again to check a fix. The saving is there every time.

## Why this matters

1. **Fewer tokens.** Less output means lower cost for each test run.
2. **Faster turns.** The agent has less to read and less to search through, so it gets to the failure faster.
3. **A cleaner context.** The context window lasts longer when it isn't filled with output from passing tests. The agent keeps more room for your code and your task.
4. **Better focus.** With only the failures in front of it, the agent is less likely to chase something that isn't a problem.

## When you need more

AgentMode only changes the defaults. You, or the agent, can always ask for more, and an explicit setting always wins. Add the settings after `--` on the `dotnet test` command line.

**You want the console output of all tests**, for example because a test passes but you want to see what it logged:

```cmd
dotnet test -- NUnit.ShowStdout=All
```

**You want the full stack trace**, for example when a failure comes from deep inside async code or the framework:

```cmd
dotnet test -- NUnit.StackTrace=Full
```

**You want to see which tests ran**, for example to check that a filter picked the right ones:

```cmd
dotnet test --filter "FullyQualifiedName~MyTests" --logger "console;verbosity=normal"
```

**You want everything, as a human sees it**, for example when you look into a test discovery problem, or when you work on the output itself:

```cmd
dotnet test -- NUnit.AgentMode=Off
```

You can also turn AgentMode on yourself, to see what your agent sees:

```cmd
dotnet test -- NUnit.AgentMode=On
```

Or put it in a `.runsettings` file:

```xml
<RunSettings>
  <NUnit>
    <AgentMode>On</AgentMode>
  </NUnit>
</RunSettings>
```

`AgentMode` takes `Auto` (the default, which detects the agent), `On` and `Off`.

## Summary

1. Update to NUnit3TestAdapter 6.4.0 or later.
2. Let your agent run `dotnet test` as usual. AgentMode turns on by itself.
3. Passing tests stay quiet, failures are shown in full.
4. In the example, the output went down by 72% to 95%, and that saving comes back every time the agent runs the tests.
5. When more detail is needed, add a setting after `--`, or use `NUnit.AgentMode=Off` to get everything back.
