
Example of application with the shape ultimate atributte opening
 
````java
import java.io.File;
import mmlib4j.filtering.LinearFilters;
import mmlib4j.filtering.residual.ultimateLevelings.UltimateAttributeOpening;
import mmlib4j.gui.WindowImages;
import mmlib4j.images.GrayScaleImage;
import mmlib4j.representation.tree.attribute.Attribute;
import mmlib4j.representation.tree.componentTree.ComponentTree;
import mmlib4j.representation.tree.componentTree.ConnectedFilteringByComponentTree;
import mmlib4j.representation.tree.componentTree.NodeCT;
import mmlib4j.utils.AdjacencyRelation;
import mmlib4j.utils.ImageBuilder;

public class ExampleICIP2015 {

	public static void main(String args[]){
		
		GrayScaleImage img = ImageBuilder.openGrayImage(new File("input.jpg"));
		GrayScaleImage imgMean = LinearFilters.mean(img, AdjacencyRelation.getCircular(3));
		
		ConnectedFilteringByComponentTree maxtree = new ConnectedFilteringByComponentTree(imgMean, AdjacencyRelation.getAdjacency8(), true);
		maxtree.computerAttributeBasedBitQuads();
		
		UltimateAttributeOpening uo = new UltimateAttributeOpening(maxtree);
		uo.computeUAO(img.getSize()/3, Attribute.AREA,  getFiltering(maxtree));
		
		GrayScaleImage imgAssociatedUAO = uo.getAttributeResidues(Attribute.ALTITUDE);
		
		WindowImages.show(img, imgAssociatedUAO, imgAssociatedUAO.randomColor());
		
	}
	
	public static boolean[] getFiltering(ComponentTree maxtree){
		boolean map[] = new boolean[maxtree.getNumNode()];
		for(NodeCT node: maxtree.getListNodes()){
			if(node.getAttributeValue(Attribute.BIT_QUADS_CIRCULARITY) > 0.94  
					&& node.getAttributeValue(Attribute.BIT_QUADS_AREA) > 500)
				map[node.getId()] = true;
		}
		return map;
	}
	
}