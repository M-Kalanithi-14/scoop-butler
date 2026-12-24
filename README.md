# Scoop bucket for Butler and Alfred

```powershell
scoop bucket add butler https://github.com/M-Kalanithi-14/scoop-butler
scoop install butler/butler   # command line
scoop install butler/alfred   # desktop app
```

> [!WARNING]
> **Update Butler 1.1.0 and older, and Alfred 1.2.2 and older.** They have faults that can lose data or, with `butler clone` and `butler pull` from a harmful folder, start foreign programs. Butler 1.2.0 and Alfred 1.3.0 repair them.
>
> Update: `scoop update`, then `scoop update butler alfred`. Details: https://m-kalanithi-14.github.io/butler/docs/releases.html

Project: https://github.com/M-Kalanithi-14/butler. Licence of the manifests: MIT.
