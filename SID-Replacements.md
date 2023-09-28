Not all SID replacements will work correctly with ReSeed.

This is because for technical reasons the SID is clocked at a lower frequency than what it gets on the C64 (~886 vs ~985 kHz). Some SID replacements do not use this clock signal at all and just assume C64 frequency (I guess), leading to incorrect data transfers. This is the case with the [SwinSID](http://www.tolaemon.com/nss/), for instance (but this might change now that Daniel Mantione has [reconstructed the firmware sources](https://github.com/dmantione/swinsid), great job!).

On the contrary, the [ARMSID](https://www.nobomi.cz/8bit/armsid/index_en.php) is confirmed to be working well (thanks root42!).

There is also an undergoing effort in order to get the [SIDkick](https://github.com/frntc/SIDKick) working which, being open source, will be my strongest recommendation.