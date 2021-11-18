There is a Web UI prototype, written in React, which has some initial functionality. The prototype builts upon work done by [Shobhitaa](https://github.com/shobhitaa), [Abhishek](https://github.com/abhishek0405), and Adam (waxwing) himself. The screenshots below are from [Dennis' branch](https://github.com/dennisreimann/jm-web-client, commit [ba26cf637076444c7fadc82f6538eee5bd3b796a](https://github.com/dennisreimann/jm-web-client/commit/ba26cf637076444c7fadc82f6538eee5bd3b796a).

![Wallet Screen (prototype)](https://i.imgur.com/fXu8zqf.png)


# RaspiBlitz Setup

While this prototype will hopefully be available as a packaged version soon, here is how you can set it up and play around with it yourself.

### Prerequisites: RaspiBlitz with JoinMarket & JoinMarket API Service

1. Install [JoininBox](https://github.com/openoms/joininbox) on your [RaspiBlitz](https://github.com/rootzoll/raspiblitz): 

You can install it via the RaspiBlitz Services menu: ```Services > j [BTC JoinMarket+JoininBox menu]```

2. Generate a self-signed certificate for the JoinMarket API Service as described [here](https://linuxize.com/post/creating-a-self-signed-ssl-certificate/).

```
(jmvenv) joinmarket@raspberrypi:~ $ openssl req -newkey rsa:4096 -x509 -sha256 -days 3650 -nodes -out cert.pem -keyout key.pem

```