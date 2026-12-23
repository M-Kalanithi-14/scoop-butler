# Scoop bucket for Butler and Alfred

```powershell
scoop bucket add butler https://github.com/M-Kalanithi-14/scoop-butler
scoop install butler/butler   # command line
scoop install butler/alfred   # desktop app
```

> [!WARNING]
> **Butler 1.1.0 and Alfred 1.2.2 have known problems that are not repaired yet.** Butler 1.2.0 and Alfred 1.3.0 will repair them.
>
> - Use `butler clone` and `butler pull` only with folders from people you trust. A harmful remote folder can place files in the hidden .git and .butler folders of your project. This can start foreign programs on your computer. (butler command line)
> - Do not use this version in a folder that is also a Git repository. It also saves the hidden .git folder, and Git can lose its newest commits. If you must: before you save the first version, make a file named `.butlerignore` with the line `.git/` in the project folder. If .git is already saved in a version, this does not help: keep a copy of .git in another place first.
> - If only the letter case of a file name is different between two branches, the file can be missing on Windows after you change the branch. Run `butler status`, do not save a version, then run `butler restore <file>`.
>
> Details: https://m-kalanithi-14.github.io/butler/docs/releases.html

Project: https://github.com/M-Kalanithi-14/butler. Licence of the manifests: MIT.
