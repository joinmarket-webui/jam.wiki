Resources for the community call at [775,450](https://www.blockstream.info/block-height/775450).

- 📹 Recordings: [BitcoinTV](https://bitcointv.com/w/v8PTUPj2D8HuZ3USRHPc7p), [YouTube](https://youtu.be/LJvTY5BFBeY)
- 📝 Call Notes: See below.

## Rough Agenda

- Changes in [JoinMarket v0.9.9](https://github.com/JoinMarket-Org/joinmarket-clientserver/releases/tag/v0.9.9)
- [Jam v0.1.5](https://github.com/joinmarket-webui/jam/milestone/11) - what needs to be done?

### Notes

- [JoinMarket v0.9.9](https://github.com/JoinMarket-Org/joinmarket-clientserver/releases/tag/v0.9.9) released!
- [Jam v0.1.5](https://github.com/joinmarket-webui/jam/milestone/11) will include it & should be released soon
- Bugfix [#603](https://github.com/joinmarket-webui/jam/pull/603): relative fee limit can now be 0.0001%
- Bugfix [#604](https://github.com/joinmarket-webui/jam/pull/604): min fee can now be 1sat/vbyte
- Openoms: JoinMarket [QT GUI](https://github.com/JoinMarket-Org/joinmarket-clientserver/blob/master/docs/JOINMARKET-QT-GUIDE.md#tumbler) doesn't work anymore
- [Joininbox](https://github.com/openoms/joininbox) update to be released soon, and will include option to install Jam! ✨
- The **terrible state of the Tor network**
- Directory nodes rekt; timeouts added as a quick fix
- Use [nostr](https://nostr-resources.com/) for coordination in the future?
- In the meanwhile, if someone wants to run additional directory nodes: please do!
- **Fidelity Bonds:** many users lock up all their funds in a bond & are stuck after
- Edi: I re-designed the Fidelity Bond flow, see [Figma](https://www.figma.com/file/kfejZJFlwBywvLEnPEmJo1/JoinMarket-UI?node-id=5267%3A68077&t=IOU5TFVC1YgopEm0-4)
- Edi: Should we implement the new flow, or show warnings in the old flow?
- TBK: We don't have too many developers as of now, so a "quick win" implementation is probably the way to go.
- Next steps: test & review open PRs & release [Jam v0.1.5](https://github.com/joinmarket-webui/jam/milestone/11)! :shipit: 

## To all the new devs, and those that want to be devs!

- Don't be afraid to [reach out](https://jamdocs.org/contribute/#say-hello)!
- Read: [How to contribute](https://jamdocs.org/contribute/)
- Browse: [Good first issues](https://github.com/joinmarket-webui/jam/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22)

## Additional Material

- [jamapp.org](http://jamapp.org)
- [jamdocs.org](http://jamdocs.org)
- [Matrix Room: #jam](https://matrix.to/#/%23jam:bitcoin.kyoto)

