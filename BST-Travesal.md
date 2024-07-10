import java.util.List;

public class BST {
public  static  TreeNode BST(TreeNode node,int val){


    while (node!=null && node.data!=val){

        node=val<node.data?node.left:node.right;

    }


    return node;
}


    public static void main(String[] args) {
        TreeNode  tree=new TreeNode(4);
        tree.left=new TreeNode(2);
        tree.right=new TreeNode(5);
        tree.left.left=new TreeNode(1);
        tree.left.right=new TreeNode(3);

     TreeNode node=BST(tree,2);

        System.out.println(node.left.data);
    }
}
TC= log n
