# The fork goals and what I'm trying to fix.

The initial idea behind all this was not to continue abandoned project (it actually was not completely abandoned when I started) but 
to make working (probably not brilliant and not polished) windows driver what will not require yearly license payments (and not to depend on some corporate monkey business at all) and keep the my own cluster running.

I made a homelab project initially based on BaxterPad's 2019th setup (it proved to be completely wrong idea, but I had put too much money and effort to it to replace by something completely different)

He started from this: https://www.reddit.com/r/DataHoarder/comments/8ocjxz/200tb_glusterfs_odroid_hc2_build/ and later switched to https://www.reddit.com/r/helios64/comments/k9y2u4/5_node_200tb_helios64_build_update/ - this was his last (known for me) design, and I can't find his odroid-based intermediate one already migrated to lizardfs, but the idea I accepted was a mix of his first gluster-based attempt and this later one (also totally wrong, he seems never learned from his mistakes ;)

My setup is also a bunch of HC2's (boards not produced anymore, development and support stopped, so I locked onto ubuntu 18 with their hand-made kernel) initially with lizardfs 3.12 from the standard ubuntu package.
It already had some issues, part of which were fixed by OnlyJob debian maintainer, so I actually took his work as the foundation of my own.

I'm not an opensource and particularly linux fan (both are crap). Most of my everyday tasks are windows-backed and I need reliable and reasonable fast ... ok... at least not snaily slow access to my storage from windows.

I played with their "ganesha plugin", it looked like an easy target, but found the ganesha nfs itself is completely crappy shit-software. (\*)
I tried to buy windows driver from lizardfs.com but their prices were ridiculous. (they tried to sell me "support" I never needed, especially not from them)
I looked at samba... the gluster had an almost-working samba plugin, and lizardfs had something like an api... but writing a samba plugin for samba 4.7 (the one shipped with ubuntu18) proved to be a hard and silly task (they later completely changed vfs api so new versions need complete rewrite - much simplier, but absolutely different, most of ubuntu18 era code became dead)

So I resorted to most simple way of doing thing - just compile lizardfs code for windows target and add some shim to replace fuse calls with something available on windows.
Most of the work was already done - one of the teams behind lizardfs had made an almost-working port to windows, and there are even TWO fuse-api drivers made by enthusiasts - the old Dokan/dokany and the newer winfsp.

Actually, it worth only bunch of small shim fixes there and here, and relatively small vibecoded shim translating fuse to winfsp api (winfsp had no lowlevel fuse api... until claude wrote one) - so you may download it from releases page. (yes, it's compatible with stock 3.12 and even probably 3.13 without high-redundant goals like ec(3,3))

But during both this work and the routine maintenance of the cluster, I dived too deep into the code. If I had known that all in advance, I would never started and would never used lizardfs at all.

A few facts:

1. the lizardfs developers (even of the great-good era!) were exceptionally poor in coding and somewhat great in hiding they incompetence. So not only did their code have issues, they tried to hide them instead of fixing properly.
    - the worst story, of course, was the 3.13pre data-eater. Which fired exactly because they actually tried to hide they previous mistake without giving any info to users. And made another TWO fatal ones. One was caught, second stayed unresolved for 5 years.
    -  less dangerous for the data (meaning: not immediately), but no less weird, were the bugs in format strings, which crashed ARM 32bit nodes exactly at the moment they had something urgent to report. The compiler warns about them on any 32-bit build, but they were never looked at, and on 64-bit builds the compiler cannot see them at all. On top of that, someone deliberately switched these warnings off for the Windows build. So they surely not just missed that.
2. lizardfs clusters on the mixed-architecture hardware are broken dead - authors used architecture-variating method for computing hashes, so they will never match!
3. the mfsmetalogger design is completely broken and absolutely unreliable, you should never trust it! (note that baxterpad's latest config has no shadows at all! All his data is backed up only by metaloggers. I made the same mistake, because I just never knew what practices are good and what are dangerously bad)

So I'm trying to fix at least the ones I can in my spare time.

So far:

- dangerous goals are reported and master refuses to start until some humans come and fix, instead of being "repaired" behind the scenes.
- Most of the platform-broken code found to date is fixed (some of it required to change on-wire format, so my work is already not 100% compatible with lizardfs - I have no choice, my cluster is multiplatform.)
- The metalogger is the worst and the task is still half-finished. Back the metaloggers by at least one shadow until it fully resolved if you value your data.
The metalogger and metarestore are the tools of the last resort. Don't trust them.
- And, the cherry-on-top: a failed truncate on an ec/xor file could leave up to 2Mb of zeros in it. (Nothing visible until you actually try to read it back.)

There are also some minor fixes because the old unmaintained project lost its ability to be compiled on modern systems years ago.

Also the monitoring tool ~is rewritten the way it may be run by both python 2 (original code) and 3~ was completely rewritten in tcl which never breaks compatibility (after another round of python3 breakage, this time within the 3.x series itself). The protocol had also changed slightly, exposing more information about metadata health (lessons were learned) and about the processes happening in background. 

The lizardfs-admin got a bunch of new commands to look at, and partially control, what happens inside the server processes.

\* - actually, ganesha things were even worse - the client library on which it was build had an endless recursion bug, so it would hang on first readlink() - nobody at lizardfs team seems to have ever tried even the simplest tests of what they coded. \[client library fixed since my release 3.12.0+ng12 if you care on that, but I will never touch ganesha part]
