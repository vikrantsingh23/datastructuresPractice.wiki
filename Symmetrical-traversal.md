import java.util.List;

public class SymmetricalTree {



    public static  boolean  checkSym(TreeNode root){

        if(root==null)
            return true;
        else{
           return checkIsSym(root.left,root.right);





        }



    }
    public static  boolean checkIsSym(TreeNode left,TreeNode right){

        if(left==null ||  right==null)
            return left==right;


        if(left.data!=right.data)
            return false;


        return checkIsSym(left.left,right.right) &&
                checkIsSym(left.right,right.left);




    }
    public static void main(String[] args) {
        TreeNode  tree=new TreeNode(1);
        tree.left=new TreeNode(2);
        tree.left.left=new TreeNode(3);

        tree.right=new TreeNode(2);
        tree.right.right=new TreeNode(3);






      boolean res=checkSym(tree);

        System.out.println(res);
    }

}
