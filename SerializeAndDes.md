import com.sun.source.tree.Tree;

import java.util.LinkedList;
import java.util.Queue;

public class SerializeAndDes {

    public static  String serializeTree(TreeNode root){

        if(root==null)
            return "";

        Queue<TreeNode>  queue=new LinkedList<>();
        queue.offer(root);
StringBuilder  str=new StringBuilder();
        while(!queue.isEmpty())
        {

            TreeNode  node=queue.poll();
            if(node==null)
            {
                str.append("n ");
                continue;


            }

            str.append(node.data+" ");
            queue.offer(node.left);
            queue.offer(node.right);


        }
return str.toString();


    }


public  static TreeNode deserialize(String  str){
if(str==null)
    return null;

String [] arr=str.split(" ");


Queue<TreeNode> queue=new LinkedList<>();
TreeNode  node=new TreeNode(Integer.parseInt(arr[0]));
queue.offer(node);

for(int i=1;i<arr.length;i++){

    TreeNode  root=queue.poll();
    if(!arr[i].equals("n")){
        TreeNode left=new TreeNode(Integer.parseInt(arr[i]));
root.left=left;
queue.offer(left);

    }
    if(!arr[++i].equals("n")){
        TreeNode right=new TreeNode(Integer.parseInt(arr[i]));
        root.right=right;
        queue.offer(right);

    }



}
return node;


}

    public static  void main (String args[]){
        TreeNode  node = new TreeNode(1);
        node.left=new TreeNode(2);
        node.right=new TreeNode(3);
        node.left.left=new TreeNode(4);


        String  serialize=serializeTree(node);
        System.out.println(serialize);

        TreeNode  root=deserialize(serialize);
        System.out.println(root.left.data);


    }

}
