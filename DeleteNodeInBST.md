import sun.reflect.generics.tree.Tree;

public class DeleteNodeInBST {

    public  static TreeNode deleteNode(TreeNode  node,int val){
if(node==null)
    return null;

if(node.data==val)
  return    helper(node);

TreeNode  dummy=node;
while(node!=null){
if(node.data>val){
    if(node.left!=null && node.left.data==val){
        node.left=helper(node.left);
        break;

    }
    else{

        node=node.left;
    }


}else{
    if(node.right!=null && node.right.data==val){
        node.right=helper(node.right);
        break;

    }
    else{

        node=node.right;
    }



}


}

return dummy;
    }

    private static TreeNode helper(TreeNode node) {
if(node.left==null){

    return node.right;
}
else if(node.right==null)
    return  node.left;
else{
    TreeNode  rightChild=node.right;
    TreeNode lastRight=findLastRight(node.left);
    lastRight.right=rightChild;
    return node.left;


}



    }

    private static TreeNode findLastRight(TreeNode root) {
        if(root.right==null)
            return root;

return findLastRight(root.right);
    }


    public static void main(String[] args) {
        TreeNode  tree=new TreeNode(4);
        tree.left=new TreeNode(2);
        tree.right=new TreeNode(5);
        tree.left.left=new TreeNode(1);
        tree.left.right=new TreeNode(3);

        TreeNode node=deleteNode(tree,2);

        System.out.println(node.left.right.data);
    }



}


TC-logn
sc-none
