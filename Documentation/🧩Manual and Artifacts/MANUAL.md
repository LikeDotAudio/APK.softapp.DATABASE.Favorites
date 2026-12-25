# DATABASE.Favorites manual

## Purpose

This folder puts the **Favorites** tile on the Launch Pad. The tile opens the Favorites screen of the Scanalyzer.

## Before you start

- You need the APK.audio operating system.
- You must build the Scanalyzer front end.

## Install and start

1. There is nothing to install in this folder.
2. Open the Launch Pad.
3. Open the tile **Favorites** in the DATABASE folder.

## Operate

1. Open a sample library in the Scanalyzer.
2. Play a sample.
3. Press the F key to add the sample to the favorites.
4. You can also tap the star in the footer.
5. Open the **Favorites** tile to see only the starred samples.

## Screen

The picture shows the real Favorites screen with no library loaded. The table is at the top. The sample view is below it. The transport buttons are at the bottom.

![Favorites window of the Scanalyzer with an empty list](../📸Shots/favorites-window.png)

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| "No favorites yet" | No sample has a star. | Play a sample and press F. |
| No tile | The OS display lost its `launcher` field. | Check `OS/Scanalyzer Favorites/display.json`. |
| The window is empty | The Scanalyzer build is absent. | Run the build in `Web_Front`. |

## Limits

- This folder has no code. Change the tile in the OS display only.
- The star list belongs to the Scanalyzer.
