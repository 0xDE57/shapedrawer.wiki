## Importing Shape Drawer into your project
To use shape drawer in your gradle project, add the following to your root build.gradle file:
 
```
allprojects {
	repositories {
		...
		maven { url 'https://jitpack.io' }
	}
}
```
And  in your core project add the dependency:
```
dependencies {
        implementation 'space.earlygrey:shapedrawer:master-SNAPSHOT'
}
```

See the [jitpack website](https://jitpack.io/#earlygrey/shapedrawer/-SNAPSHOT) for more info.


## Usage

To create a ShapeDrawer instance you just need a Batch and a TextureRegion. Typically this is a single white pixel so that you can easily colour it,
and this is best packed into an atlas with your other textures. However for testing purposes you can make one programmatically:

```java   
Pixmap pixmap = new Pixmap(1, 1, Format.RGBA8888);
pixmap.setColor(Color.WHITE);
pixmap.drawPixel(0, 0);
texture = new Texture(pixmap); //remember to dispose of later
pixmap.dispose();
TextureRegion region = new TextureRegion(texture, 0, 0, 1, 1);
```

Then instantiate a ShapeDrawer using whatever Batch you're currently using:

```java
ShapeDrawer drawer = new ShapeDrawer(batch, region);
```

To start drawing, simply call its drawing methods in between `Batch#begin()` and `Batch#end()`. Something like this:

```java
batch.begin();
drawer.line(0, 0, 100, 100);
batch.end();
```

## Updating
It's recommended to call the `update()` method whenever you change the projection or transformation matrices of the batch. This is because Shape Drawer keeps track of certain things internally, such as the size of a screen pixel in current batch coordinates. This is used internally for things like [line endpoint snapping](Pixel-Snapping), estimating how many lines are required to draw an ellipse, and deciding whether to use a [join type](Join-Types) when drawing paths or polygons and one is not specified.