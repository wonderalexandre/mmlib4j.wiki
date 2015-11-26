Using the `AdjacencyRelation` class to get adjacency relation on pixels.

The adjacency relation data are stored in a offset array.

For example: get a new 4-connectivity adjacency relation.
- `AdjacencyRelation adj = AdjacencyRelation.getAdjacency4();`

The offset (displacements) array can be accessed by

```java
 AdjacencyRelation adj = AdjacencyRelation.getAdjacency4();
 for(int i=0; i < adj.getSize(); i++){
    int offsetX = adj.getX(i);
    int offsetY = adj.getY(i);
 }
```
and contains the values

|    |  -1      | 0  |  +1      |
|------| ------ |:------:| ------:|
|**-1** |  | (0,-1)  |  |
|**0** |  (-1,0) | (0,0)  | (1,0) |
|**+1** |  | (0,1)  |  |


For example: get a other adjacency relation
- `AdjacencyRelation adj = AdjacencyRelation.getAdjacency8(); //8-connectivity`
- `AdjacencyRelation adj = AdjacencyRelation.getCircular(distance); //euclidean circle`
- `AdjacencyRelation adj = AdjacencyRelation.getBox(width, height); // rectangle`
- `AdjacencyRelation adj = AdjacencyRelation.getHorizontal(line); //horizontal line`
- `AdjacencyRelation adj = AdjacencyRelation.getVertical(row); //vertical line`
- `AdjacencyRelation adj= AdjacencyRelation.getCross(width, height); //cross`



An example of mean filter using a 4-connectivity adjacency relation.

```java
import mmlib4j.images.*;
import mmlib4j.images.impl.*;
import mmlib4j.utils.*;
public class ExampleMeanFilter{
  public static void main(String args[]){
   
    AdjacencyRelation adj = AdjacencyRelation.getAdjacency4();
   
    GrayScaleImage img = ImageFactory.createGrayScaleImage(ImageFactory.DEPTH_8BITS, 1024, 768);
    GrayScaleImage imgOut = ImageFactory.createGrayScaleImage(ImageFactory.DEPTH_8BITS, 1024, 768);

    //doing a mean filter
    for(int p=0; p < img.getSize(); p++){
        int sum = 0;
        for(int q: adj.getAdjacencyPixels(img, p)){
           sum += img.getPixel(q);
       }
        imgOut.setPixel(p, sum / adj.getSize());
     }
   
      //alternatively
      for(int x=0; x < img.getWidth(); x++){
          for(int y=0; y < img.getHeight(); y++){
            int sum = 0;
            for(int q: adj.getAdjacencyPixels(img, x, y)){
                sum += img.getPixel(q);
            }
            imgOut.setPixel(x, y, sum / adj.getSize());
         }
      }
      
      //Again, alternatively
      for(int x=0; x < img.getWidth(); x++){
          for(int y=0; y < img.getHeight(); y++){
            int sum = 0;
            for(int i=0; i < adj.getSize(); i++){
               int offsetX = adj.getX(i);
               int offsetY = adj.getY(i);
               sum += img.getPixel(x+offsetX, y+offsetY);
             }
             imgOut.setPixel(x, y, sum / adj.getSize());
         }
      }
  }
}
```