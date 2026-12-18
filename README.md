# Simple CI/CD & Branch Protection

This project uses GitHub Actions and branch protection to make sure README.md exists before anything is merged into main

# Steps I Followed
1. Created the workflow file in .github/workflows/ci.yml so GitHub Actions picks it up automatically.
2. Added the check script in scripts/check.sh to verify that README.md is present.
3. Pushed both files to main so GitHub Actions ran once and registered the validate check.
4. Set up branch protection on main requiring 1 reviewer approval and the validate status check to pass before merging.
5. Created a feature branch, added README.md and pushed it to GitHub.
6. Opened a Pull Request into main waited for the check to pass and approval and merged it.
