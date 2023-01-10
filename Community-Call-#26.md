Resources for the community call on Tuesday, Jan 10 @ [17:00 CET](https://everytimezone.com/s/51d09c16).

- 📹 Recordings: TBD
- 📝 Call Notes: TBD

## Rough Agenda

- [Jam v0.1.4 release! 🎉](https://github.com/joinmarket-webui/jam/releases/tag/v0.1.4)
- [Open PRs](https://github.com/joinmarket-webui/jam/pulls)
- [Milestones](https://github.com/joinmarket-webui/jam/milestones) & next steps
- New integrations ([Start9](https://twitter.com/start9labs/status/1606290606308970499?s=20), RaspiBolt, [MyNode](https://twitter.com/mynodebtc/status/1587821848141651974?s=20))
- [FAQ](https://jamdocs.org/FAQ/) Updates
- Priorities

### Notes

- [Jam v0.1.4 release! 🎉](https://github.com/joinmarket-webui/jam/releases/tag/v0.1.4)
- Biggest things: spend fidelity bond ([#556](https://github.com/joinmarket-webui/jam/issues/556)), settings subsections ([#573](https://github.com/joinmarket-webui/jam/issues/573)), performance improvements ([#566](https://github.com/joinmarket-webui/jam/pull/566))
- **User feedback:** Fidelity Bonds: what are they? 
- Some users locked all their funds in a FB
- Users don't understand that a FB funds won't participate in collaborative transactions
- Edi: See [Figma](https://www.figma.com/file/kfejZJFlwBywvLEnPEmJo1/JoinMarket-UI?node-id=2850%3A67638) designs. Problem: people are locking up everything because they have 1 big UTXO in the beginning.
- Will we implement Edi's FB redesign? Answer: dev resources are scarce currently; if someone is motivated, yes. So: any volunteers? 😅
- Feature requests: transaction history (waiting on API changes), send to multiple, import seeds
- Next version(s): Better coin control (quick freeze/unfreeze), "cooking pot" visuals, success screen for Earn,
- Blocked by API: tx history, import seeds
- [JoinMarket](https://github.com/joinmarket-webui/jam/tags) release timeline: any day now! 😅

## Additional Material

- [jamapp.org](http://jamapp.org)
- [jamdocs.org](http://jamdocs.org)
- [Matrix Room: #jam](https://matrix.to/#/%23jam:bitcoin.kyoto)


## Chat Log

```
Gigi says:
https://psyarxiv.com/2uxwk/
 
17:04
edi
edi says:👏 
17:04

satoshi
satoshi says:I think it will be important to inform the user that UTXOs locked in a FB will *not* be available in the "Earn" feature. A lot of people in the Telegram group ask why they can't earn from funds locked in a FB 
17:23
tbk
tbk says:👍 
17:23
satoshi
satoshi says:Nice design tho! 
17:23
Gigi says:> I think it will be important to inform the user that UTXOs locked in a FB will *not* be available in the "Earn" feature.

🎯💯 
17:23
Max
Max says: Can you send a custom amount into the fidelity bond address? 
17:23
Gigi says: As it is now, you can only select which UTXO to use. 
```