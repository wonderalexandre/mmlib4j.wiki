# Filters based on neighborhood

Filters based on neighborhood are available in `Linear Filters` and `Morphological Operators BasedOnSE` classes.

### Mean Filter

Mean filtering is a simple, intuitive and easy way to implement method of smoothing images, i.e. reducing the amount of intensity variation between one pixel and the next one. 

This filter is represented by `public static GrayScaleImage mean(GrayScaleImage img, AdjacencyRelation adj);` or 
`public static GrayScaleImage median(GrayScaleImage img, AdjacencyRelation adj, GrayScaleImage imgOut);` methods.

For example: 

```java
import mmlib4j.gui.WindowImages;
import mmlib4j.images.GrayScaleImage;
import mmlib4j.utils.ImageBuilder;
import mmlib4j.filtering.LinearFilters;
import mmlib4j.utils.AdjacencyRelation;
public class Mean {
     public static void main(String arg[]){		
		GrayScaleImage img = ImageBuilder.openGrayImage();
		WindowImages.show(img, "Input image");
		
		AdjacencyRelation adj = AdjacencyRelation.getCircular(1.5); 
		
		GrayScaleImage imgMean = LinearFilters.mean(img, adj);
		WindowImages.show(imgMean, "Mean image");
	}
}
```


### Median Filter

The median filter is normally used to reduce noise sal and pepper.

This filter is represented by `public static GrayScaleImage median(GrayScaleImage img, AdjacencyRelation adj);` or 
`public static GrayScaleImage median(GrayScaleImage img, AdjacencyRelation adj, GrayScaleImage imgOut);` methods.

For example: 

```java
import mmlib4j.gui.WindowImages;
import mmlib4j.images.GrayScaleImage;
import mmlib4j.utils.ImageBuilder;
import mmlib4j.filtering.LinearFilters;
import mmlib4j.utils.AdjacencyRelation;

public class Median {
         public static void main(String arg[]){		
		GrayScaleImage img = ImageBuilder.openGrayImage();
		WindowImages.show(img, "Image in");
		GrayScaleImage imgMedian = LinearFilters.median(img, AdjacencyRelation.getCircular(1.5));
		WindowImages.show(imgMedian, "median");
		
	}
}
```

