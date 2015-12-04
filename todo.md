# Project wide todo list

On this page we list all the items we normally have in our head, in small text files on our hard drives or scribbled on a piece of paper next to our keyboards. :) Where possible we link to GitHub issues for tracking these.

### wpan-tools (userspaces configuration utilities)
There is a lot of missing features for enum definition to some string definition in iwpan which can be lookup in 802.15.4 standard:
* channel/page to frequency
* cca modes/opts
* etc

Missing features which wireless has and wpan not. Since we based our implementation on wireless we should sync "good patches" from wireless branch.
* Whatever you want and find

### linux-wpan (Linux kernel implementation)
* missing features in nl802154, crypto etc.
* new frame parsing style in mac802154 and ieee802154 based on mac80211 frame parsing design.
* remove cb context from dev_hard_header and introduce generic header generation functions like header_ops. Here too, crypto need to be done at first.
* devicetree extended addr setting, draft is here ieee802154: add usual way to get extended address via device tree
* cleanup/fix 802.15.4 af raw/dgram socket code. We should use bluetooth socket code as example.
* In wireless exists a "station dump", we need something similar "node dump" with all neighbour nodes and their last LQI value, addresses, etc. information.

### Misc
* On the 6LoWPAN side we need a configuration interface for all kind of compressions options (IPHC, NHC). A userspace utility is also needed for this and should not be bundled with wpan-tools as it should be generic for all kind of 6LoWPAN adaptation layers.

### External projects we might interface with
* systemd: add basic functionality for nl802154 and 6lowpan setup in systemd-networkd
* network-manager
* connman
* unstrung: RPL implementation. Figure out needs and agree on an interface