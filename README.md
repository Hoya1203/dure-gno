# Dure

**Rotating savings circles, kept honest on-chain.**

[![Dure](docs/cover.png)](https://youtu.be/GejDW81vjcQ)

Every round, each member of a circle puts in the same amount, and one member takes the whole pot. Next round it is the next person's turn, until everyone has had it once. It is the oldest savings product there is — 계 (gye) in Korea, 頼母子講 in Japan, tanda in Mexico, chit fund in India, susu in the Caribbean — and the only part that was ever hard was trust: the circle had to be people who already know each other.

On Gno.land the circle keeps its own books. Contributions, the payout order, who received and who missed are public and permanent, so a stranger can decide whether to sit in a circle with you *before* the money moves.

| | |
|---|---|
| **Mainnet deployment (gnoland-1)** | `gno.land/r/g1gqaajf07kxxh8p0z02hda2rk8rxkr7rnlj9s3c/dure/v2` — deployed 2026-12-14, parked as inert until a Gno.land package approver enables it |
| **Mainnet package** | `gno.land/p/g1gqaajf07kxxh8p0z02hda2rk8rxkr7rnlj9s3c/durecore` |
| **Live deployment (Onyx testnet)** | https://onyx.testnets.gno.land/r/g1gqaajf07kxxh8p0z02hda2rk8rxkr7rnlj9s3c/dure/v2 |
| **Rules package** | `gno.land/p/g1gqaajf07kxxh8p0z02hda2rk8rxkr7rnlj9s3c/durecore` |
| **Demo video** | [youtu.be/GejDW81vjcQ](https://youtu.be/GejDW81vjcQ) — 83 s walkthrough of the live realm |
| **Submission** | [dorahacks.io/build/53605](https://dorahacks.io/build/53605) (Gnome Tavern Hackathon, under review) |
| **Example: everyone paid** | [`/v2:circle/1`](https://onyx.testnets.gno.land/r/g1gqaajf07kxxh8p0z02hda2rk8rxkr7rnlj9s3c/dure/v2:circle/1) — 3 members × 1 GNOT × 3 rounds |
| **Example: one missed round** | [`/v2:circle/2`](https://onyx.testnets.gno.land/r/g1gqaajf07kxxh8p0z02hda2rk8rxkr7rnlj9s3c/dure/v2:circle/2) — settled after the deadline, defaulter recorded |

![The Dure index on the Onyx testnet](docs/home.png)

## What is on chain

A circle is five things: a fixed member list, a fixed contribution per round, a fixed round length, a payout order, and a history. Round *n* pays seat *n*, so the order is agreed before the first coin moves and cannot be changed afterwards.

```
CreateCircle(name, members, amount, roundSecs)   organizer listed among the members
        ↓  every member calls Join themselves
Start(id)                                        organizer; opens round 1, sets its deadline
        ↓  each member calls Contribute with exactly `amount` ugnot
Contribute(id)                                   the last payment pays the pot out, same transaction
        ↓  or, if somebody did not pay in time:
Settle(id)                                       anyone; pays what was collected, records who missed
        ↓  repeat until every seat has received once
done
```

Every member decides for themselves: `Join` is a separate transaction, because nobody should be able to sign somebody else up for a payment obligation. The organizer is in the circle like everyone else — the natural configuration is the organizer on the last seat, so the person holding the books waits longest for their money.

## What the chain enforces, and what it cannot

| Enforced on-chain | Left to trust |
|---|---|
| A contribution is exactly the agreed amount — anything else reverts | Whether a member keeps paying after receiving their pot |
| Nobody is paid from coins that were never contributed | Whether the group picks sensible members |
| The payout order is fixed before round 1 | — |
| A missed round is recorded permanently, in that member's public record | — |
| Anyone may settle an expired round; the organizer cannot stall a payout | — |

An early recipient can walk away. That is true of every rotating savings circle ever run, on or off a chain, and it is the reason the record is public: the trust a circle needs is the trust its members have already earned. `Trust = rounds paid / rounds recorded` is computed across every circle on the realm, so the number means something after the first circle.

## The pages

The realm is its own front end: `Render` serves Markdown that gnoweb turns into pages.

| Page | What it shows |
|---|---|
| `/` | every circle, live totals, and a reputation table built from all circles |
| `/circle/<id>` | contribution, pot, payout order, who has paid this round, round history |
| `/member/<address>` | one member's record and the pots they received, across circles |
| `/help` | the rules, the enforced/trusted split, and copy-paste commands |

![A circle with one missed round](docs/circle.png)

Each page ends with the `gnokey` commands for the actions available in that circle's current state, and gnoweb's **Actions** tab builds the same calls with a connected wallet such as Adena.

## Repository layout

```
p/durecore/       the money-free rules: address parsing, round math, trust score, formatting
                  + 12 unit tests
r/dure/           the realm: state, the five writes, reads, and the rendered pages
                  + 10 tests covering joins, payouts, late settlement, guards, rendering
gnowork.toml      links the two packages for local `gno test`
docs/             screenshots and the transaction log from the testnet run
```

`p/durecore` imports no realm and touches no coins, so the rules can be tested without a chain and reused by another realm. The realm is a thin stateful shell over it.

## Tests

```sh
git clone https://github.com/gnolang/gno.git    # once, for the standard library
export GNOROOT=$PWD/gno
gno test ./...
```

```
ok  gno.land/p/g1gq.../durecore
ok  gno.land/r/g1gq.../dure/v2
```

The realm tests drive three to four real members through a full circle with `testing.SetRealm`, `testing.SetOriginSend` and `testing.IssueCoins`, and check the money: the pot lands on the round's recipient, the realm keeps nothing, a late member is recorded and the round still settles, and the last round closes the circle.

A rejected payment reverts the whole transaction, which a test cannot catch across a realm boundary, so the admission rules behind that panic (`contributionError`, `paymentMatches`) are tested directly, and the revert itself was exercised on the testnet:

```
$ gnokey maketx call ... -func Contribute -args 2 -send 1500000ugnot ...
Data: this call must send exactly 1 GNOT (1000000 ugnot)     # coins stay with the sender
```

## Deploy your own

```sh
# 1. test tokens for the address you will deploy under
#    https://faucet.gno.land  → Onyx Faucet → your g1 address

# 2. the rules package first (the realm imports it)
gnokey maketx addpkg -pkgpath "gno.land/p/<your-address>/durecore" -pkgdir p/durecore \
  -gas-fee 40000ugnot -gas-wanted 40000000 \
  -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 -broadcast <your-key>

# 3. then the realm
gnokey maketx addpkg -pkgpath "gno.land/r/<your-address>/dure" -pkgdir r/dure \
  -gas-fee 100000ugnot -gas-wanted 100000000 \
  -chainid onyx-1 -remote https://rpc.onyx.testnets.gno.land:443 -broadcast <your-key>
```

Change `module` in each `gnomod.toml` to the path you deploy under first.

Gas measured on the testnet:

| Call | gas-wanted | gas-fee |
|---|---|---|
| `addpkg` (a few KB of code) | 30 000 000 – 100 000 000 | 30 000 – 100 000 ugnot |
| `CreateCircle` (writes ~5 KB) | 30 000 000 | 30 000 ugnot |
| `Join`, `Start`, `Settle`, `Contribute` | 3 000 000 | 5 000 ugnot |

## Design notes

- **Consent is a transaction.** `Join` exists so a member list is never a list of people who owe money they never agreed to. The circle cannot start without everyone in.
- **The organizer is a member.** Nobody can promise somebody else's money; the organizer also cannot run off with a pot they have not received yet, because the coins sit at the realm address, not with them.
- **Payout order is the member list, fixed at creation.** No draw, no negotiation later, no reordering by the organizer.
- **Pots move automatically.** When the last member pays, the payout happens in that same transaction. A circle that can be paid out is paid out.
- **Settlement is open to anyone.** After a deadline, any account may call `Settle`; a member waiting for their pot does not depend on the organizer being online.
- **Exact payments, reverting on error.** Contributions are checked against the round's amount after the coins have arrived, and a mismatch panics so the transaction reverts and the coins go back.
- **Reputation is derived, not stored twice.** `Record` walks the circles; there is no counter to keep in sync, and the number a judge sees is the number the state holds.

## Limits

- Testnet GNOT only. There is no fiat on-ramp and no custodian; the realm holds coins only between a contribution and its payout.
- A member who receives early can stop paying. The realm records it; it cannot collect it.
- Rounds are time-based on block time; a quiet chain means a slow deadline, and the demo circles use one- and five-minute rounds.
- Address-based deployment path (`gno.land/r/<address>/...`) rather than a named namespace, because named namespaces are not open yet on Gno.land. The realm works the same at any path.

## License

MIT. See [LICENSE](LICENSE).
