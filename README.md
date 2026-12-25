# FreeCAD addons

My FreeCAD addons in one place, installable from FreeCAD's Addon Manager. This is an Addon Manager catalog: FreeCAD's official catalog plus the addons listed below. Point FreeCAD at it and the Addon Manager lists all of them, with descriptions, versions and icons, and installs and updates them like any official addon.

Live list: <https://i-machine-things.github.io/freecad-addons/>

## Use it

Add this repository to the Addon Manager once, and it lists every addon below:

1. In the Addon Manager's settings, under **Custom repositories**, add `https://github.com/i-machine-things/freecad-addons` with branch `main`.
2. Close the settings. The Addon Manager now lists **i-machine-things addons** (FreeCAD 1.1 shows it as **freecad-addons**). Install it.
3. Restart FreeCAD.
4. Back in the Addon Manager's settings, remove the custom repository you added in step 1. The addon stays installed, and now updates from this catalog, which is what lets it offer the other addons.

The next time you open the Addon Manager, it offers to install the addons under **Released** and **Not mine, but I use them** below, in a dialog that calls them missing dependencies. It offers only the ones that show in your FreeCAD version and aren't installed yet. **Yes** installs all of them. **Ignore** installs none, and the Addon Manager doesn't ask about those again, only about addons added to the list later. To pick only some, click **Ignore** and install those one by one. If you set the catalog address yourself (below), the same dialog comes up when you install **i-machine-things addons**.

Installing it points the Addon Manager at this catalog: its `Init.py` sets the catalog address when FreeCAD starts. The Addon Manager's settings have no field for that address.

Or set the address yourself instead: open the Python console (View, Panels, Python console), paste this line and restart FreeCAD:

```python
FreeCAD.ParamGet("User parameter:BaseApp/Preferences/Addons").SetString("addon_catalog_cache_url", "https://i-machine-things.github.io/freecad-addons/addon_catalog_cache.zip")
```

To go back to only the official catalog, uninstall **i-machine-things addons** if you installed it, then paste this line and restart FreeCAD:

```python
FreeCAD.ParamGet("User parameter:BaseApp/Preferences/Addons").RemString("addon_catalog_cache_url")
```

Works with the Addon Manager in FreeCAD 1.1 and 26.3. In the Addon Manager, search for **i-machine-things** to show only the addons below, or **wip** for the work in progress. Work in progress also has "(WIP)" after its name.

If one of these addons is set up as a custom repository in the Addon Manager's settings, remove it there. A custom repository takes priority over the catalog entry with the same name.

If you installed the original LiveSectionAnalyzer before switching to this catalog, uninstall it in the Addon Manager, restart FreeCAD, then install LiveSectionAnalyzer again to get the fork. Updating it is not enough: the Addon Manager updates an installed addon from the repository it was first cloned from, so the original would keep updating instead of the fork. A copy that was not installed with git (from a zip, or copied in by hand) has no such link, and the Addon Manager replaces it with the fork on the next update.

## Addons

An addon with versions in the FreeCAD column only shows in the Addon Manager of those FreeCAD versions.

<!-- addons:start -->

### Released

