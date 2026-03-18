This project does **not** use semantic versioning, though the versioning schema
is somewhat similar.

The versioning scheme is `vPROJECT.MAJOR.MINOR`. The following outlines what
each of them means.

This scheme is officially adopted as of v3.4.0.

## Project Release
The project number indicates something akin to which codebase mkdev is based
on. Across project numbers, there is absolutely _no_ similarity, parity, or
compatibility. There was never a Project Release 0, and 1 and 2 were both
written in Python. The first publicly available version was the 2nd, and worked
entirely differently from modern mkdev.

Since around December 2024, mkdev has been on Project Release 3, and that will
likely never change. The only way it would change is if a complete
rewrite/spiritual successor to the current version would come out, and I have
no plans to do that.

## Major Release
A Major Release is one that contains changes that might be breaking. I strive
not to ever release changes that aren't backwards compatible, but if I think
there's a chance I failed at that, or if new features are added that could
change the behaviour of common workflows, a new major version is released.

For versions prior to Project Release 3, the Major Release had no set meaning,
I unfortunately just went off of vibes.

## Minor Release
A Minor Release is one that either introduces bug fixes or adds simple features
that protects a user from unwanted behaviour (e.g., 3.2.2 introduced warnings
that prevent destructive actions, and a `-s` flag to do it anyway). In general,
a Minor Release will not intentionally introduce breaking behaviour.

As with Major Releases, Minor Releases prior to Project Release 3 have no set
meaning, and are based on vibes.
