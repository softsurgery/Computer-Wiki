## 1. What is a Git submodule?

A **Git submodule** is a Git repository embedded inside another Git repository.

It allows you to include external projects or shared libraries in your project while keeping their Git history and version control independent.

Example:

```
my-project/
├── .git/
├── .gitmodules
├── src/
├── packages/
│   ├── library-a/       # Git submodule
│   └── library-b/       # Git submodule
└── README.md
```

The parent repository tracks a specific commit of each submodule, rather than tracking all its files directly.

## 2. Adding a submodule

To add an external repository:

```
git submodule add <repository-url> <path>
```

Example:

```
git submodule add git@github.com:softsurgery/softsurgery-abstractions.git packages/softsurgery-abstractions
```

This creates or updates the `.gitmodules` file, creates the submodule directory, and records the submodule's commit in the parent repository.

## 3. Cloning a project with submodules

When cloning a project containing submodules:

```
git clone --recurse-submodules <repository-url>
```

If you already cloned the project without initializing its submodules:

```
git submodule update --init --recursive
```

|Option|Description|
|---|---|
|`--init`|Initializes uninitialized submodules|
|`--recursive`|Also initializes nested submodules|
|`--update`|Checks out the commit recorded by the parent repository|

## 4. Updating submodules

Update a submodule to the commit recorded by the parent repository:

```
git submodule update --recursive
```

Update submodules to their latest remote-tracking commits:

```
git submodule update --remote --recursive
```

> **Note:** `--remote` can move a submodule to a newer commit than the one currently recorded by the parent. Commit the updated submodule reference in the parent repository if you want to share that change.

## 5. Working inside a submodule

A submodule is an independent Git repository. You can enter it and work normally:

```
cd packages/softsurgery-abstractions

git checkout main
git pull origin main
```

After making changes:

```
git add .
git commit -m "Update abstractions"
git push
```

Then return to the parent repository:

```
cd ../..
```

Git will detect that the submodule now points to a different commit. Commit this reference update in the parent repository:

```
git add packages/softsurgery-abstractions
git commit -m "Update abstractions submodule"
git push
```

## 6. Useful commands

|Command|Purpose|
|---|---|
|`git submodule status`|Show submodule status|
|`git submodule init`|Initialize submodules|
|`git submodule update`|Check out recorded commits|
|`git submodule update --init --recursive`|Initialize and update all submodules|
|`git submodule update --remote`|Update to remote-tracking commits|
|`git submodule sync --recursive`|Synchronize submodule URLs|
|`git submodule foreach 'git status'`|Check the status of all submodules|
|`git submodule deinit -f <path>`|Deinitialize a submodule|

## 7. Understanding `.gitmodules`

The `.gitmodules` file is maintained in the root repository and describes its submodules.

Example:

```
[submodule "packages/softsurgery-abstractions"]
    path = packages/softsurgery-abstractions
    url = git@github.com:softsurgery/softsurgery-abstractions.git
```

It tells Git:

- **path:** Where the submodule is located.
- **url:** Where its repository can be found.

## 8. Removing a submodule

To remove a submodule properly:

```
git submodule deinit -f packages/softsurgery-abstractions

git rm -f packages/softsurgery-abstractions

rm -rf .git/modules/packages/softsurgery-abstractions

git commit -m "Remove abstractions submodule"
```

> **Caution:** This removes the submodule from the parent repository, but does not delete its remote GitHub repository. Make sure you have no uncommitted work in the submodule before removing it.

## 9. Common problems and solutions

|Problem|Solution|
|---|---|
|Submodule directory is empty|`git submodule update --init --recursive`|
|Submodule URL changed|`git submodule sync --recursive`|
|Submodule has local changes|Commit, stash, or discard them|
|Submodule points to an old commit|`git submodule update --remote`|
|Nested submodules are missing|`git submodule update --init --recursive`|
|Submodule Git metadata conflicts|Inspect `.git/modules/` and `.gitmodules` before removing stale metadata|

## 10. Recommended workflow

### Step 1: Clone the main repository

```
git clone --recurse-submodules <repository-url>
```

### Step 2: Develop inside the submodule

```
cd packages/library-a
```

### Step 3: Commit and push submodule changes

```
git add .
git commit -m "Update library"
git push
```

### Step 4: Update the parent repository reference

```
cd ../..
git add packages/library-a
git commit -m "Update library submodule"
git push
```

### Step 5: Other developers retrieve the update

```
git pull
git submodule update --init --recursive
```

## Key things to remember

1. A submodule is an independent Git repository.
2. The parent repository stores a reference to a specific submodule commit.
3. Changes inside a submodule must be committed and pushed separately.
4. The parent repository must also commit the updated submodule reference.
5. Use `--recurse-submodules` when cloning projects that depend on submodules.

**Golden rule:** Push the submodule commit first, then push the parent repository's updated reference. Otherwise, other developers may not be able to retrieve the referenced commit.