1. import java.util.List;

public class CeilOfTree
{

    public static int ceilOfTr(TreeNode node,int key){


        int ceil=-1;
                while(node!=null){
                    if(node.data==key){
                        ceil=node.data;
                        return ceil;

                    }

                    if(node.data<key){
                        node=node.right;

                    }
                    else{
                        ceil=node.data;
                        node=node.left;

                    }



                }

return ceil;
    }

    public static void main(String[] args) {
        TreeNode  tree=new TreeNode(10);
        tree.left=new TreeNode(5);
        tree.right=new TreeNode(12);
        tree.left.left=new TreeNode(2);
        tree.left.right=new TreeNode(6);
        tree.right.left=new TreeNode(11);
        tree.right.right=new TreeNode(14);


     int ceil=ceilOfTr(tree,13);

        System.out.println(ceil);
    }


}




