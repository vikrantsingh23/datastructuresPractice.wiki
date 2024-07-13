public class InorderSucceror {




    public static  void main (String args[]){
        TreeNode  node = new TreeNode(5);
        node.left=new TreeNode(2);
        node.right=new TreeNode(8);
        node.left.left=new TreeNode(1);


        TreeNode  mode=inorderSucc(node,node.left.left);
        System.out.println(mode.data);



    }

    private static TreeNode inorderSucc(TreeNode node, TreeNode p) {
TreeNode successor=null;
        while (node!=null) {
        

            if (p.data >= node.data)
                node = node.right;
            else {
                successor = node;
                node = node.left;

            }
        }

return  successor;
    }
}
