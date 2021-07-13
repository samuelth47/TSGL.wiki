Now that you are done with 2D, let us look into 3D!

***Linux/Mac/WSL/Cygwin users***: Start off by creating a folder and name it "Tutorial11". Create a file inside of Tutorial1 and name it "cube.cpp". Then, navigate to the cloned TSGL folder and into the genericMakefile folder. Copy the Makefile into Tutorial1 and change the "TARGET" line so that "program" is now "cube".

***All platforms:*** Follow the steps in the [[Building Programs]] page on how to compile and run the program (This is a single-file program).

To clear things up, the z-coordinate is the **depth** into the screen. Think of it like stacking things into the screen.

3D comes into play with the three useful concepts: `yaw`, `pitch`, and `roll`.
To make it easier to understand, we will look at an example. TSGL provides various 3D classes for us to use.

Let us draw a Cube on a Canvas!

~~~{.cpp}
#include <tsgl.h>
using namespace tsgl;

int main() {
    Canvas c(0, 0, 600, 400, "3D!", GRAY);

    Cube cb(0, 0, 0, 150, 45, 45, BLACK);
    c.add(&cb);

    c.wait();
~~~

The ```Cube()``` constructor takes these parameters:

* The x-coordinate of the center of the Cube (`0`).
* The y-coordinate of the center of the Cube (`0`).
* The z-coordinate of the center of the Cube (`0`).
* The side length of the Cube (`150`)
* The Cube's yaw, in degrees. (`0`)
* The Cube's pitch, in degrees. (`0`)
* The Cube's roll, in degrees. (`0`)
* Color (`Black`)

Compile using `make` and run using `./cube`. You should see a square in the middle of the screen:

<img src="https://github.com/samuelth47/TSGL/blob/fix-api/wiki_media/Tutorial11_square.jpg" width="500" height="500" >