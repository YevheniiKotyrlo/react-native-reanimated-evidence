# react-native-reanimated evidence

Before/after captures for pull requests to software-mansion/react-native-reanimated, and recordings for its issues.

Each pair is one scene, one device and one run, differing only in the code under test: `before` is `main` at the pull request's base commit, `after` is the pull request's branch. Web pairs are captured in headless Chromium at a 420 px viewport from `apps/web-example`, exported once per variant after building the package. Android pairs are captured on a stock Android emulator at 1140×2400 and 480 dpi from release builds of `apps/fabric-example`, one per variant.

[`images/issue-11702-hermesc-console-windows-recording.gif`](images/issue-11702-hermesc-console-windows-recording.gif) records [#11702](https://github.com/software-mansion/react-native-reanimated/issues/11702)'s reproducer, [the gist](https://gist.github.com/YevheniiKotyrlo/aedb70e494cdd90de29a5b5290c02b36)'s `repro.mjs` as published, run from an elevated Command Prompt on Windows 11 with Node 26.13.1: the run in real time, then its flashes again, 8× slower. [`captures/issue-11702-hermesc-console-windows-recording.mp4`](captures/issue-11702-hermesc-console-windows-recording.mp4) is the same clip as a video.

[`images/issue-11147-new-host-without-ref.png`](images/issue-11147-new-host-without-ref.png) shows [#11147](https://github.com/software-mansion/react-native-reanimated/issues/11147)'s reproducer, [the gist](https://gist.github.com/YevheniiKotyrlo/ad321fc4e8e4ce520e6350b9be6bbf4f)'s `repro.mjs` as published, on Reanimated 4.8.1, release build, Android 11 emulator.
