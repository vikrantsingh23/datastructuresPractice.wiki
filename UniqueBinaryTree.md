import com.sun.source.tree.Tree;

import java.util.HashMap;
import java.util.Map;

public class UniqueBinaryTree {
public static TreeNode buildTree(int  []preorder,int [] inorder){
Map<Integer,Integer> mapPut=new HashMap<>();
for(int i=0;i<inorder.length;i++){
    mapPut.put(inorder[i],i);

}
return buildTreeNode(preorder,0,preorder.length-1,inorder,0,inorder.length-1,mapPut);


}
public  static TreeNode buildTreeNode(int[] preorder,int startPre,int lastPre,int [] inorder,int startIn,int lastIn,Map<Integer,Integer> mapPut){

    if(startPre>lastPre || startIn>lastIn) return null;
TreeNode  root=new TreeNode(preorder[startPre]);

 int inRoot=mapPut.get(root.data);
 int numsLeft=inRoot-startIn;
    root.left=buildTreeNode(preorder,startPre+1,startPre+numsLeft,inorder,startIn,inRoot-1,mapPut);
  root.right=buildTreeNode(preorder,startPre+numsLeft+1,lastPre,inorder,inRoot+1,lastIn,mapPut);

  return root;
}

    public static  void  main(String args[])
    {

int inorder[]={40,20,50,10,60,30};

int preorder[]={10,20,40,50,30,60};

 TreeNode root= buildTree(preorder,inorder);
System.out.print(root.data);

    }
}
