#cpsc_459_project_03_blockchain

## macOS build commands

The `grading-2/README` uses semicolons, which are for Windows. macOS uses
colons (`:`) in Java classpaths.

Compile the starter sources:

```sh
cd "starter code-2"
javac -cp "rsa.jar:." *.java
```

Compile only `Transaction.java` and the class it depends on:

```sh
cd "starter code-2"
javac -cp "rsa.jar:." Transaction.java
```

Compile and run the grading test (after implementing `BlockChain.java`):

```sh
cd grading-2
javac -cp "blockChainGrader.jar:scroogeCoinGrader.jar:algs4.jar:rsa.jar:../starter code-2:." \
  -sourcepath "../starter code-2" DropboxTestBlockChain.java
java -cp "blockChainGrader.jar:scroogeCoinGrader.jar:algs4.jar:rsa.jar:../starter code-2:." \
  DropboxTestBlockChain
```


## Course Information

**Course:** CPSC 459 — Blockchain  
**Semester:** Fall 2026  
**Section:** 01 (18381)  
**Project:** Project 3 — Blockchain  

## Team Members

| Name | Email Address | Responsibility |
|---|---|---|
| Khoa Do | khoado@csu.fullerton.edu | Architecture, Genesis Block, and Integration |
| Terry Li | yli164@csu.fullerton.edu | Block Acceptance and Blockchain Pruning (Member 2) |
| Elnaz Vakili | elnaz0@csu.fullerton.edu | Transaction Validation, UTXO Handling (Member 3), Testing, Documentation, and Submission |
| Alexander Sanchez | alexandersanchez@csu.fullerton.edu | Contribution pending confirmation |
| Beth Le | elizabethdle@csu.fullerton.edu | Contribution pending confirmation |


## Testing and Verification

**Test Date:** November 29, 2026  
**Environment:** macOS, OpenJDK 21.0.12  
**Autograder:** Provided CPSC 459 Blockchain Autograder

### Final Local Testing Results

| Test Category | Passed | Failed |
|---|---:|---:|
| processBlock() | 14 | 0 |
| createBlock() | 7 | 0 |
| Combination Tests | 6 | 0 |
| **Total** | **27** | **0** |

**Result: 27/27 tests passed (100%).**

The completed implementation successfully passed the provided tests covering transaction validation, UTXO handling, double spending, blockchain forks, block creation, and cutoff rules.

These results were obtained from the local implementation branch. Final verification of the merged main branch is pending.

For detailed testing documentation, see [TESTING_REPORT.md](TESTING_REPORT.md).



## Submission Notes

- The required Canvas deliverables are `BlockChain.java` and the README.
- One designated team member will submit the final project.
- The local implementation passed all 27 autograder tests on November 29, 2026.
- Final verification of the merged `main` branch is pending.
- No extra credit was requested.
