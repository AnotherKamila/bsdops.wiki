The design goals of this project which influence important implementation decisions.

# Don't break Debian-based hosts

To make it easier to add FreeBSD hosts into existing Linux-based infrastructure, it must be possible to put Debian-based and FreeBSD-based hosts in the same inventory.

Therefore:
* I must not **replace** functionality in DebOps -- I can only **add** to it. This makes things a bit more difficult from the development perspective: for example, I cannot just replace roles with empty stubs if they're not needed in FreeBSD. Currently I believe this is a good tradeoff, even though it makes development more difficult.
* I should add CI to make sure I didn't break Debian-based things. See [#5](https://github.com/AnotherKamila/bsdops/issues/5).
