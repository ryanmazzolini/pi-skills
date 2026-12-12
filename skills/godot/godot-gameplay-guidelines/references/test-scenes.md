# Playable test scenes

A test scene is maintained game code. Ask before adding one. Agree on the starting situation the author wants to revisit and which inputs they need to vary.

- Put `<name>_test.tscn` beside the system it runs. Instance the real scenes and supply their dependencies from the test scene. Keep game code independent of the test scene.
- Expose the agreed starting conditions in the Inspector. For example, let the author choose a starting location and arrival point without playing through a campaign.
- Use isolated state. Running F6 must leave real saves and external services untouched.

Run the scene after changing its system. Verify it reaches the intended state without playing through unrelated screens. When changing the setup, vary a starting condition and check that the real system responds. Fix breakage caused by the change before handing it back.

Add automated coverage when the regression risk justifies maintaining it. A scene for human playtesting does not by itself require a new automated test.
