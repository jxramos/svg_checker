# svg_checker
simple SVG analyzer to load a local file and detect close nodes


This project defines the single file `svg_checker.html` which if you open locally in your browser will present two
inputs the first of which allows you to load a candidate svg file you wish to analyze to highlight nodes on each path
that are too close to one another.

The second input defines the minimum radial distance threshold beneath which two points are considered close and will
form a pair with the first element of the pair highligted with a transparent red filled circle with a magenta outline.

This tooling is useful to analyze complex SVG paths that have overlapping nodes that can present complications when used
in for instance laser engraving applications.

## Interaction

### Pan and Zoom
Once the image is displayed and loaded you may pan and zoom into the image using a drag and drop mouse input for panning
and by rolling the mouse wheel to zoom. Double clicking the image will reset the view of the image.

### Node Review Table
Clicking on the close nodes table will zero into that node on the image.

Use the review checkbox to mark those nodes already manually reviewed and dealt with. Checking a row's checkbox will hide that node's circular targeting annotation overlay so you may focus on the next problematic node.


## SVG File Review
Some helpful regexes to break apart subpaths in the svg path's `d` attribute for manual review and comprehension.

Tokenize the `d` attribute by commands `([^0-9, .-])`, replace with `\n$1`