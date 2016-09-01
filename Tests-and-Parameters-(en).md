General setup of every test:
* there is an independent variable n, which is specific for each test (e.g. # of drawn objects, # of drawn lines); at the start of the test, minimal and maximal values are given in addition to the step width.
* there is a dependent variable t, which is always the time needed to render each frame in seconds (delta time).
* the variable n starts at the minimal value and is increased every 10 frames with one step, until the max value is reached. In the 10 frames inbetween each step, we measure the average time needed to render the frames and log the results as "n-t-tupel", e.g. (2000, 0.11231)
* for every test the data rows from each framework are visualized in a chart

These are the definitions for all available testmodules. All modules can be run indepentendly or combined freely. n is the independent variable mentioned above. In addition the framework with the "standard" implementation is mentioned:

Flags:
* "no_output": no object is drawn to the screen. All the internal computations of every other tests is done normally.
* "animation": n objects are drawn in the upper right corner and initialized with a random velocity in X and Y direction. With every Frame the Position of each Object is updated according to its velocity. The Y Velocity is altered by "gravity". If the bottom of the screen is reached, its Velocity is inverted. This creates the illusion of a jumping animation for the objects. (XNA)
* "alpha": Additionally to the existing textures, the texture "wabbit_ghost" is added to the texture-pool for the test. This texture is special for having high alpha values for each pixel.
* "bunnies": Explicitly draw Bunnies. This flag is needed if you want to combine the drawing of textured Bunnies with primitive Objects like Circles. If no other flag is set, this Bunnies will spawn with the "wabbit_0" texture.
* "circles": Instead of Bunnies, the primitive Circle is drawn with random color and initial radius 13. (SDL)
* "colorchange:" Every Object, including the texturized Bunnies, change their color/tint with each frame.
* "hdtexture": Additionally to the existing textures, the texture "wabbit_hd" is added to the texture-pool for the test. This texture is special for having a very high resolution. It is initally scaled down to a height of 37px (LibGDX)
* "lines": Instead of Bunnies, the primitive Line is drawn with random color and is defined by the points (0,0), (26,37) (SDL)
* "multitexture": Additionally to the existing textures, the textures "wabbit_1" and "wabbit_2" is added to the texture-pool for the test.
* "points": Instead of Bunnies, a single Pixel with random color is drawn.
* "pulsation": With every Frame the scale of the object is changed with a Growth Value (initially +0.1). If the Scale is >= 5 or <= 0.2 the Growth is inverted (multiplied with -1) (LibGDX)
* "random": The objects are spawned with a random position (SDL)
* "rectangles": Instead of Bunnies, the primitive Rectangle is drawn with random color and is defined by the points (0,0), (26,37) (SDL)
* "scaled": The objects are spawned with a random scale for X and Y Dimension independently between 0.2 and 5.0
* "teleport": Each Object changes its Position with each frame to a new random coordinate
* "texturechange": Each Bunny changes its texture to a new random texture from the texturepool (XNA)
* "texts": Instead of textured Bunnies, the Text ("Hello World!") is rendered with a random color (SDL)
* "thin": Additionally to the existing textures, the texture "wabbit_y" is added to the texture-pool for the test. It is special for its thin form, which is not ideally approximated by a rectangle and thus has much full transparancy.
* "tinted": Every Object, including the texturized Bunnies, spawn with a random color/tint.
* "triangles": Instead of Bunnies, the primitive Triangle is drawn with random color and is defined by the points (0,37), (26,37), (13,0) (Patrick, SDL)


