import java.util.ArrayList;

public class LCA {


    public static TreeNode lca(TreeNode root, TreeNode  p,TreeNode q){
        if(root==null || p==root || q==root)
            return root;
      TreeNode left=  lca(root.left,p,q);
     TreeNode right=   lca(root.right,p,q);
        if(left==null)
            return right;
        else  if(right==null)
            return  left;
        else
            return root;

    }



    public static void main(String[] args) {
        TreeNode  tree=new TreeNode(1);
        tree.left=new TreeNode(2);
        tree.left.left=new TreeNode(3);

        tree.right=new TreeNode(4);
        tree.right.right=new TreeNode(5);
        ArrayList<Integer> arr  =new ArrayList<>();

        TreeNode res=lca(tree, tree.left,tree.right);

        System.out.println(res.data);
    }

}
