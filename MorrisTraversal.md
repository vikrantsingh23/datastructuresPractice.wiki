import com.sun.source.tree.Tree;

import java.util.ArrayList;

public class MorrisTraversal {

    public static ArrayList<Integer> morrisTraversal(TreeNode node){

        ArrayList<Integer> arr=new ArrayList<>();

        TreeNode cur=node;
        while(cur!=null){
            if(cur.left==null)
            {
                arr.add(cur.data);
                cur=cur.right;


            }
else{
TreeNode  prev=cur.left;
while(prev.right!=null && prev.right!=cur){

    prev=prev.right;
}
if(prev.right==null){
    prev.right=cur;
    cur=cur.left;

}
else
{
    prev.right=null;
    arr.add(cur.data);
    cur=cur.right;




}

            }


        }

return arr;
    }


    public static  void main (String args[]){
        TreeNode  node = new TreeNode(1);
        node.left=new TreeNode(2);
        node.right=new TreeNode(3);
        node.left.left=new TreeNode(4);
        node.left.right=new TreeNode(5);
        node.left.right.right=new TreeNode(6);

      ArrayList<Integer> arr= morrisTraversal(node);

System.out.println(arr);

    }



}
