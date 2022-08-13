This is a space for thinking out loud about development priorities and pie-in-the-sky like-to-haves.

Specific issues will get tickets.  I'm a big fan of working the ticket.  This page is more about general principles which will guide my priorities.

In general, fixing bugs will take highest priority, supporting the more commonly-used Linux distributions will take next highest priority, adding documentation and new features will take medium priority, and supporting less-used Linux distributions will take lowest priority.

Batches of new features will trigger a major version bump.  Batches of bugfixes and cosmetic changes will trigger a minor version bump.  That's not quite semantic versioning, but at least it should be consistent.  Either kind of version bump will trigger a release.  That implies that X.0 releases will be the most buggy, with subsequent releases of the same major version number progressively less buggy.  I hope.

## Near term:

* Support more distributions.  Slackware seems to be the last distro with libtermcap and libcurses, so first step is to set up some Vagrant test environments for other distributions (Debian, Ubuntu, Fedora, Rocky, also FreeBSD and NetBSD) so I can make cthulhu jfw under libncurses, and fail over to doscrs if no recognizable curses library can be found.  My friend nNn says he'll file a ticket describing his build failure under Ubuntu.

* Smarter build logic.  The 7.0 Makefile is laughable, and some sort of "configure" script is needed.  I despise autoconf, though, so will probably fake it with a script lovingly hand-crafted in /bin/sh or perl.  It also needs an "install" script to support multiuser (shared) environments and so the game's files don't have to live in "/var/tmp".

## Medium term:

* The game desperately needs more documentation.  There is a quick-help document in the source repo, but that needs to be copied into the wiki, expanded, and augmented with some kind of playing guide.

* There are numerous problems with the display representation.  Some just need to be documented, but others should be fixed (like, invisible monsters should show up as "<invisible>", or something, not a blank field, and there should be a hint of how successful healing was if it's followed immediately by a monster encounter).

* The pacing is pretty horrible.  It's even easier to die in the beginning than it is in nethack.  Especially new players have to play several games before getting out of the first town.  I have a few ideas for how to address that -- different playing difficulty levels (easy, hard, insane), a nonlinear rate of corruption, character classes, a more complex job market, taverns, and shops where players can buy and sell.  Right now you're stuck with using bare hands until you happen across a madman and take their axe.  I'd like the beginning of the game to be less grindy and less luck-dependent, and these features will be focused on solving that problem.

* One of the features I loved from Pyroto Mountain was the long time cycles which influenced different aspects of the game, and had bonus effects when two or more cycles' maximums or minimums coincided.  It seems like a very Lovecraftian idea, too, and should fit in well with the game.  There could be a lunar cycle, solar cycle, planetary cycles, and cycles specific to various stars.  Lovecraft was quite fond of stars inflicting harmful influences on the world below.

## Longer term / pie-in-the-sky:

* More complex cities and towns, with a more adventure/zork-like interface.

* A web interface mode, to abstract away curses/ncurses/termcap issues.  This would also offer Windows and MacOS users a way to play the game, without actually porting the game to non-Linux systems.

* A multiplayer mode, like a MUD, so multiple users can play in the same shared game and interact (work with each other, or against).  This would lean heavily on the examples of phantasia and Pyroto Mountain, and would likely require a thorough rewrite.  Very pie-in-the-sky.