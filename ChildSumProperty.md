import java.util.ArrayList;

public class ChildSumProperty {

    public  static  void  childSum(TreeNode root){


        if(root==null)
            return ;

        int child=0;
        if(root.left!=null)
            child+=root.left.data;
        if(root.right!=null)
            child+=root.right.data;
        if(child>=root.data){
          root.data=child;

        }

else {
    if(root.left!=null)root.left.data=root.data;
    if(root.right!=null)root.right.data=root.data;



        }

childSum(root.left);
childSum(root.right);

int tot=0;
if(root.left!=null)tot+=root.left.data;
if(root.right!=null)tot+=root.right.data;

if(root.left!=null || root.right!=null)
    root.data=tot;





    }
    public static void main(String[] args) {
        TreeNode  tree=new TreeNode(40);
        tree.left=new TreeNode(10);
        tree.left.left=new TreeNode(2);
        tree.left.right=new TreeNode(5);
        tree.right=new TreeNode(20);
        tree.right.right=new TreeNode(40);
        tree.right.left=new TreeNode(30);


   childSum(tree);
System.out.println(tree.data);

    }




}
