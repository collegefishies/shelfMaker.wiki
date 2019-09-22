Welcome to the shelfMaker wiki!

This program is designed to take in 5 parameters that describe your shelf, or divider box, if you're using this to sort the clothes in your drawers Marie Kondo style. The reason this is so nice is that it allows one to make shelves for happenstance cases. Like when you have some plywood that's of a different thickness than what you used last time. Or you have different sized electronics boxes this time.
![A shelf.](https://github.com/collegefishies/shelfMaker/blob/master/imgs/IMG_1708.jpg)
## Dependencies

python 2.7

[dxfwrite 1.2.1](https://pypi.org/project/dxfwrite/) -- use `sudo pip install dxfwrite`

argparser

## Usage

Open up the folder that shelfMaker is in and run
`python shelfMaker -h` for instructions. It's a CLI interface.

It spits out two dxf files that are all you need to laser cut a shelf!

## Useful Tips

Make a gauge bar yourself so you can ensure tight fits on your plywood pieces for easy assembly, when gluing or not gluing if the fit is good enough for your needs. If you laser cut the gauge with the one you'll use for the plywood you'll get reproducible fits! A 1/64" between sizes is all you need to make sure one will fit nice and solid.

![A thickness gauge for reproducible fits. Notice its stuck in there.](https://github.com/collegefishies/shelfMaker/blob/master/imgs/IMG_1749.jpg)