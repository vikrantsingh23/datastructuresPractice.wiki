import sun.reflect.generics.tree.Tree;

public class ValidBst {
public  static   boolean  validBst(TreeNode root){

    return isValidBst(root,Long.MIN_VALUE,Long.MAX_VALUE);

}

    private static boolean isValidBst(TreeNode root, long minValue, long maxValue) {
    if(root==null)
        return true;
    if(root.data>=maxValue || root.data<=minValue)
        return false;
    return isValidBst(root.left,minValue,root.data) && isValidBst(root.right,root.data,maxValue);
    }


    public static void main(String[] args) {
        TreeNode  tree=new TreeNode(4);
        tree.left=new TreeNode(2);
        tree.right=new TreeNode(5);
        tree.left.left=new TreeNode(1);
        tree.left.right=new TreeNode(3);

        boolean node=validBst(tree);

        System.out.println(node);
    }
}
tc-on
sc-o1