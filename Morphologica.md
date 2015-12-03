Using `MorphologicalOperators` class to reduce the noise in the images.

##Erosion

It's a fundemental mathematical morphological operator, the erosion removes pixels from features in an image and turns pixels off that were originally on.

This filter is represented by `public static GrayScaleImage erosion(GrayScaleImage img, AdjacencyRelation adj)` method.


### Dilation

It's a fundamental mathematical morphological operator, this operator is the opositive of erosion, instread of removing pixels from features, a complementary operation and can be used to add pixels.

This filter is represented by `public static GrayScaleImage dilation(GrayScaleImage img, AdjacencyRelation adj)` method.

### Opening

The combination of erosion followed by dilation, openings can be used in some cases to separate touching features.

This filter is represented by `public static GrayScaleImage opening(GrayScaleImage img, AdjacencyRelation adj)` method.

For example: Using the Opening filter in a noisy image.

```java
import mmlib4j.gui.WindowImages;
import mmlib4j.images.GrayScaleImage;
import mmlib4j.utils.ImageBuilder;
import mmlib4j.filtering.LinearFilters;
import mmlib4j.utils.AdjacencyRelation;
public class Mean {
     public static void main(String arg[]){		
		GrayScaleImage img;
		img = ImageBuilder.openGrayImage();
		WindowImages.show(img, "Image in");
		GrayScaleImage imgOut = LinearFilters.mean(img, AdjacencyRelation.getCircular(1.5));
		WindowImages.show(imgOut, "Image out");
		
	}
}
```
Results:

<table class="image">

<tr>
<td><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="250px"/><p> The image</p></td>
<td><img src="http://i.imgur.com/Cw6R1xP.jpg" alt="Standard noise" width="250px"/></td></tr>
<td><img src="http://i.imgur.com/Cw6R1xP.jpg" alt="Standard noise" width="250px"/></td></tr>
</table>


<table class="image">
<tr><td><img src="http://i.imgur.com/Mq2fdTz.png" alt="The image" width="250px"/>
</td><td><img src="http://i.imgur.com/OZqKm2D.jpg" alt="Salt and Pepper" width="250px"/></td></tr>
</table>


***