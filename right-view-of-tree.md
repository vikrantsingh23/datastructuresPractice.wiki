right view of tree


import java.util.ArrayList;
import java.util.List;

public class RightViewTraversal {

    static  List<Integer>  list=new ArrayList<>();
    public  static void  rightView(TreeNode root,int level){

        if(root==null)
            return;
        if(level==list.size())
            list.add(root.data);

        rightView(root.right,level+1);
        rightView(root.left,level+1);


    }


    public static void main(String[] args) {
        TreeNode  tree=new TreeNode(1);
        tree.left=new TreeNode(2);
        tree.left.left=new TreeNode(3);

        tree.right=new TreeNode(4);
        tree.right.right=new TreeNode(5);



        rightView(tree,0);

        System.out.println(list);
    }



}

