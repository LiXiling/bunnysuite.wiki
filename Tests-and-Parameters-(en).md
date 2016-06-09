General setup of every test:
* there is an independent variable n, which is specific for each test (e.g. # of drawn objects, # of drawn lines); at the start of the test, minimal and maximal values are given in addition to the step width.
* there is a dependent variable t, which is always the time needed to render each frame in seconds (delta time).
* the variable n starts at the minimal value and is increased every 10 frames with one step, until the max value is reached. In the 10 frames inbetween each step, we measure the average time needed to render the frames and log the results as "n-t-tupel", e.g. (2000, 0.11231)
* for every test the data rows from each framework are visualized in a chart

These are the definitions for all available tests. n is the independent variable mentioned above. In addition, the responsible team member for conceptualizing the test and the framework with the "standard" implementation is mentioned:

Standard-Tests:
* "standard": n bunnies are drawn at a fixed position (upper left corner). (Patrick, SDL)
* "random": n bunnies are drawn each frame at a new, random position. (Patrick, SDL)
* "scaled": n bunnies are drawn at a random fixed position. With each frame, the scale of each bunny is changed (initial growth +0.1). Once the scale >=5 or <=0.2, the growth rate is multiplied by -1. (Victor, LibGDX)
* "multitexture": n bunnies are drawn at a random fixed position. Each bunny has a fixed texture, chosen randomly from 3 textures. (Victor, LibGDX)
* "texturechange": n bunnies are drawn at a random fixed position. With each frame each bunny changes its texture randomly to one out of 3 textures. (Max, XNA)
* "animation": n bunnies are drawn at the upper left corner. Each bunny is initialized with a random speed value in X and Y direction. Once a bunny reaches the border of the frame, its direction is reversed. It is also affected by gravity. Both X and Y speed have a max value. With each frame the position of each bunny is updated according to its speed. This gives the illusion of a jumping animation. (Max, XNA)
