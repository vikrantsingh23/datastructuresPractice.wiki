import java.util.ArrayList;

public class PathExistTraversal {


    public static boolean pathTraversal(TreeNode root,ArrayList<Integer> arr,int val){
   if(root==null)
       return false;

arr.add(root.data);
   if(root.data==val)
       return true;

   if(pathTraversal(root.left,arr,val) || pathTraversal(root.right,arr,val)){
       return  true;

   }

   arr.remove(arr.size()-1);
   return  false;



    }

    public static void main(String[] args) {
        TreeNode  tree=new TreeNode(1);
        tree.left=new TreeNode(2);
        tree.left.left=new TreeNode(3);

        tree.right=new TreeNode(4);
        tree.right.right=new TreeNode(5);
        ArrayList<Integer> arr  =new ArrayList<>();

        boolean res=pathTraversal(tree,arr,5);

        System.out.println(arr);
    }

}
