public class LcaBst {

    private static TreeNode lcaBst(TreeNode root, TreeNode p, TreeNode q) {
        if(root==null)
        return null;
int cur=root.data;
        if(p.data>cur && q.data>cur){
            return lcaBst(root.right,p,q);
        }

        if(p.data<cur && q.data<cur){
            return lcaBst(root.left,p,q);
        }
return root;

    }
    public static void main(String[] args) {
        TreeNode  tree=new TreeNode(4);
        tree.left=new TreeNode(2);
        tree.right=new TreeNode(5);
        tree.left.left=new TreeNode(1);
        tree.left.right=new TreeNode(3);

        TreeNode node=lcaBst(tree,tree.left,tree.left.right);

        System.out.println(node.data);
    }


}
