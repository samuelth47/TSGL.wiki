Now that you have learned about TSGL's 3D aspects, let us put them to good use!

***Linux/Mac/WSL/Cygwin users***: Start off by creating a folder and name it "Tutorial12". Create a file inside of Tutorial12 and name it "shapes3D.cpp". Then, navigate to the cloned TSGL folder and into the genericMakefile folder. Copy the Makefile into Tutorial12 and change the "TARGET" line so that "program" is now "shapes3D".

***All platforms:*** Follow the steps in the [[Building Programs]] page on how to compile and run the program (this is a single-file program).

Let us again draw a Cube on a Canvas!

~~~{.cpp}
#include <tsgl.h>
using namespace tsgl;

int main() {
    Canvas c(0, 0, 500, 500, "Hello World!", GRAY);

    c.start();

    Cube cb(0, 0, 0, 100, 0, 0, 0, BLUE);
    c.add(&cb);

    c.wait();
}
~~~