| Addon | Installs as | Source | FreeCAD |
|---|---|---|---|
| estimateWB (fork) | `Mod/estimateWB` | [i-machine-things/estimateWB](https://github.com/i-machine-things/estimateWB) `custom` |  |
| In-process Stock | `Mod/freecad-inprocess-stock` | [i-machine-things/freecad-inprocess-stock](https://github.com/i-machine-things/freecad-inprocess-stock) `main` | 26.3.0 and later |
| CAM Cutter Comp | `Mod/freecad-cam-cutter-comp` | [i-machine-things/freecad-cam-cutter-comp](https://github.com/i-machine-things/freecad-cam-cutter-comp) `main` | 26.3.0 and later |
| CAM WCS | `Mod/freecad-cam-wcs` | [i-machine-things/freecad-cam-wcs](https://github.com/i-machine-things/freecad-cam-wcs) `main` | 26.3.0 and later |
| Shop Floor Setup Sheet | `Mod/freecad-shop-floor-setup-sheet` | [i-machine-things/freecad-shop-floor-setup-sheet](https://github.com/i-machine-things/freecad-shop-floor-setup-sheet) `main` | 26.3.0 and later |

### Work in progress

| Addon | Installs as | Source | FreeCAD |
|---|---|---|---|
| Weld | `Mod/Weld` | [i-machine-things/freecad-weld](https://github.com/i-machine-things/freecad-weld) `master` |  |
| DXF Export Units | `Mod/DXFExportUnits` | [i-machine-things/DXFExportUnits](https://github.com/i-machine-things/DXFExportUnits) `main` | 1.1.3 and later |
| Hole Count | `Mod/freecad-holecount` | [i-machine-things/freecad-holecount](https://github.com/i-machine-things/freecad-holecount) `master` |  |

### Not mine, but I use them

| Addon | Installs as | Source | FreeCAD |
|---|---|---|---|
| Pimp My FreeCAD | `Mod/PimpMyFreeCAD` | [sedatkrn/PimpMyFreeCAD](https://github.com/sedatkrn/PimpMyFreeCAD) `main` |  |
| LiveSectionAnalyzer (fork) | `Mod/LiveSectionAnalyzer` | [i-machine-things/FreeCAD-LiveSectionAnalyzer](https://github.com/i-machine-things/FreeCAD-LiveSectionAnalyzer) `main` |  |

### Left out of the official catalog

- **Estimate**: The original of estimateWB. Both install the same freecad.estimateWB Python package, so FreeCAD can only load one of them.
- **LiveSectionAnalyzer**: The original of LiveSectionAnalyzer (fork). Both install to Mod/LiveSectionAnalyzer, so the fork, with its fixes, is listed instead.

<!-- addons:end -->

## How it works

FreeCAD's Addon Manager reads one catalog file. The setting above points it here instead of at addons.freecad.org. The Addon Manager downloads `addon_catalog_cache.zip` again whenever the hash in `addon_catalog_cache.zip.sha256` changes.

Every hour, [the publish workflow](.github/workflows/publish.yml) runs `build.py`, which:

1. Downloads the official catalog and checks it against its hash.
2. Removes the addons under `hide` in `addons.json`.
3. Clones each addon listed in `addons.json` at its branch. From each clone it reads the same files FreeCAD's own catalog generator reads: `package.xml`, the icon, `requirements.txt` and `metadata.txt`. It also reads the time of the last commit, which is how the Addon Manager spots updates.
4. Adds the search tags, and "(WIP)" to the work in progress names. These changes are only in the catalog's copy of `package.xml`: each addon still installs with its own files.
5. Lists this repository itself, as `freecad-addons`, with the addons of the sections under `catalog_addon` `offer` as dependencies in its catalog copy of `package.xml`. That is how it offers to install them. They are only in the catalog's copy, because the Addon Manager treats a dependency it can't find in its catalog as a Python package and offers to pip install it. For the same reason it uses one catalog entry per FreeCAD version limit, so each FreeCAD only sees the addons it shows.
6. Publishes the catalog zip, its hash and the index page to GitHub Pages, if the catalog changed.

Official addons normally download from a copy stored next to the official catalog. The Addon Manager looks for that copy next to whichever catalog it loaded, so this catalog clears that path, and the Addon Manager downloads official addons from their own git hosts instead.

If a build fails, nothing is published, and the Addon Manager keeps the last catalog it downloaded. That includes the official addons, which then stop getting updates until the build is fixed.

## Adding or moving an addon

Edit `addons.json`, run `python3 build.py --readme` to update the list above, and push. Each addon is keyed by its install folder name, which must not already be in the official catalog. Its fields:

- `repository` and `git_ref` (a branch or tag): where it installs from.
- `name`: its name in this README. The Addon Manager uses the name in its `package.xml`.
- `official: true`: list an addon from the official catalog in a section, instead of giving a repository.
- `package_xml`: a file in `metadata/`, for an addon with no `package.xml` of its own. The Addon Manager shows it before install, but it is never installed. The version comes from the date of the last commit.
- `icon`: an icon path in the addon's repository, when its `package.xml` names none.
- `freecad_min` and `freecad_max`: hide the addon from other FreeCAD versions.

`catalog_addon` describes this repository's own catalog entry. Its `offer` lists the section IDs (`released`, `wip`, `used`) whose addons it offers to install. An offered addon can have `freecad_min` but not `freecad_max`: the build fails rather than offer an addon a FreeCAD can't see.

`python3 build.py` builds the catalog into `dist/` locally. It needs Python 3.9 or newer and git.

## Publishing

- **Switching publishing on or off:** nothing publishes unless the repository variable `PUBLISH` is `true`. Set it to anything else to stop publishing.
- **Rehearsing:** a manual run of the workflow (Actions, Publish catalog, Run workflow) is a rehearsal unless you untick **rehearse**. A rehearsal builds the catalog and keeps it as the run's `catalog` artifact, so you can try it before publishing.
- **Keeping the hourly runs alive:** GitHub turns off scheduled workflows in a repository with no activity for 60 days. Any push turns them back on, or so does re-enabling the workflow on the Actions tab.
