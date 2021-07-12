# TEXT

Placing text on a Canvas is pretty straight forward. It essentially requires a font file for the rendered text and creating Text objects.

***Linux/Mac/WSL/Cygwin users:*** Follow the steps from the previous tutorials. Name the folder "Tutorial4" and the file "text.cpp". Replace "program" in the "TARGET" line of the Makefile with "text".

***All platforms:*** Follow the steps in the [[Building Programs]] page on how to compile and run the program (This is a single-file program).

Let's start by creating a Canvas object and initializing it:

~~~{.cpp}
#include <tsgl.h>
using namespace tsgl;

int main() {
  Canvas c(0, 0, 500, 500, "Texture example", GRAY);
  c.start();
  c.wait();
}

~~~

Alright, now let's add some text!

What should we say? What message should we broadcast to the world?

How about "Hello, World!"?

Perfect. Now, let's set our font. For the purposes of this tutorial, we have a font file already inside your /usr/include, `FreeMono.ttf`. The font file (along with a plethora of others) is located in the `freefont` folder which is in the `assets` folder located in the `/usr/include/TSGL/assets/freefont` for Linux/WSL/Cygwin and `/usr/local/include/TSGL/assets/freefont` for macOS. We have created a `FONT` environment variable, so to use it you just call `FONT`.

TSGL is compatible with FreeType fonts, so you can use any fonts in the freefont folder.

## Text on the Background
~~~{.cpp}
#include <tsgl.h>
using namespace tsgl;

int main() {
    Canvas c(0, 0, 500, 500, "Texture example");
    Background *bgp = c.getBackground();

    c.start();

    bgp -> drawText(0, 0, 0, "Hello World!", FONT, 50, 0, 0, 0, BLACK);

    c.wait();
}

~~~

## Text on the Canvas

~~~{.cpp}
#include <tsgl.h>
using namespace tsgl;

int main() {
    Canvas c(0, 0, 500, 500, "Texture example");

    c.start();

    Text hello(0, 0, 0, L"Hello World!", FONT, 50, 0, 0, 0, BLACK);
    c.add(&hello);

    c.wait();
}

~~~

It should look like this:

<img src="https://github.com/samuelth47/TSGL/blob/fix-api/wiki_media/tutorial4_text.jpg" width="500" height="500">

`drawText()` and `Text()` create a text item. They take in these parameters:

* The x-coordinate of the Text's center location(`0`)
* The y-coordinate of the Text's center location(`0`)
* The z-coordinate for the depth of the Text in 3D space(`0`)
* The path to the font file(`FONT`)
* The text to render (`Hello, World!`).
* The size of the text (`50`).
* The yaw of the Text in 3D space(`0`)
* The pitch of the Text in 3D space(`0`)
* The roll of the Text in 3D space(`0`)
* The color of the text (`BLACK`)


Once you are ready to render the Text object, it can be added to a Canvas the same way a Shape is, using Canvas's `add()` method.
That is essentially how you render text onto a Canvas!

## Image on a Background
~~~{.cpp}
#include <tsgl.h>
using namespace tsgl;

int main() {
    Canvas c(0, 0, 500, 500, "Texture example");

    c.start();

    Image img(0, 0, 0, "filename.jpg", 300, 350, 0, 0, 0, 1.0f);
    c.add(&img);

    c.wait();
}

~~~

## Image on a Canvas

You can also render images onto a Canvas as well. The process is the same for creating an Image object: `Image()`. 

~~~{.cpp}
#include <tsgl.h>
using namespace tsgl;

int main() {
    Canvas c(0, 0, 500, 500, "Texture example");

    c.start();

    Image img(0, 0, 0, "background.jpg", 300, 350, 0, 0, 0, 1.0f);
    c.add(&img);

    c.wait();
}

~~~

It should look like this:

<img src="https://github.com/samuelth47/TSGL/blob/fix-api/wiki_media/tutorial4_image.jpg" width="500" height="500">

Both take in these parameters:

* The x-coordinate of the center of the image(`0`)
* The y-coordinate of the center of the image(`0`)
* The z-coordinate of the center of the image(`0`)
* The file name of the image (if it is in the current directory or else it must be a directory path to the image file).(`background.jpg`)
* The width of the image(`300`)
* The height of the image(`350`)
* The yaw orientation of the image(`0`)
* The pitch orientation of the image(`0`)
* The roll orientation of the image(`0`)
* The alpha value of the image (`1.0f`)

The alpha value determines whether or not the image should be transparent. We will take a closer look at alpha values in the next tutorial, Using Colors.

## Putting Text and Images together

Let's look at an example where we first draw an image and then draw text on top of it. You can get pictures from the `pics` folder located in the `assets` folder which is located in the cloned TSGL directory. TSGL handles `.jpg`, `.png`, and `.bmp` picture files perfectly fine. Copy over whatever picture file you would like to draw text on (either in your project folder) and then pass the full file name into the file name parameter for `Image()`.

~~~{.cpp}
#include <tsgl.h>
using namespace tsgl;

int main() {
    Canvas c(0, 0, 500, 500, "Texture example", GRAY);

    c.start();

    Image img(0, 0, 0, "background.jpg", c.getWindowWidth(), c.getWindowHeight(), 0, 0, 0, 1.0f);
    Text hello(0, 0, 0, L"Hello World!", FONT, 50, 0, 0, 0, BLACK);

    c.add(&img);
    c.add(&hello);

    c.wait();
}

~~~
c.getWindowWidth() and c.getWindowHeight() set the image size to the size of the canvas.
For the purposes of this tutorial, we used `background.jpg`.

Recompile and run. The image should now appear and the text "Hello, World!" should be drawn on top of it.
The final result should look like this:

<img src="https://github.com/samuelth47/TSGL/blob/fix-api/wiki_media/tutorial4_text%26image.jpg" width="500" height="500">

In sum, you can create text using `drawText()` or `Text()` and Images using `Image()`.

That concludes this tutorial!

In the next tutorial, [[Using Colors]], you get to learn about colors!
