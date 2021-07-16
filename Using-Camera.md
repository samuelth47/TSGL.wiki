Let's look into an exciting part of 3D TSGL, the Camera. Yep, you heard that right. The 3D has a camera that you can move and configure.

We will use the same cube we built in the previous tutorial (3D aspects) for this example. Previously, we saw how to move the cube in 3D space. Now we are going to move the camera or your screen while the cube is still. You can look into [[Camera]] in the API to get more understanding.

Let us add the camera first:

~~~{.cpp}
#include <tsgl.h>
using namespace tsgl;

int main() {
    Canvas c(0, 0, 600, 400, "Camera!", GRAY);
    Camera *cam = c.getCamera();

    c.start();

    Cube cb(0, 0, 0, 150, 0, 0, 0, BLACK);
    c.add(&cb);

    c.wait();
}
~~~

Since we want to see the camera move, we want animation and so we will add a loop:

~~~{.cpp}
#include <tsgl.h>
using namespace tsgl;

int main() {
    Canvas c(0, 0, 600, 400, "Camera!", GRAY);
    Camera *cam = c.getCamera();

    c.start();

    Cube cb(0, 0, 0, 150, 0, 0, 0, BLACK);
    c.add(&cb);

    while(c.isOpen()) {
        c.sleep();
        ca->moveRight(0.5);
    }
    c.wait();
}
~~~

The above code creates the animation loop and moves the camera to right. You should see something like this:

<img src="https://github.com/samuelth47/TSGL/blob/fix-api/wiki_media/Tutorial13_right.gif" width="400" height="250">

The Camera class has various functions such as moving, setting position, and changing the yaw and pitch.

Now let us change the yaw and pitch, meaning let's rotate the camera(our screen)

~~~{.cpp}
#include <tsgl.h>
using namespace tsgl;

int main() {
    Canvas c(0, 0, 600, 400, "Camera!", GRAY);
    Camera *cam = c.getCamera();

    c.start();

    Cube cb(0, 0, 0, 150, 0, 0, 0, BLACK);
    c.add(&cb);

    while(c.isOpen()) {
        c.sleep();
        ca->moveRight(0.5);
    }
    c.wait();
}
~~~



