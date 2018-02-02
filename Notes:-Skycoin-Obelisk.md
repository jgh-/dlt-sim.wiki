[Whitepaper](https://github.com/skycoin/whitepapers/blob/master/whitepaper_skycoin_consensus_v01_jsm.pdf)

### Feb 1, 2018

so something i'm having trouble with here is conflict resolution.  Consensus trials in the whitepaper seems to be described in a way that implies multiple rounds can happen, but the example and pseudocode don't really indicate that happens

I'm seeing stuff like this happenening: 
https://gist.github.com/jgh-/876725bdfa0d61c42119c76dfecedd07. this is on the commit d1ce7db (to reproduce build and run ./obelisk 13 where 13 is the seed)

what's happening in the gist there is on the 4th block there's a conflict  and some of them choose and subsequently receive the wrong block.  In the 5th block there's a clear winner but because a bunch of the clients are conflicted in the 4th block it doesn't get added to the conflicted clients. im wondering if this could be resolved by, e.g. an ongoing trial where trials continue until everyone within Z agrees. E.g. trial 1 "abc", "def", win and are sent around as a second opinion, trial 2 "def" wins and is sent around, all clients agree on "def" because there are no other opinions, trial done.

this is obviously an opportunity for a ddos, so i guess there would have to be some limit to the number of trials...if after like 5 trials there's a pretty clear winner and some a-hole is being difficult, drop them and pick the winner.