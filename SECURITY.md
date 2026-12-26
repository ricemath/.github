# Report a security problem

This page is for all ricemath repositories.

**First choice: a private report on GitHub.** Open the repository of the library, select **Security**, then
**Report a vulnerability**. Only the maintainer can read the report.

**No GitHub account?** Send a mail to requests@ricemath.com. Write "Security" and the name of the library in the subject.

Please do not open a public issue for a security problem.

## What to write

- the library, its version, and the language package (for example the Python package `pyrmathbeams` 0.1.2)
- what an attacker can do
- the smallest input or program that shows the problem

## What is a security problem here

Examples: a read or a write outside a buffer in the C library, a crash from input that the documentation permits, or a
published package that has content that is not in the repository. A wrong number is a normal fault: open an issue for it.

## Supported versions

Only the newest version of each library gets corrections. There is no promised time for an answer.
