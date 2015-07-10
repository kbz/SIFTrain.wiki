In order to enjoy of a good sync, you'll need to determine 2 different factors that will affect your gameplay:

* Global Offset - Used to compensate for drawing time, the time it takes for the processor to draw the game screen
* Input Offset - Used to compensate for input delay related to the time it takes for the device to register an input.

### Procedure

1. Go to `Settings>Timing Settings` and set both offsets to 0ms
2. Go to `Settings>Volume Settings` and enable hit sounds, reduce the volume of the song to about 75 and set the feedback volume to 100
3. Save and Return.
4. `Play` > select any beatmap you usually play
5. Tap the screen and let the notes start popping.
6. Listen to the song vs the hint sounds.
7. If the hint sounds are coming out late, you need to compensate with **NEGATIVE** offset.
8. Go back to the `Settings>Timing Settings` and update the Global Offset (If negative offset is needed, move the slider to the left side, right otherwise) until you find the equilibrium point. 
9. Save and Return
10. Repeat 4-9 until you find the __spot__
11. After you've set the Global Offset Play a song (It is recommended to play a full song)
12. In the results screen, check the `Accuracy Range` bounds, and find the center spot.
12.1. For example I had -30.42ms to 20.03ms. The center would be at -5ms. Now, compensate it with 5ms. of **POSITIVE** offset.
13. Go to `Settings>Timing Settings` and update the Input offset by the amount required to turn the center into 0.

In general, one shouldn't need to change the input offset unless their device is old or unresponsive.