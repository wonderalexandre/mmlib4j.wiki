Using the `AdjacencyRelation` class to get adjacency relation on pixels.

The adjacency relation data are stored in a deslocation matrix.

For example: get a new four adjacency relation.
- `AdjacencyRelation adj = AdjacencyRelation.getAdjacency4();`

```java
import mmlib4j.images.*;
public class ExampleGetAdjacency{
   
   AdjacencyRelation adj = AdjacencyRelation.getAdjacency4();

   GrayScaleImage img = ImageFactory.createGrayScaleImage(8, 1024, 768);
   GrayScaleImage imgOut = ImageFactory.createGrayScaleImage(8, 1024, 768);
   //doing a media filter
    for(int q=0; q < img.getSize(); q++){
        int soma = 0;
        for(int p: adj.getAdjacencyPixels(img, q)){
           int x = p % img.getWidth();
           int y = p / img.getWidth();
           soma += img.getPixel(x, y);
       }
        imgOut.setPixel(q, soma / adj.getSize());
     }
      //alternatively
      for(int x=0; x < img.getWidth(); x++){
          for(int y=0; y < img.getHeight(); y++){
            int soma = 0;
            for(int p: adj.getAdjacencyPixels(img, x, y)){
                soma += img.getPixel(p);
            }
            imgOut.setPixel(x, y, soma / adj.getSize());
         }
      }
}
```

For example: get a other adjacency relation
- `AdjacencyRelation adj = AdjacencyRelation.getAdjacency8();`
- `AdjacencyRelation adj = AdjacencyRelation.getCircular(distance);`
- `AdjacencyRelation adj = AdjacencyRelation.getBox(width, height);`
- `AdjacencyRelation adj = AdjacencyRelation.getHorizontal(line);`
- `AdjacencyRelation adj = AdjacencyRelation.getVertical(row);`
- `AdjacencyRelation adj= AdjacencyRelation.getCross(width, height);`