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
> **Warning, updated 25 December 2026.** Butler up to 1.2.0 and Alfred up to 1.3.0: use shared folders and project folders only from people that you trust. A harmful folder can place files outside your project folder. With `butler pull`, a harmful shared folder can also replace files that are already there. Comparing versions in such a project can start a program that somebody else chose. A repair is planned. Details: https://m-kalanithi-14.github.io/butler/docs/releases.html
>
> **Clinical profile, all versions up to Butler 1.2.0 and Alfred 1.3.0: the audit log misses some actions.** These leave no line: delete a tag or milestone, rename or change a branch, a merge that only moves the branch forward, pull, push and stash. Write them down by hand until a later version repairs this.
>
> **Do not use the update button of Alfred 1.2.0 to 1.3.0, or `butler update` of Butler 1.1.0.** The button installs a second Alfred, and the copy from Scoop stays old. `butler update` of 1.1.0 replaces the file without telling Scoop. Use `scoop update`, then `scoop update butler alfred`. Do you have a second Alfred already? Uninstall it in the Windows Settings, under Apps. Your projects stay.

Project: https://github.com/M-Kalanithi-14/butler. Licence of the manifests: MIT.
