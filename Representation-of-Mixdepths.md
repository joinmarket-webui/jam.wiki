Brainstorm and concept session.

* When? [Wednesday, March 16, 16:00 CET](https://everytimezone.com/s/f3a48f5d)
* Where? https://meet.jit.si/AccurateMixdepthRepresentation
* Recording: [BitcoinTV](https://bitcointv.com/w/xgThMxAAapCy1wtU8GZD67), [YouTube](https://youtu.be/zkqkfmM4670)

**Links**

* [Mixdepth Concepts (Accounts / Layers) in Figma](https://www.figma.com/file/kfejZJFlwBywvLEnPEmJo1/JoinMarket-UI?node-id=3384%3A75311)
* [Mixdepth "Jar" in Figma](https://www.figma.com/file/kfejZJFlwBywvLEnPEmJo1/JoinMarket-UI?node-id=3350%3A70606)
* [Privacy Levels PR](https://github.com/joinmarket-webui/joinmarket-webui/pull/51)
* [Images by Adam](https://github.com/AdamISZ/JMPrivacyAnalysis/tree/master/images)

### Current Situation (v0.0.4)

![](https://user-images.githubusercontent.com/10026790/152549217-4039489d-bda8-447d-9b42-51f043c61a9c.png)

* Mixdepths are represented as "privacy levels" in the UI
* UI shows privacy is a linear progression from "low" to "high"

### The Problem

* Mixdepths are conceptually equal (not hierarchical) and do not map to privacy guarantees directly
* The default tumbler is circular, UTXOs from mixdepth 4 will end up in mixdepth 0 again

### The Goal

* Find a better metaphor and/or representation of mixdepths
* Be precise in the metaphor, we must not mislead users or give a wrong impression in regards to privacy guarantees

The following representation might give a better idea, but it is quite clumsy and probably can't be used in the UI in a meaningful way:

![mixdepths 001](https://user-images.githubusercontent.com/109058/158258013-ba2ec21a-e13f-4925-a52a-db2f4e67aa7e.png)

### Things to Consider

* Mixdepth is configurable, default is 5 [0-4]
* UTXOs inside mixdepths can have different privacy characteristics

### Call Notes

* Very difficult problem to solve
* All chainalysis is based on heuristics
* Bitcoin privacy is based on breaking these heuristics
* Game of cat & mouse, game of probabilities
* Mixdepths are confusing and hard to understand
* Mixdepths do not correlate to "privacy levels" directly
* You can only say something about a UTXO's privacy
* Question: do we want to provide a general-purpose interface, or can we make certain assumptions?
* Providing additional tools that show UTXO privacy is desirable, but out-of-scope for the Web UI project

### Conclusion

* Goal: do not show mixdepths to the user, unless absolutely necessary
* Mixdepths are JoinMarket-internal constructs
* Caveat: JoinMarket will not allow you to spend across mixdepths<sup>[1](#mixdepth)</sup>
, thus if you absolutely have to spend across mixdepths, multiple transactions will have to be created, which will be more expensive and more than one destination address has to be provided

---

<a name="mixdepth">1</a>: [Quote](https://github.com/JoinMarket-Org/joinmarket-clientserver/blob/2d524eaeaf6bd7ff8a3e60e85c62705b1cf33f14/docs/JOINMARKET-QT-GUIDE.md): this is not completely obvious, and is important: this is where you are spending the coins from. If you have 2 BTC in mixdepth 0 and 1 BTC in mixdepth 3, and you want to send 1.4 coins you must type 0 in this box; Joinmarket only spends coins from one mixdepth at one time, to aid privacy.

### Next steps

* ✅ Everyone: Sleep on it, see what actionable chunks can be defined for the next releases
* ✅ Gigi: Do user surveys on Telegram & Twitter. Done, see [Twitter](https://twitter.com/dergigi/status/1506200933709094912).
* ✅ Edi: Iterate on the "zoom" view of the wallet view, i.e.: Wallet Balance -[expand]-> Mixdepths -[expand]-> UTXOs. Done, see [Figma](https://www.figma.com/proto/kfejZJFlwBywvLEnPEmJo1/JoinMarket-UI?page-id=2850%3A67638&node-id=3523%3A76038&viewport=367%2C48%2C0.08&scaling=min-zoom&starting-point-node-id=3523%3A76038&show-proto-sidebar=1)

### Follow-up Thoughts

Gigi: Now that I think of it, "jars" wouldn't be a terrible name for "mixdepths" 😂

![Jars](https://user-images.githubusercontent.com/109058/159480354-c46bb149-442f-4dbd-9ce5-a3f8913c8e34.jpg)

[Edi's Figma](https://www.figma.com/file/kfejZJFlwBywvLEnPEmJo1/JoinMarket-UI?node-id=3982%3A73415):

<img width="325" alt="Screenshot 2022-04-19 at 17 25 54" src="https://user-images.githubusercontent.com/109058/164040741-35c6a727-6c51-4f38-a581-9fef05d001c2.png">

![a shelf with 5 jars](https://user-images.githubusercontent.com/109058/164040872-45f62c6b-d6ef-4890-a902-1eb91eac8df3.png)

![a shelf with 5 jars(1)](https://user-images.githubusercontent.com/109058/164040880-650f5cb3-ee53-40b1-b34b-7b9421d03cbf.png)


### Chat Log

```
Daniel
Daniel says:we're shipping it only on umbrel not on raspi 
16:06
tbk
tbk says:👍 
tbk says:
https://github.com/openoms/bitcoin-tutorials/blob/privateflow/joinmarket/joinmarket_private_flow.md
 
16:36
Daniel
Daniel says:
https://github.com/joinmarket-webui/joinmarket-webui/wiki/Representation-of-Mixdepths
 
Daniel says:go with the neutral circle 👆 and let the user figure it out for now 
16:43
me says:"mixdepths are for power-users" - 100% agree 
me says:What about calling mixdepths "pockets"? 🤔 
me says:I guess the traditional name would be "compartments" - you have a wallet with multiple compartments... hmm... 
17:01
Daniel
Daniel says:yeah. hierarchical levels are way too close to privacy levels. "if" we show mixdepths, there should be no hierarchy. otherwise it's just the privacy levels again imo 
17:02
d11n
d11n says:I think the way to go for the abstracted view is to get rid of the mixdepths 😉 
17:02
Daniel
Daniel says:i'd love to hear out your "inside out" utxos-first representation as well. 
17:03
Christoph
Christoph says:Really good work. 
Christoph says:👏 
17:05
tbk
tbk says:👏 
17:07
d11n
d11n says:Guidance could then be provided on an UTXO level:

- Number of CoinJoin rounds
- Number of CJ Counterparties
- Automated Labels
- Manual Labels
- Mixdepth (just as metadata info) 
17:05
Daniel
Daniel says:gigi's circle representation: 
https://github.com/joinmarket-webui/joinmarket-webui/wiki/Representation-of-Mixdepths
 
17:06
Christoph
Christoph says:👏 
Christoph says:👏 
17:21
edi
edi says:👏 
17:21
```