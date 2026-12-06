# MatchBot Android prototype 0.1

## Important status
This is an early Android project prototype, not a finished automatic player and not an APK.
It currently contains:
- a 7x7 match-3 solver,
- horizontal and vertical match detection (3+),
- random refill and cascade simulation,
- Monte Carlo-style evaluation of legal adjacent swaps,
- a simple test screen with a generated sample board.

Not yet implemented:
- reading the actual game screen / recognizing the 5 jewel types,
- detecting the real game board coordinates,
- Android screen capture permission flow,
- accessibility-based tap automation,
- reading the game's actual score formula,
- reliable 30-move session automation.

The provisional scoring weights are placeholders and must be calibrated from real game observations.

## Build
Open this folder in Android Studio (recent version), allow Gradle sync, then Build > Build Bundle(s) / APK(s) > Build APK(s).
