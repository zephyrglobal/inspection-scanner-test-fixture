# Scanner test fixture

A deliberately tiny public repository used to check that repository scanners
(for example gitleaks and trufflehog) can clone a repository that stores a
file in **Git LFS**.

- `data/sample.bin` is stored in Git LFS. It contains only a repeated plain-English sentence.
- There is no application code here, no credentials, and nothing shaped like a secret.

Expected result for a secret scanner: **zero findings**.
