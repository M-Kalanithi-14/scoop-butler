# Scoop bucket for Butler and Alfred

```powershell
scoop bucket add butler https://github.com/M-Kalanithi-14/scoop-butler
scoop install butler/butler   # command line
scoop install butler/alfred   # desktop app
```

> [!WARNING]
> **Update Butler 1.1.0 and older, and Alfred 1.2.2 and older.** They have faults that can lose data or, with `butler clone` and `butler pull` from a harmful folder, start foreign programs. Butler 1.2.0 and Alfred 1.3.0 repair them, except one for shared folders: see below.
>
> Update: `scoop update`, then `scoop update butler alfred`. Details: https://m-kalanithi-14.github.io/butler/docs/releases.html
>
> **Use `butler clone` and `butler pull` only with shared folders where you trust every person who can change them (Butler 1.0.0 to 1.2.0).** A harmful shared folder can place files outside your project folder, or in the hidden `.butler` folder. This can start foreign programs on your computer. The next version of Butler will repair this.
>
> **Do not open a project folder from a person you do not trust (all versions up to Butler 1.2.0 and Alfred 1.3.0).** A project folder that holds a harmful version can place files outside that folder, for example when you change the branch. This can start foreign programs on your computer. Ask for the plain files, without the hidden `.butler` folder. The next versions of Butler and Alfred will repair this.
>
> **Clinical profile, all versions up to Butler 1.2.0 and Alfred 1.3.0: the audit log misses some actions.** These leave no line: delete a tag or milestone, rename or change a branch, a merge that only moves the branch forward, pull, push and stash. Write them down by hand until a later version repairs this.
>
> **Do not use the update button of Alfred 1.2.0 to 1.3.0, or `butler update` of Butler 1.1.0.** The button installs a second Alfred, and the copy from Scoop stays old. `butler update` of 1.1.0 replaces the file without telling Scoop. Use `scoop update`, then `scoop update butler alfred`. Do you have a second Alfred already? Uninstall it in the Windows Settings, under Apps. Your projects stay.

Project: https://github.com/M-Kalanithi-14/butler. Licence of the manifests: MIT.
