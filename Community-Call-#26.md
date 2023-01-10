Resources for the community call on [771,306](https://mempool.space/block/000000000000000000008c75231f1569a69fc2c0cc05a10b92d42db8b4fb8d25).

- 📹 Recordings: [YouTube](https://youtu.be/xfERo_l3Aqw), [BitcoinTV](https://bitcointv.com/w/1AhXsWnLYdRD2NChoTzfMP)
- 📝 Call Notes: See below.

## Rough Agenda

- [Jam v0.1.4 release! 🎉](https://github.com/joinmarket-webui/jam/releases/tag/v0.1.4)
- [Open PRs](https://github.com/joinmarket-webui/jam/pulls)
- [Milestones](https://github.com/joinmarket-webui/jam/milestones) & next steps
- New integrations ([Start9](https://twitter.com/start9labs/status/1606290606308970499?s=20), [RaspiBolt](https://raspibolt.org/guide/bonus/bitcoin/Jam.html), [MyNode](https://twitter.com/mynodebtc/status/1587821848141651974?s=20))
- [FAQ](https://jamdocs.org/FAQ/) Updates
- Priorities?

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
- Open PRs: [591](https://github.com/joinmarket-webui/jam/pull/591), [584](https://github.com/joinmarket-webui/jam/pull/584), [586](https://github.com/joinmarket-webui/jam/pull/586)
- Demo by TBK: [quick freeze/unfreeze](https://github.com/joinmarket-webui/jam/pull/591)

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

satoshi
satoshi says:😀 
17:28
Tobo
Tobo says:Would it be possible to do a final check on the used address for the sweep before actually proposing a CJ and broadcasting it? 

For example:
Is this address already used? 
If yes, pause sweep, prompt user for new address and  then continue. 
Tobo says:Had a stupid edgecase where I was mixing on Sparrow and scheduled a sweep on jam and got an address reuse. Both mixes where to the same coldstorage account. 
Tobo says:*were 
17:34
Gigi says:👏 
17:39
Oink
Oink says:Oi*nk 
17:40
Gigi says:😀 
17:40
tbk
tbk says:👍 
17:40
C
C says:Ive used it but had to restart ny node from scratch and havent reuploaded the wallet i was using prior 
17:40
Gigi says:👏 
Gigi says:👍 
17:42
openoms
openoms says:need to go now. Great work team! 
17:54
Gigi says: 
Age might be important, but confs are not 
Gigi says:
Sort by "date" or "age" basically, but Edi is right that confs are quickly irrelevant 
18:04
edi
edi says:👏 
18:08
tbk
tbk says:👏👏👏👏👏 
tbk says:👏 
18:11
edi
edi says:👏 
18:08
```