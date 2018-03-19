Welcome to the slabby wiki!

# What it is:

A source Iteration method to solve 1-D planar geometry, fixed-source (non-fissile, Σf = 0), monoenergetic neutron transport problems with isotropic scattering.

Features include real-time plotting and diagnostics, easy input file setup, and convenient material data reading.

![Real-time plotting and diagnostics!](https://user-images.githubusercontent.com/22779182/37626754-9c0d894c-2ba7-11e8-9d43-5af0b4eb6610.gif)

# How to use:

Called from the command line with one parameter: the path to the input file. 
Example:

$ python Slabby.py ./slab1.ini

In the above example, slab1.ini is the input file, and it lives in the local folder.

The input file included in the repository, slab1.ini, has detailed instructions on it's use and setup.

For inhomogeneous problems, a material data file must be included, as detailed in slab1.ini.