Resources for the community call at 730,567 (2022-04-05, [17:00 CET](https://everytimezone.com/s/4e705287)).

- 📹 Recording: [YouTube](https://youtu.be/nF--7rU4OXw), [BitcoinTV](https://bitcointv.com/w/iuTzoVvgW3r317MHDSwy7R)
- 📝 [Call Notes](https://docs.google.com/document/d/1pT_rxC__-UK58x42AFGDD1bQzs_r7Oei7LH0qA3T9ek/edit#heading=h.njonyhxsgoeo)

## Rough Agenda

- [Tumbler](https://github.com/joinmarket-webui/joinmarket-webui/issues/179): technical details, how to implement it best? (See [Chris Belcher's comment](https://github.com/joinmarket-webui/joinmarket-webui/issues/179#issuecomment-1079776965))
- Edi: How to make tumbler visually appealing

## Additional Material

- Figma: [Tumbler Screens](https://www.figma.com/file/kfejZJFlwBywvLEnPEmJo1/?node-id=3451%3A75816)
- Figma: [settings.cfg](https://www.figma.com/file/kfejZJFlwBywvLEnPEmJo1/?node-id=3684%3A77654) ([GitHub issue](https://github.com/joinmarket-webui/joinmarket-webui/issues/30), [Wiki Page](https://github.com/joinmarket-webui/joinmarket-webui/wiki/Configuration:-UI-Settings-&-joinmarket.cfg))
- Figma: [Rapid Prototype](https://www.figma.com/proto/kfejZJFlwBywvLEnPEmJo1/JoinMarket-UI?page-id=2850%3A67638&node-id=2850%3A67639&viewport=367%2C48%2C0.07&scaling=min-zoom&starting-point-node-id=2850%3A67639&show-proto-sidebar=1)
- [Tumbler Guide](https://github.com/JoinMarket-Org/joinmarket-clientserver/blob/master/docs/tumblerguide.md#schedules-transaction-lists)
- [JoinMarket QT Guide: Tumbler](https://github.com/JoinMarket-Org/joinmarket-clientserver/blob/master/docs/JOINMARKET-QT-GUIDE.md)
- Bitcoin Wiki: [JoinMarket/Tumbler](https://en.bitcoin.it/wiki/JoinMarket#Tumbler)
- Tumbler script: [tumbler.py](https://github.com/JoinMarket-Org/joinmarket-clientserver/blob/master/scripts/tumbler.py)

## Chat Log

```
Chat
Chat
Polls
Daniel
Daniel says:hey guys! 
Daniel says:current tumbler alsways sweeps 
17:10
me says:
https://github.com/JoinMarket-Org/joinmarket-clientserver/blob/master/docs/JOINMARKET-QT-GUIDE.md#tumbler
 
17:17
Daniel
Daniel says:i'm woefully unprepared honestly. will think through this again tomorrow and give feedback in figma/github tomorrow. 
17:22
me says:
https://github.com/JoinMarket-Org/joinmarket-clientserver/blob/master/scripts/tumbler.py
 
17:26
edi
edi says:
https://github.com/openoms/bitcoin-tutorials/blob/master/joinmarket/joinmarket_private_flow.md#running-the-tumbler
 
edi says:
https://github.com/JoinMarket-Org/joinmarket-clientserver/blob/master/docs/tumblerguide.md#example-tumbling-into-your-wallet-after-buying-from-an-exchange-to-improve-privacy
 
edi says:about restarting: 
https://github.com/JoinMarket-Org/joinmarket-clientserver/blob/master/docs/tumblerguide.md#restarts
 
17:31
Daniel
Daniel says:good points 
Daniel says:side effect of server component: redoing integrations on the different nodes 
Daniel says:i.e. raspiblitz, umbrel, etc 
Daniel says:we can change individual settings on the fly via api calls 
Daniel says:thanks very helpful insights openoms! 
17:55
tbk
tbk says:👍 
17:55
me says:+1, thank you! 
17:55
Fellow Jitster
Fellow Jitster says:👏 
17:59
me says:👏 
17:59
edi
edi says:👏 
17:59
Christoph
Christoph says:👏 
17:59
tbk
tbk says:👏 
18:01
```