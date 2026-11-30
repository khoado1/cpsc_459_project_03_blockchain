# CPSC 459 — Project 3: Blockchain Testing Report

**Team Member:** Elnaz Vakili  
**Role:** Member 4 — Testing and Submission  
**Date:** November 25, 2026  
**Environment:** macOS, VS Code, OpenJDK 21.0.12

## 1. Testing Responsibilities

- Configure the provided blockchain autograder.
- Compile the team's Java implementation.
- Execute and document the 27 autograder tests.
- Identify and report compilation errors and test failures.
- Coordinate retesting after teammates merge their implementations.
- Assist with README preparation and final submission verification.

## 2. Environment Setup

Successfully cloned the team's GitHub repository and verified the Java development environment.

- Java Runtime: OpenJDK 21.0.12
- Java Compiler: javac 21.0.12
- IDE: Visual Studio Code
- Operating System: macOS

## 3. Compilation Results

**Status: PASSED**

Successfully compiled the Java source files and autograder dependencies.

Compilation produced two warnings concerning the deprecated `finalize()` method in `Block.java` and `Transaction.java`.

No compilation errors occurred.

## 4. Initial Autograder Execution

**Date:** November 25, 2026

**Total available tests:** 27

**Result:** Execution stopped during the first test.

Test attempted:

`Process a block with no transactions`

Error:

`java.lang.UnsupportedOperationException: TODO: Member Khoa Do`

Location:

`BlockChain.java:48`

The exception originated in the blockchain constructor, indicating that the constructor was not yet implemented in the tested version.

The remaining tests were not executed.

## 5. Issues Identified

**Issue 1 — Incomplete BlockChain Constructor**

- Severity: Blocking
- File: `BlockChain.java`
- Line: 48
- Impact: Prevents the autograder from completing the first test.
- Required action: Complete the constructor and merge the implementation into the main branch.
- Status: Awaiting implementation update.

## 6. Next Steps

- Pull the latest team changes after implementation updates.
- Recompile the project and autograder.
- Rerun all 27 tests.
- Document passed and failed tests.
- Communicate outstanding issues to the development team.
- Verify the final submission files.


## 7. Final Local Testing Summary

**Date:** November 29, 2026  
**Environment:** macOS, OpenJDK 21.0.12  
**Branch:** elnaz-member3-implementation

### Autograder Results

| Test Category | Passed | Failed |
|---|---:|---:|
| processBlock() | 14 | 0 |
| createBlock() | 7 | 0 |
| Combination Tests | 6 | 0 |
| **Total** | **27** | **0** |

**Result: PASSED — 27/27 tests (100%)**

Completed the remaining transaction and UTXO handling methods in BlockChain.java.

The implementation passed all 27 provided autograder tests, including block processing, transaction validation, double-spending scenarios, blockchain forks, cutoff rules, and block creation.

### Integration Status

- Implementation committed and pushed to GitHub.
- Implementation Pull Request #3 created.
- Documentation Pull Request #2 updated.
- Final testing of the merged main branch remains pending.
