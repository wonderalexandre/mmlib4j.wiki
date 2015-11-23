Using the `AdjacencyRelation` class to get Adjacency.

The adjacency data are stored in a matrix.

For example: get a new four adjacency matrix.
- `AdjacencyRelation adj = AdjacencyRelation.getAdjacency4();`
- `AdjacencyRelation adj= AdjacencyRelation.getCross(8, 8);`
- `AdjacencyRelation adj = AdjacencyRelation.getKAdjacency();`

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

For example: get a new eight adjacency matrix.
- `AdjacencyRelation adj = AdjacencyRelation.getAdjacency8();`
- `AdjacencyRelation adj = AdjacencyRelation.getCircular(1.5);`
- `AdjacencyRelation adj = AdjacencyRelation.getBox(8, 8);`

For example: get a new line adjacency matrix.
- `AdjacencyRelation adj = AdjacencyRelation.getHorizontal(line);`

For example: get a new row adjacency matrix.
- `AdjacencyRelation adj = AdjacencyRelation.getVertical(row);`