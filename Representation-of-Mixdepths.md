
* When? [Wednesday, March 16, 16:00 CET](https://everytimezone.com/s/f3a48f5d)
* Where? https://meet.jit.si/AccurateMixdepthRepresentation

Links
* [Mixdepth Concepts in Figma](https://www.figma.com/file/kfejZJFlwBywvLEnPEmJo1/JoinMarket-UI?node-id=3384%3A75311)
* [Privacy Levels PR](https://github.com/joinmarket-webui/joinmarket-webui/pull/51)

### Current Situation

![](https://user-images.githubusercontent.com/10026790/152549217-4039489d-bda8-447d-9b42-51f043c61a9c.png)

* Mixdepths are represented as "privacy levels" in the UI
* UI shows privacy is a linear progression from "low" to "high"

### The Problem

* Mixdepths are equal and do not map to privacy guarantees directly
* The default tumbler is circular, UTXOs from mixdepth 4 will end up in mixdepth 0 again

### The Goal

* Find a better metaphor and/or representation of mixdepths
* Be precise in the metaphor, we must not mislead users or give a wrong impression in regards to privacy guarantees

### Things to Consider

* Mixdepth is configurable, default is 5 [0-4]