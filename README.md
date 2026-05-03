# DevOps Assignment — Answers

## How did you test your pipelines?

I tested the pipelines by creating them directly in Jenkins using the "Pipeline script from SCM" option,
pointing to this repository and the respective branch (TaskB or TaskC).
Each stage was verified by checking the Jenkins console output. I also ran each shell command
manually on the machine first (doxygen -g, sed commands, tar) to confirm they worked before
putting them into the Jenkinsfile.

## How did you test Repo C Python parser?

I tested the parser locally by first running doxygen manually to produce a `doxygen_warnings.log` file,
then running:

```bash
python3 parser.py doxygen_warnings.log
```

I checked that `warnings_output.csv` was created and contained the correct columns: Line, File, Message.
I also tested with an empty file and a file with non-standard lines to confirm those were skipped correctly.

## What is the advantage of using Git LFS for Repo A (which contains binaries)?

Git LFS (Large File Storage) stores large binary files (like the generated HTML docs and images in doc.tar.gz)
outside the main Git repository. The advantages are:

- The `.git` folder stays small — binary files are not stored in every commit's history
- Cloning and fetching the repo is much faster for other developers
- Only the binary files you actually need are downloaded, not the entire history of large files
- GitHub has a file size limit (100MB); LFS allows files larger than that

## How to adjust the repository to support LFS?

### The Git way (command line):

```bash
# Install git-lfs
sudo apt install git-lfs

# Enable lfs in your git config
git lfs install

# Tell LFS which files to track (example: track all .gz and .tar files)
git lfs track "*.tar.gz"
git lfs track "*.gz"

# This creates a .gitattributes file — commit it
git add .gitattributes
git commit -m "Add Git LFS tracking for binary files"
git push
```

Useful links:
- Official docs: https://git-lfs.github.com/
- GitHub guide: https://docs.github.com/en/repositories/working-with-files/managing-large-files/configuring-git-large-file-storage

### Easier alternatives:

- **GitHub UI**: Go to your repository settings → click "Git LFS" to enable it, then use the command above to track file types.
- **GitHub Desktop app**: Supports LFS out of the box with a checkbox option when committing large files.
- **BFG Repo Cleaner**: If you already have large files committed in history, use [BFG](https://rtyley.github.io/bfg-repo-cleaner/) to migrate them to LFS retroactively.
