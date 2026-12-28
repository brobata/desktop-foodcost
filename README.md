# Free Food Cost for desktop

Recipe and menu costing on your own computer, for Windows, Mac and Linux. It needs no
account and no internet, and your kitchen stays on your computer. It is the same Free Food
Cost as [freefoodcost.com](https://freefoodcost.com), running locally.

![Dashboard](docs/screenshots/dashboard.png)

## Download

Version 1.0.0 ([all releases](https://github.com/brobata/desktop-foodcost/releases))

| Computer | Download | To open it |
|---|---|---|
| Windows 10 or 11 | [Free-Food-Cost-1.0.0-win-x64.zip](https://github.com/brobata/desktop-foodcost/releases/download/v1.0.0/Free-Food-Cost-1.0.0-win-x64.zip) | Right-click the zip, then **Extract All**. Open the folder and run **Free Food Cost**. If Windows says it protected your PC, click **More info**, then **Run anyway**. |
| Mac with Apple silicon (M1 or later) | [Free-Food-Cost-1.0.0-mac-arm64.dmg](https://github.com/brobata/desktop-foodcost/releases/download/v1.0.0/Free-Food-Cost-1.0.0-mac-arm64.dmg) | Drag Free Food Cost into Applications and open it. If the Mac won't open it, go to **System Settings**, then **Privacy & Security**, and click **Open Anyway**. |
| Linux (64-bit) | [Free-Food-Cost-1.0.0-linux-x86_64.AppImage](https://github.com/brobata/desktop-foodcost/releases/download/v1.0.0/Free-Food-Cost-1.0.0-linux-x86_64.AppImage) | Make it executable (`chmod +x`), then run it. |

The app isn't code-signed yet, which is why Windows and the Mac ask before opening it the
first time.

## What it does

- **Plates and recipes**, costed line by line, with sub-recipes, food cost against your
  target and the cost per unit.
- **Ingredients** with case prices, price history, vendors and allergens.
- **Allergens** carried from ingredients up through recipes to plates.
- **Backups** every day, plus a backup or restore whenever you want (Kitchen menu).
- **A password**, if you want one. You choose at setup whether the app asks for one or just
  opens, and you can change it later from Kitchen, then **Lock and password**.

| | |
|---|---|
| ![A recipe costed line by line](docs/screenshots/recipe.png) | ![Plates with cost, menu price and food cost](docs/screenshots/plates.png) |
| ![First launch](docs/screenshots/setup.png) | |

## Coming from the original Desktop Food Cost

Open the new app, then choose **Kitchen**, then **Bring over from the old Desktop Food
Cost…**. It finds the old app's data on this computer, reads it without changing it, and
brings over your ingredients with their prices and price history, your recipes and
sub-recipes, your plates and your allergens. The app makes a backup first.

The original app is described in [LEGACY.md](LEGACY.md). It is no longer developed, and its
code stays in this repository for reference.

## Updates

When it opens, the app checks for a newer version and offers to download it. Install the new
version over the old one: your kitchen stays where it is, and the app saves a copy of it
before the new version opens it. The check sends nothing about you or your kitchen. You can
turn it off in **Help**, then **Check for updates when opening**.

## Made by

[Brobata, LLC](https://brobata.com)
