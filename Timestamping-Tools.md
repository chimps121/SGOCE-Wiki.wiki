## Skug Stamper

[Skug Stamper](https://github.com/hugh-braico/skug-stamper) is a utility that parses through Skullgirls vods and does two things:

- prints a list of timestamps for YouTube descriptions
- writes out a [tunawithbacon-formatted csv file](https://github.com/Servan42/TWB_Parser/blob/master/List_of_CharactersCode_Regions_Versions.md) for importing to [slowtrainroll.in](https://github.com/chimps121/SGOCE-Wiki/wiki/slowtrainroll.in)

It's most useful for netplay matches because it can parse usernames of the players. See the [github page](https://github.com/hugh-braico/skug-stamper) for more info.

## yt-timestamp-to-twb

[yt-timestamp-to-twb](https://github.com/hugh-braico/yt-timestamp-to-twb) is a utility that takes YouTube description timestamps (as well as some extra options) and attempts to convert them to a [tunawithbacon-formatted csv file](https://github.com/Servan42/TWB_Parser/blob/master/List_of_CharactersCode_Regions_Versions.md) for importing to [slowtrainroll.in](https://github.com/chimps121/SGOCE-Wiki/wiki/slowtrainroll.in).

It's most useful for importing international offline sets which often already have timestamps of some kind.

## twb-to-yt-timestamp

[twb-to-yt-timestamp](https://github.com/hugh-braico/twb-to-yt-timestamp) does exactly what you'd expect, it simply converts an already-completed [tunawithbacon-formatted csv file](https://github.com/Servan42/TWB_Parser/blob/master/List_of_CharactersCode_Regions_Versions.md) to YouTube video description timestamps.

It's mainly useful for when Skug Stamper produces a lot of errors or false positives, so it's easier to fix up the csv and then run it through this instead of fixing up both.

