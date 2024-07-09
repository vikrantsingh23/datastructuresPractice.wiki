

import java.util.ArrayList;

public class FlattenTree {

public static void flattenTree(TreeNode node){
    TreeNode  cur=node;
    while(cur!=null){

        if(cur.left!=null){

            TreeNode prev=cur.left;
            while(prev.right!=null){
                prev=prev.right;

            }

            prev.right=cur.right;
            cur.right=cur.left;






        }

cur=cur.right;
    }


}

    public static void main(String[] args) {
        TreeNode  tree=new TreeNode(1);
        tree.left=new TreeNode(2);
        tree.left.left=new TreeNode(3);
        tree.left.right=new TreeNode(4);
        tree.right=new TreeNode(5);
        tree.right.right=new TreeNode(6);
        tree.right.right.left=new TreeNode(7);
        ArrayList<Integer> arr  =new ArrayList<>();

       flattenTree(tree);

        System.out.println(tree.right.right.data);
    }

}


TC-o(n)
SC-O(1)
