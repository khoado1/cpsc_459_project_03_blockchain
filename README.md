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

The project uses the provided blockchain autograder containing 27 tests.

Initial testing was performed on November 25, 2026, using macOS and OpenJDK 21.0.12.

The Java source files compiled successfully with two deprecation warnings. The autograder started but stopped during the first test because the `BlockChain` constructor was incomplete in the tested version.

For detailed results, see [TESTING_REPORT.md](TESTING_REPORT.md).

## Submission Notes

- Only `BlockChain.java` and the required README file should be submitted to Canvas.
- One designated team member will submit the final project.
- Final testing will be performed after all implementation changes are merged.
- Final autograder results are pending.