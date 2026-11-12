[Genie install instructions here](https://github.com/GenieClient/Genie4/wiki/01.-Installation)

To run Lich from Genie, you need to give Genie two paths: the `Ruby Location` (Genie's `rubypath`) and the `Lich Location` (Genie's `lichpath`).

## Ruby Location

The Ruby4Lich5 installer creates a `current` folder inside your Ruby4Lich5 folder that always points at the installed Ruby version, so this path stays the same when Lich updates bring a newer Ruby:

`#config rubypath C:/Ruby4Lich5/current/bin/rubyw.exe`

If you installed Ruby4Lich5 somewhere other than `C:\Ruby4Lich5`, use `current\bin\rubyw.exe` inside that folder. If you don't have a `current` folder, your Ruby4Lich5 install is older than this feature; re-run the latest Ruby4Lich5 installer to get it.

## Lich Location

If you chose the "Place in Ruby4Lich5" option during install (the DragonRealms default), your Lich Location is:

`#config lichpath C:/Ruby4Lich5/Lich5/lich.rbw`

If you put Lich somewhere else, point `lichpath` at the `lich.rbw` file in that folder. Running `;version` in Wrayth shows where your Lich is installed.

## Save and connect

Then we run `#config save`

At this point, if you have been very lucky... you should be able to `#lc` and everything should work as expected.

[Additional details about using Lich with Genie in the Genie wiki](https://github.com/GenieClient/Genie4/wiki/02.-Connecting-and-Profiles#lich-connect)
