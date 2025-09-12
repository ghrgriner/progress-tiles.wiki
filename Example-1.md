Below are four screenshots from the tiling pattern used in Example 1. The application has been placed in front of a web browser displaying an [ultra deep field image](https://en.wikipedia.org/wiki/Observable_universe#/media/File:HubbleUltraDeepFieldwithScaleComparison.jpg) from the Hubble space telescope. The program was run with a denominator of 100, and the images display the progress when the work is is 0% done, 1% done, 75% done, and 100% done, respectively. There are approximately 200 tiles in the pattern, so when 1% of the work is completed, two tiles (a large partial tile on the right border and a small partial tile on the left border) are changed to the 'done' state, which for this pattern was defined as complete transparency. The program was run with the default setting that toggles the state of the border tiles first, so we see in the image with 1% of the work completed, the two tiles changed were border tiles. Similarly, for the image with 75% of the work completed, all the border tiles have been changed to the 'done' state.

As noted in the (small) footnotes, the attribution for the images is: Starting tile pattern based on the hat tiling in a [looping animated GIF](https://cs.uwaterloo.ca/~csk/hat/examples/animation.gif) by David Smith, Joseph Samuel Myers, Craig S. Kaplan, and Chaim Goodman-Strauss, used under [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/) / This is a recreation of the original rather than a screenshot, and the cropping, colors, and vertical orientation differ slightly from the original.

<img alt="A screen shot of the program. The display area is covered with about 200 hat-shaped 13-sided tiles in 4 different colors. A footnote to the window provides attribution information for the starting pattern." src="https://github.com/ghrgriner/progress-tiles/blob/main/example_1/ex1_100_100.png" width="400">

<img alt="A screen shot of the program after the program receives the message that 1/100 of the work has been completed.
Two of the approximately 200 tiles are now transparent. The transparent tiles are on the image border." src="https://github.com/ghrgriner/progress-tiles/blob/main/example_1/ex1_99_100.png" width="400">

<img alt="A screen shot of the program after the program receives the message that 75/100 of the work has been completed.
About 50 of the approximately 200 original tiles are not yet transparent. All tiles on the image border are transparent.
The background image is an enlarged photo of the night sky with an inset of the moon in the bottom left." width="400">

<img alt="A screen shot of the program after the program receives the message that all of the work has been completed.
All of the tiles covering the background photo are transparent and the background photo is now fully visible. The
application title bar, border, and attribution footnote are still visible." src="https://github.com/ghrgriner/progress-tiles/blob/main/example_1/ex1_0_100.png" width="400">