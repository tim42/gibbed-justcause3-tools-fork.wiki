# SkyFortressPacker

If windows had bash, this would have been a shell script. `SkyFortressPacker` allow mods to work with the sky-fortress dlc without too much complexity.

Under the hood, `SKyFortressPacker` packs the `dropzone_sky_fortress` folder into a `game3.tab` and a `game3.arc` files that will be created in the `dlc_win64/sky_fortress` folder. This tricks JC3 making it thinking that there's one more game archives in the dlc than there is, and as if two files with the same name are present the game only retain the last one, the mods have precedence over the DLC content.