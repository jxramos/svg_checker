# svg_checker
simple SVG analyzer to load a local file and detect close nodes


This project defines the single file `svg_checker.html` which if you open locally in your browser will present two
inputs the first of which allows you to load a candidate svg file you wish to analyze to highlight nodes on each path
that are too close to one another.

The second input defines the minimum radial distance threshold beneath which two points are considered close and will
form a pair with the first element of the pair highligted with a transparent red filled circle with a magenta outline.

This tooling is useful to analyze complex SVG paths that have overlapping nodes that can present complications when used
in laser engraving applications.

## Interaction
Once the image is displayed and loaded you may pan and zoom into the image using a drag and drop mouse input for panning
and by rolling the mouse wheel to zoom. Double clicking the image will reset the view of the image.