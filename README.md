What is Version Control?
Version control is a system that helps developers track changes made to files over time. It allows you to go back to previous versions, collaborate with others, and manage code efficiently.

---

Difference Between Git and GitHub

| Git | GitHub |
|-----|--------|
| A version control system | A cloud-based hosting platform |
| Works locally on your computer | Works online |
| Tracks changes in code | Stores and manages Git repositories |
| Command-line tool | Web interface + collaboration tools |

---

3 GitHub Alternatives
1. GitLab  
2. Bitbucket  
3. SourceForge  

---

Difference Between `git fetch` and `git pull`

- **git fetch**  
  Downloads changes from a remote repository but does NOT merge them into your working branch.

- **git pull**  
  Downloads changes AND automatically merges them into your current branch.

---

Git Rebase (Simple Explanation)

Git rebase is used to move or combine a sequence of commits to a new base commit. It makes your project history cleaner and more linear.

### Command:
```bash
git rebase branch-name

Git cherry-pick allows you to take a specific commit from one branch and apply it to another branch.
git cherry-pick commit-hash


Stage and Commit Changes
```bash
git add README.md
git commit -m "Added detailed README explanations"