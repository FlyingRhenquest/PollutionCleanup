# PollutionCleanup Mod for Rimworld

This is a pollution cleanup mod for Rimworld. It's an XML-only mod, so it
should play nicely with other mods. It adds a new scenario, two more advanced
cleansweeper mechs and two more advanced wastepack atomizers. The new mechs
and atomizers are unlocked through research projects.

# Rimworld DLC Requirements

This mod requires Biotech (because mechs) and Odessy (because gravship).
You might be able to use it without Odessy, since the only gravship-related
thing about it is the starting scenario. I haven't tested this.

# Pollution Cleanup scenario

This is a grav ship start that doesn't have mechs chasing you so you can
pretty much just chill and do what you want with it. It's designed to play
on peaceful mode and is very generous with mech chips you'll need to
research to unlock the wastepack atomizer and higher levels of mechtech.
It also gives you some detox organs and a couple of grav cores to expand
your ship with, so you jump-start your game.

The research requirements on the advanced wastepack atomizers are
pretty steep, but you should be able to get there if you have a large
enough freezer to hold wastepacks until you unlock them. You also have
plenty of nano structuring chips so you could build a few lower end
ones to tide you over. The advanced wastepack atomizers take one tile,
hold 20 wastepacks, consume almost no energy and are very fast. You can
saturate a lot of them if you unleash a small army of the advanced cleaners
on an entire zone all at once, but even then they'll work through a
backlog pretty quickly.

The advanced atomizers make running a zone-cleaning ooperation out of
your ship feasible. You still have to pay some attention to keeping
your ship powered until you have a fair handful of gravcore
generators, but the atomizers should only be a tiny fraction of your
ship's total power consumption, even if you spam a lot of them (like
20-30.)

# Tips

The intent of this mod is to enable the cleaning up of entire map
tiles faster than it takes to unlock the entire tech tree. My testing
of cleaning up entire map tiles with stock gear had a best
tile-cleanup time of 5 or 6 hours, and that was with basically
unlimited polux seeds to help. The pollution on the map will go down
as you clean the tile up. As far as I can tell, you should be able to
take a completely polluted map to 0 in a couple hours or less with
the this mod.

Cleaning up pollution is a pretty thankless job though. None of the
other factions will notice and they'll occasionally accuse you of
polluting the tile that just mysteriously went from 99% pollution to
0%. I'm guessing that happens if you accidentally abandon a wastepack
on the map. If I ever get into C# for Rimworld mods, I have a bunch of
features I could add around environmentalist factions liking you more
when you clean up the map and wasters hating you more. I assume the
wasters like the pollution, I never bothered to ask one of them.

You still abandon the tile when you leave and it turns out there are
very good reasons for that. You can install a mod to prevent that but
I'd advise against it as you basically own and get notified about
every tile you ever visited if they don't get abandoned. So cleaning
them up is largely for story purposes.

I wouldn't suggest just jumping right into cleaning though -- get your
ship or base (or both) kind of set up to support those operations.
It'll be a bit easier if you have some decent range. The traditional
early-game method of dealing with wastepacks before you get the atomizer
is to just keep them in a large walk-in freezer. Since you don't have to
actually fight any mechs with the provided scenario, you can rush
that tech if you want to. Don't forget to pick biofuel refining up
first though, unless you plan to sit in one place for a while.

## Cleaning

This mod does give you some polux tree seeds, but they're not really
a good solution and are more for flair. The majority of the cleaning
should be with pollution cleanup zones and advanced cleansweeper mechs.
The mod gives you a couple of mechlinks to start and it should be
easy enough to scrounge up a couple more along the way. One pawn
with mechlord armor can run an entire cleaning operation on their own.

With my stock testing, the best way to handle wastepacks was to
transport-pod them back to a static base that was powering wastepack
atomizers with tox generators. This required a lot of wastepack
atomizers (32 or more) if you had a lot of cleansweepers and pawns
working one zone. This is still a pretty viable option if you just want
to clean up a few tiles around your base. You could even just caravan
a mechanator and their cleaning mechs and lifters to a zone, though
you'd need to build some teporary housing for them while they work.

If you want to run the operation completely out of a gravship, it
doesn't really take a lot of space -- you can squeeze the mech
gestators, a small wastepack storage area and a bunch of advanced
wastepack atomizers in a 10x10 area. Watch out for how much of an area
you tell your cleaners to clean all at once though -- they can easily
get ahead of your haulers if you're not careful.

I didn't do anything with pollution pumps in this mod. Thought about it,
but even with dramatic enhancements they're kinda fiddly to work with
compared to just telling an army of cleansweeepers to go clean that area
over there up.
