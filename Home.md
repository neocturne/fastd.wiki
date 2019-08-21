# Changelogs

The current version of fastd is v18. Changelogs for versions older than v15 are in German only, if you are interested in English versions
just drop me a mail or open an issue.

* [fastd v18](http://fastd.readthedocs.org/en/v18/releases/v18.html)
* [fastd v17](http://fastd.readthedocs.org/en/v17/releases/v17.html)
* [fastd v16](http://fastd.readthedocs.org/en/v16/releases/v16.html)
* [fastd v15](http://fastd.readthedocs.org/en/v15/releases/v15.html)
* [fastd v14](https://lists.asta.uni-luebeck.de/pipermail/freifunk.luebeck-devel/Week-of-Mon-20140630/000282.html)
* [fastd v13](https://lists.asta.uni-luebeck.de/pipermail/freifunk.luebeck-devel/Week-of-Mon-20140623/000276.html)
* [fastd v12](https://lists.asta.uni-luebeck.de/pipermail/freifunk.luebeck-devel/Week-of-Mon-20140310/000163.html)
* [fastd v11](https://lists.asta.uni-luebeck.de/pipermail/freifunk.luebeck-devel/Week-of-Mon-20131223/000125.html)
* [fastd v10](https://lists.asta.uni-luebeck.de/pipermail/freifunk.luebeck-devel/Week-of-Mon-20131007/000119.html)
* [fastd v9](https://lists.asta.uni-luebeck.de/pipermail/freifunk.luebeck-devel/Week-of-Mon-20130902/000111.html)
* [fastd v8](https://lists.asta.uni-luebeck.de/pipermail/freifunk.luebeck-devel/Week-of-Mon-20130304/000022.html)

# Design rationale

* Very small binary (about 100KB on OpenWRT in the default configuration, including all dependencies besides libc)
* Exchangable crypto methods
* Transport over UDP for simple usage behind NAT
* Can run in 1:1 and 1:n scenarios
* There are no server and client roles defined by the protocol, this is just defined by the usage.
  * Only one instance of the daemon is needed on each host to create a full mesh
  * If no full mesh is established, a routing protocol is necessary to enable hosts that are not connected directly to reach each other

# Documentation

All documentation can be found at http://fastd.readthedocs.org/

See also: [[Benchmarks]]

# Binary repositories

* Debian: available in current _testing_ and _jessie-backports_
* Arch: _fastd_ in the AUR
* OpenWrt/LEDE: Available in the _packages_ repository at https://github.com/openwrt/packages
* OpenSUSE:
  * http://software.opensuse.org/package/libuecc
  * http://software.opensuse.org/package/fastd
* Fedora 22: Included in the default repository
* RHEL, CentOS, Scientific Linux, ...: Included in EPEL 7