public class LargestBst {

public  static  int largestBst(TreeNode node){

    return largestBstHelper(node).maxSize;
}

    private static NodeValue largestBstHelper(TreeNode node) {
    if(node==null)
        return new NodeValue(Integer.MAX_VALUE,Integer.MIN_VALUE,0);

    NodeValue left=largestBstHelper(node.left);
    NodeValue right=largestBstHelper(node.right);
    if(left.maxNode<node.data && node.data<right.minNode){

        return new NodeValue(Math.min(node.data, left.minNode),Math.max(node.data, right.maxNode),1+left.maxSize+right.maxSize);

    }
return new NodeValue(Integer.MIN_VALUE,Integer.MAX_VALUE,Math.max(left.maxSize,right.maxSize));
    }

    public static  void main(String args[]){
        TreeNode  tree=new TreeNode(5);
        tree.left=new TreeNode(4);
        tree.left.left=new TreeNode(6);

        tree.right=new TreeNode(7);
        tree.right.right=new TreeNode(9);


     int val=   largestBst(tree);
     System.out.print(val);


    }
}
public class NodeValue {
public int minNode,maxNode,maxSize;

    public NodeValue(int minNode,int maxNode,int maxSize){
        this.minNode=minNode;
        this.maxNode=maxNode;
        this.maxSize=maxSize;




    }
}
tc-on
sc-o1