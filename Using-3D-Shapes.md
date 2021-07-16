Now that you have learned about TSGL's 3D aspects, let us put them to good use!

***Linux/Mac/WSL/Cygwin users***: Start off by creating a folder and name it "Tutorial12". Create a file inside of Tutorial12 and name it "shapes3D.cpp". Then, navigate to the cloned TSGL folder and into the genericMakefile folder. Copy the Makefile into Tutorial12 and change the "TARGET" line so that "program" is now "shapes3D".

***All platforms:*** Follow the steps in the [[Building Programs]] page on how to compile and run the program (this is a single-file program).

Let us again draw a Cube on a Canvas using an outside function!

~~~{.cpp}
#include <tsgl.h>
using namespace tsgl;

void Shapes3D(Canvas& c) {
  Cube *cube = new Cube(0, 0, 0, 100, 0, 0, 0, BLUE);
  cube->setRotationPoint(0,0,50);
  c.add(cb);

  while (c.isOpen()) {
    c.sleep();
    cube->changeYawBy(1);
    cube->changePitchBy(1);
  }

  delete cube;
}

int main() {
  Canvas c(0, 0, 700, 700, "Hello World!", GRAY, nullptr, FRAME);

  c.run(Shapes3D);
}
~~~

<img src="https://github.com/samuelth47/TSGL/blob/fix-api/wiki_media/Tutorial12_Animation1.gif" width=500 height=500/>

This creates a really cool animation, but next we will add more 3D Shapes and put them in a vector. From there we can animate every shape a little differently using its index in that vector.

~~~{.cpp}

~~~