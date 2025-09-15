## Example 1

Below are four screenshots from the tiling pattern used in Example 1. The application has been placed in front of a web browser displaying an [ultra deep field image](https://en.wikipedia.org/wiki/Observable_universe#/media/File:HubbleUltraDeepFieldwithScaleComparison.jpg) from the Hubble space telescope. The program was run with a denominator of 100, and the images display the progress when the work is is 0% done, 1% done, 75% done, and 100% done, respectively. There are approximately 200 tiles in the pattern, so when 1% of the work is completed, two tiles (a large partial tile on the right border and a small partial tile on the left border) are changed to the 'done' state, which for this pattern was defined as complete transparency. The program was run with the default setting that toggles the state of the border tiles first, so we see in the image with 1% of the work completed, the two tiles changed were border tiles. Similarly, for the image with 75% of the work completed, all the border tiles have been changed to the 'done' state.

As noted in the small footnote in the screenshot, the attribution for the images is: Starting tile pattern based on the hat tiling in a [looping animated GIF](https://cs.uwaterloo.ca/~csk/hat/examples/animation.gif) by David Smith, Joseph Samuel Myers, Craig S. Kaplan, and Chaim Goodman-Strauss, used under [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/) / This is a recreation of the original rather than a screenshot, and the cropping, colors, and vertical orientation differ slightly from the original.

[![A screen shot of the program. The display area is covered with about 200 hat-shaped 13-sided tiles in 4 different colors. A footnote to the window provides attribution information for the starting pattern.](https://github.com/ghrgriner/progress-tiles/blob/main/example_1/ex1_100_100_thumb.png)](https://github.com/ghrgriner/progress-tiles/blob/main/example_1/ex1_100_100.png)
[![A screen shot of the program after the program receives the message that 1/100 of the work has been completed. Two of the approximately 200 tiles are now transparent. The transparent tiles are on the image border.](https://github.com/ghrgriner/progress-tiles/blob/main/example_1/ex1_99_100_thumb.png)](https://github.com/ghrgriner/progress-tiles/blob/main/example_1/ex1_99_100.png)
[![A screen shot of the program after the program receives the message that 75/100 of the work has been completed. About 50 of the approximately 200 original tiles are not yet transparent. All tiles on the image border are transparent. The background image is an enlarged photo of the night sky with an inset of the moon in the bottom left.](https://github.com/ghrgriner/progress-tiles/blob/main/example_1/ex1_25_100_thumb.png)](https://github.com/ghrgriner/progress-tiles/blob/main/example_1/ex1_25_100.png)
[![A screen shot of the program after the program receives the message that all of the work has been completed. All of the tiles covering the background photo are transparent and the background photo is now fully visible. The application title bar, border, and attribution footnote are still visible.](https://github.com/ghrgriner/progress-tiles/blob/main/example_1/ex1_0_100_thumb.png)](https://github.com/ghrgriner/progress-tiles/blob/main/example_1/ex1_0_100.png)

We also have created coordinate files for other selected tiles in the 'hat-family' (e.g., see Figure 2.3 in [1] for a description of this family). These include the degenerate cases of the comet and chevron. We do not include screenshots here, however.

## Example 2

Example 2 is a larger example of the 'hat' tiles by the same authors as program 1. Here, we also illustrate the behavior of the program when the display window aspect ratio does not match that of the tile canvas. In the first example, the display window is the same aspect ratio and all tiles are shown, except for the 1% that are transparent. In the second example, the width is much less, so only the left-most portion of the image from the first window is shown. Note that here the image is in front of a black background instead of a picture from the Hubble telescope.

This example illustrates how resizing the image may lead to different tiles being in the 'stop' state, as tiles not visible (entirely out of the display area) are not considered when calculating the percentage done.

As noted in the small footnote in the screenshot, the attribution for the images is: Starting tile pattern based on [patch647.png](https://cs.uwaterloo.ca/~csk/hat/examples/patch647.png) by David Smith, Joseph Samuel Myers, Craig S. Kaplan, and Chaim Goodman-Strauss, used under [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/) / The colors have been changed to be simlar to [other examples](https://cs.uwaterloo.ca/~csk/hat) by the authors. The cropping may also differ slightly or substantially (depending on the window size).

[![A screen shot of the program. The display area is covered with about 650 hat-shaped 13-sided tiles in 4 different colors, and 7 of the tiles are transparent, revealing a black background. The image is approximately 60% wider than it is tall. A footnote to the window provides attribution information for the starting pattern.](https://github.com/ghrgriner/progress-tiles/blob/main/example_2/ex2_99_100_full_thumb.png)](https://github.com/ghrgriner/progress-tiles/blob/main/example_2/ex2_99_100_full.png)

[![A screen shot of the program. The display area is covered with about 150 hat-shaped 13-sided tiles in 4 different colors. The height and image scale is the same as the previous image, but only the left-most portion of the previous image is shown. Two of the tiles are transparent. One of the transparent tiles is also a transparent tile from the previous, wider screenshot. The other transparent tile is a tile that used to be in the interior of the previous image and is now on the border. A footnote to the window provides attribution information for the starting pattern.](https://github.com/ghrgriner/progress-tiles/blob/main/example_2/ex2_99_100_cropped_thumb.png)](https://github.com/ghrgriner/progress-tiles/blob/main/example_2/ex2_99_100_cropped.png)

## Example 3
Example 3 illustrates a tiling pattern where the 'stop' state of the tiles is an opaque color rather than transparent. This is the image displayed with 50% of the work done, and 50% of the tiles are changed to a shade of green instead of red.

[![A screen shot of the program. The display area is covered with 90 full or partial hexagonal tiles. The starting color for the tiles are different shades of red and the stopping color for the tiles are different shades of green. 50% of the tiles have a green shade, which include all of the border tiles. Unlike the previous images, there is no attribution footnote.](https://github.com/ghrgriner/progress-tiles/blob/main/example_3/ex3_50_100_thumb.png)](https://github.com/ghrgriner/progress-tiles/blob/main/example_3/ex3_50_100.png)

## Example 4

These tilings are based on a starting tiling pattern of about 300 monochiral Tile(1,1) tiles from the authors of [2]. A variant is also shown where the straight polygon edges are replaced with alternating inward and outward curves.

As noted in the small footnote in the screenshot, the attribution for the first image is: Starting tile pattern based on an aperiodic Tile(1,1) tiling in [patch.png](https://cs.uwaterloo.ca/~csk/spectre/examples/patch.png) by David Smith, Joseph Samuel Myers, Craig S. Kaplan, and Chaim Goodman-Strauss, used under [CC BY 4.0](http://creativecommons.org/licenses/by/4.0/) / The cropping and colors differ from the original.

The attribution for the second image is the same as the first with the addition: Polygon edges have been replaced with alternating inward and outward curves to create a tile that only admits monochiral tilings.

[![A screen shot of the program. The display area is covered with about 300 identical 13-sided polygonal tiles. About one-seventh of the starting tiles are colored purple, and the remainder are grey. A footnote to the window provides attribution information for the starting pattern.](https://github.com/ghrgriner/progress-tiles/blob/main/example_4/ex4_100_100_thumb.png)](https://github.com/ghrgriner/progress-tiles/blob/main/example_4/ex4_100_100.png)
[![A screen shot of the program. The display area is covered with about 300 identical tiles. The straight edges of the polygons are now replaced with curves that bend alternatingly inward and outward on each edge. About one-seventh of the starting tiles are colored purple, and the remainder are grey. A footnote to the window provides attribution information for the starting pattern.](https://github.com/ghrgriner/progress-tiles/blob/main/example_4/ex4_curved_thumb.png)](https://github.com/ghrgriner/progress-tiles/blob/main/example_4/ex4_curved.png)

Two more incomplete tilings are provided. They are incomplete in the sense that the user may want to crop or crop-and-rotate the images
so that no tile-less margin is visible. These illustrate the hats-in-turtles and turtles-in-hats tilings described in [2].

The attribution for the third image is the same as the first with the addition: The Tile(1,1) tiles are replaced by turtles surrounded by hats.

The attribution for the fourth image is the same as the first with the addition: The Tile(1,1) tiles are replaced by hats surrounded by turtles.

[![A screen shot of the program. The display area is covered with about 300 tiles in 'turtle' and 'hat' shapes. Individual purple 'turtle' tiles are surrounded by six or seven grey 'hat' tiles.  The tile area is not cropped and the tile arrangement is an approximate rotated square where the edges are rotated slightly counter-clockwise (perhaps 15 degrees) compared to the Tile(1,1) images. A footnote to the window provides attribution information for the starting pattern.](https://github.com/ghrgriner/progress-tiles/blob/main/example_4/ex4_turtles_in_hats_thumb.png)](https://github.com/ghrgriner/progress-tiles/blob/main/example_4/ex4_turtles_in_hats.png)
[![A screen shot of the program. The display area is covered with about 300 tiles in 'turtle' and 'hat' shapes. Individual purple 
'hat' tiles are surrounded by six or seven grey 'turtle' tiles. The tile area is not cropped and the tile arrangement is an approximate rotated square where the edges are rotated slightly clockwise (perhaps 15 degrees) compared to the Tile(1,1) images. A footnote to the window provides attribution information for the starting pattern.](https://github.com/ghrgriner/progress-tiles/blob/main/example_4/ex4_hats_in_turtles_thumb.png)](https://github.com/ghrgriner/progress-tiles/blob/main/example_4/ex4_hats_in_turtles.png)

# References
[1] Smith D, Myers JS, Kaplan CS, Goodman-Strauss C. An aperiodic monotile. Combinatorial Theory, 4(1):1-91.

[2] Smith D, Myers JS, Kaplan CS, Goodman-Strauss C. A chiral aperiodic monotile. Combinatorial Theory, 4(2):1-25.
