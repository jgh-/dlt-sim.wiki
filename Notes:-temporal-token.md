Reading on temporal signatures: http://www.cs.ox.ac.uk/files/9435/tempsig.pdf

IOTA DoS attack: https://www.reddit.com/r/Iota/comments/73zyzj/how_does_iota_protect_against_a_dos_attack_that/dteb7tj/

Hypothesis: Temporal signatures + directed acyclic graph can lead to improved split resistance, increased transaction throughput, and increased user friendliness.

System outline:


tl;dr create a bunch of tokens in a block that are hashes for future use hash(k, A, t) where _k_ is a random large number, _A_ is your public identity, and _t_  is the future time when key _k_ will be revealed.  Signature is created via hash(k, A, X) where _X_ is data to be signed.  After _t_, _A_ creates a block revealing _k_.  In order to create more tokens, _A_ must create a block using an unexpired token.


- Alice joins the network and announces her presence via a transaction with her _identity_ and at least one hash of a key with a far-off time. (key X)
- Before transacting, Alice must wait for some amount of _time_ to build up on top of her presence announcement to ensure her presence is verified and that there are no _identity_ collisions
- At some point in the future, Alice creates a transaction signed with key X creating key Y that times out in n transactions. 
- Alice then creates n-1 transactions all created along the same trunk, so she knows they're all monotonic and atomic. (aka a 'bundle' in IOTA terminology)
- Finally Alice creates an nth transaction along the same trunk revealing key Y and creating key Z with a far-off time that she will use for the next set of transactions.

identity format: [alias@first-x-of-transaction-hash]

The rationale for adding the sha shortcode is to make unicode homograph attacks more difficult.  The `alias` in identity _must still be unique_.  If two of the same alias are created at approximately the same time, the winner shall be the one with the most accumulated time due to tip selection. When branches containing the conflicting announcements merge, nodes will select the one with more time accumulated.  In the event of a tie, the sort of the hash (operator `<`) shall be used.

eg.
```
ANNOUNCE happy.fun.alias.time
TOKENS [XmfASdmsdadslFFkfsdlasd,AsdsadkFgjx8232kSdnf]
```
identity is therefore `happy.fun.alias.time@00ed5f1`


### Transaction Bundling and time as weight.

_(note: is this a manipulation point? Users could generate tokens early to inflate time.  Perhaps rules surrounding using tokens < UINT{64,128}\_MAX, e.g. tokens < indefinite must be created & used in consecutive transactions until they are revealed)_

When you burn a token, the time should be measured as `max(reveal_time - issue_time - max(expiry_time - reveal_time, 0), 0)`. If you use a token that is too far out (farther than the size of your bundle) your bundle will have 0 time afforded to it and will not be worth anything.  _note: need to think about this a bit more, if reveal\_time > expiry\_time it would mess up the calculation._

- Maybe PoW should be applied to creating tokens that are < indefinite.  More work = more time.  If I only want to create 1 tx I have to do a small amount of work, if I want to create 10 tx I have to do 10x the work.

So therefore the correct way of bundling a transaction is this:

_start with indefinite token A_


 No. | Action | Signed by |
 --- | --- | --- |
T+0 | Create B (Expiry T+4) | A |
T+1 | In 5 from PrevTx, Out 3 to Friend, Out 2 to Me | B |
T+2 | Create C, Indefinite | B |
T+3 | Reveal A | B |
T+4 | Reveal B | B |

Therefore this bundle is worth 3.  `max((T+4)-(T+0)-((T+4)-(T+4)), 0) = 4`.  The initial reveal of A is worth 0. `max((T+3)-t' - (INF-(T+3)), 0) = 0` _t'_ represents time point where token A was created

### Problems to resolve
- fraud impersonation attack by duplicating transactions once keys are revealed.
    - This may only be an issue if keys are revealed at the same time as transactions are created.  If keys are revealed several seconds or a minute or so later it may not be a problem. Needs experimentation.

- snapshots of the ledger may be more difficult with the token system.  It may not matter though. needs more thought.