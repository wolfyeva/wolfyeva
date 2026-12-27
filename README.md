# Hi, I’m Wolfyeva 👋

I’m based in Taiwan and build tools for analyzing badminton video. My work connects computer vision with the decisions people make when reviewing a rally.

[Portfolio](https://wolfyeva.github.io/) · [Résumé (PDF)](https://wolfyeva.github.io/Wolfyeva-Resume.pdf)

## Selected work

### 01 · S² Revision 2
**Master’s thesis · Video annotation · Private project**

One racket contact ends one shot and starts the next. For my thesis, I built a desktop tool that helps reviewers check that moment against the video and keep the annotations for adjacent shots consistent.

### 02 · [TrackNetV2](https://github.com/wolfyeva/TrackNetV2)
**Computer vision · Python · PyTorch**

The tracker exports an annotated video and a row for every frame. When the model loses sight of the shuttlecock, it flags the missing position so predictions stay aligned with the footage. I also reproduced and [fixed a Windows training issue](https://github.com/wolfyeva/TrackNetV2/issues/1#issuecomment-8122219371) reported by a user.

[Explore a rally frame by frame](https://wolfyeva.github.io/#tracknet) · [See the prediction format](https://github.com/wolfyeva/TrackNetV2/blob/main/examples/rally_ball.csv)

### 03 · [Stock Trading Platform](https://github.com/wolfyeva/Stock_Trading_Platform)
**Desktop software · JavaFX · JUnit · Maven**

I built a simulator for replaying historical prices and placing practice trades. A [desktop integration test](https://github.com/wolfyeva/Stock_Trading_Platform/blob/main/src/test/java/finalProject/controllers/DesktopFlowIT.java) runs the packaged app on Windows and Linux, buys and sells a share, and checks the saved balance after signing back in.
