## Hat and Spectre Tilings

The coordinate files and programs that generate them for the Smith et al [1-2] hat and spectre tiles might be of interest even to those users not interested in using the tilings as 'progress bars' or puzzles to be disassembled / assembled.

Smith, et al have provided apps (for the [hat](https://cs.uwaterloo.ca/~csk/hat/app.html) and [spectre](https://cs.uwaterloo.ca/~csk/spectre/app.html)) that can generate large tilings for these tiles. These tilings can be saved as SVG files, and the users could extract the vertex coordinates from these files. This can be done for larger patches of tiles that we implemented.  However, the 'hat' app only creates tilings for the 'hat' tile, i.e. the `Tile(1, sqrt(3))` tile, but does not allow the user to easily create tilings for other `Tile(a,b)` tiles, whereas our program does. For example, users looking to recreate [the animated GIF](https://cs.uwaterloo.ca/~csk/hat/examples/animation.gif) of the authors would probably find it easier to start with our program.

The 'spectre' app of the authors offers a greater variety in tilings, including the `Tile(1,1)`, a `Spectre` tile (with the edges curved to enforce chirality), and hats-in-turtles and turtles-in-hats tilings. However, again recreating [the animated GIF](https://cs.uwaterloo.ca/~csk/hat/examples/animation.gif) that that smoothly transforms the hats-in-turtles tiling to the spectre tiling to the turtles-in-hats tiling would require intermediate tilings that consist of tiles `Tile(a, 1)` and `Tile(1,a)`. 

It is likely also easier for users who wish to visualize patches with other 'Spectre' tiles to use our program as this is a relatively simple change in `show_progress.py`. Here, we are referring to a tiles that replace the straight edges of `Tile(1,1)` with different shaped curves.

Of course, any cases where we suggest our program is easier only refers to manipulation of those tile patches where we have already described which edges are shared between tiles.

## Limitations
This simple app has several limitations:

- The file containing the tiling coordinates read by `show_progress.py` is a bit unwieldy. For example, it contains one row per tile, but the first row is also used to communicate settings that don't change by tile (e.g., like the overall image width and height).
- `show_progress.py` is configured by changing parameters in the file itself, rather than via command-line arguments or menus. There are a few settings that are read from the file that stores the tile coordinates also.
- `show_progress.py` is designed for use on POSIX systems. At the very least, it will block and wait for the FIFO writer to connect on a Windows system. We have not provided any installation package / guidance for this program on Windows. The other Python programs that generate the coordinate files can be run on both *nix and Windows environments, but we haven't tested the latter.
- The example hats-in-turtles and turtles-in-hats tilings of [2] that we provide are incomplete. That is, they have not been cropped or rotated and cropped so that no background is visible.
- We haven't formally packaged this app or identified dependencies. The installation instructions are 'create an environment where GTK v4.0 and libadwaita v1.0 are available'.

## References
[1] Smith D, Myers JS, Kaplan CS, Goodman-Strauss C. An aperiodic monotile. Combinatorial Theory, 4(1):1-91.

[2] Smith D, Myers JS, Kaplan CS, Goodman-Strauss C. A chiral aperiodic monotile. Combinatorial Theory, 4(2):1-25.
