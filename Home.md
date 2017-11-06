Despite what Microsoft claims, MSNP is far from dead: Skype uses it, Outlook.com's chat feature uses it, and the Messenger app for Metro uses it.

This wiki attempts to document the MSNP version used by skype, sometimes referred to as MSNP24, despite not using the VER command to negotiate versions anymore (it is mentioned, for example, in the /dumpmsnp command of the skype client)

**See the page links on the right for documentation.**

## Implementations

* [uunicorn/pyskype](https://github.com/uunicorn/pyskype) - main reference for UIC generation with skype username login
* [msndevs/skylogin](https://github.com/msndevs/skylogin) - C implementation of UIC generation as a library
* [kythyria/gallus](https://github.com/kythyria/gallus) - a few login methods and contact list fetching
* [bitlbee's wip/msnp24 branch](https://github.com/bitlbee/bitlbee/compare/wip/msnp24)
* [Miranda NG MSN protocol implementation](https://github.com/miranda-ng/miranda-ng/tree/master/protocols/MSN)
* [JavaSkype](https://github.com/delthas/javaskype) - a Java API for Skype using Skylogin and MSNP24

## External resources

* [MSNPiki](http://msnpiki.tadeu.org) - documentation up to MSNP18.
    - The fact that it's still up is sort of a miracle. Throws blank pages sometimes, refreshing fixes it (or using archive.org)
* [Hypothetic.org's docs](http://www.hypothetic.org/docs/msn/index.php) - the original, very outdated, protocol docs.
    - Still contains some useful details not documented elsewhere
* [MSNPSharp MSNP21 docs](https://github.com/msndevs/msnp-sharp/blob/wiki/KB_MSNP21.md) (mirrored here in github since google code is going down)
* [kythyria's skype protocol notes](https://github.com/kythyria/gallus/blob/master/doc/skypenotes.md)
* [dx's general msn notes](http://wiki.dequis.org/projects/msn/)
* [Messengergeek's blog](http://messengergeek.wordpress.com/) - status updates

## IRC channel

\#msndevs in freenode