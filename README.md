# Hi, I’m Wolfyeva 👋

I’m based in Taiwan. I build computer vision tools and desktop interfaces for reviewing badminton video. My research focuses on human–computer interaction (HCI), especially how people check and correct predictions during a rally.

[Portfolio](https://wolfyeva.github.io/) · [Résumé (PDF)](https://wolfyeva.github.io/Wolfyeva-Resume.pdf)

## Selected work

### 01 · S² Label Revision Tool
**Master’s thesis · HCI · Computer vision · Python · PyQt5 · OpenCV · NumPy · pandas**

One racket contact ends one shot and starts the next. For my thesis, I built an editor that lets reviewers correct that shared frame once and check both shots against the match video.

- **Inspect the rally.** The editor overlays the shuttle path, player positions and landing point, with separate visual cues for observed and estimated points.
- **Check a decision.** If a smash is labeled with a low contact, the interface flags the conflict. Reviewers can step through the footage, change the label and undo an edit.
- **Keep records aligned.** The editor maps each rally’s tracking frames to the full match timeline and checks neighboring labels for inconsistencies.

[Read about the interaction design](https://wolfyeva.github.io/#research) · Source code and research data remain private.

### 02 · [TrackNetV2](https://github.com/wolfyeva/TrackNetV2)
**Computer vision · Python · PyTorch**

The tracker exports an annotated video and a row for every frame. When the model loses sight of the shuttlecock, it flags the missing position so predictions stay aligned with the footage. I also reproduced and [fixed a Windows training issue](https://github.com/wolfyeva/TrackNetV2/issues/1#issuecomment-8122219371) reported by a user.

[Explore a rally frame by frame](https://wolfyeva.github.io/#tracknet) · [See the prediction format](https://github.com/wolfyeva/TrackNetV2/blob/main/examples/rally_ball.csv)

### 03 · [Stock Trading Platform](https://github.com/wolfyeva/Stock_Trading_Platform)
**Desktop software · JavaFX · JUnit · Maven**

I built a simulator for replaying historical prices and placing practice trades. A [desktop integration test](https://github.com/wolfyeva/Stock_Trading_Platform/blob/main/src/test/java/finalProject/controllers/DesktopFlowIT.java) runs the packaged app on Windows and Linux, buys and sells a share, and checks the saved balance after signing back in.
