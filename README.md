# Hi, I'm Wolfyeva 👋

I build computer vision tools for badminton videos and write software in Python, C, and Java. I’m especially interested in what happens when a model loses track of a fast-moving object.

## [TrackNetV2](https://github.com/wolfyeva/TrackNetV2) · Python and PyTorch

TrackNetV2 tracks the shuttlecock during a rally and exports an annotated video and a CSV. When the model can’t locate the shuttlecock, the CSV still records the frame with `Visibility=0`. That keeps the predictions aligned with the video.

[See the trajectory](https://github.com/wolfyeva/TrackNetV2/blob/main/docs/trajectory.svg) · [Inspect the frame data](https://github.com/wolfyeva/TrackNetV2/blob/main/examples/rally_ball.csv)

I also maintain the project. When a user reported that training failed on Windows, I reproduced the error, traced it to a hard-coded path separator, and [documented the fix](https://github.com/wolfyeva/TrackNetV2/issues/1#issuecomment-8122219371).

## More projects

- **[Mini LISP Interpreter](https://github.com/wolfyeva/Mini_LISP_Interpreter)** · C, Flex, Bison. Why does `(if #f (/ 5 0) 17)` return `17`? The interpreter builds a syntax tree and evaluates only the selected branch. The [test suite](https://github.com/wolfyeva/Mini_LISP_Interpreter/blob/main/tests/test_interpreter.py) checks this behavior, type errors, and integer overflow.
- **[Stock Trading Platform](https://github.com/wolfyeva/Stock_Trading_Platform)** · JavaFX, Maven, JUnit. Replay historical prices, place simulated orders, and see how the next closing price changes an open position. [GitHub Actions](https://github.com/wolfyeva/Stock_Trading_Platform/blob/main/.github/workflows/build.yml) runs unit and UI tests on Windows and Linux.
