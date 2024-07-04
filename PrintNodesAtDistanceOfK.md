import java.util.*;

public class PrintNodesAtDistanceOfK {


public static ArrayList<Integer> printNodesAtDisOfK(TreeNode node,TreeNode tar,int target ){

    Map<TreeNode,TreeNode> parentPut=new HashMap<>();
    parent_put(node,parentPut);


    Map<TreeNode,Boolean> visited=new HashMap<>();
    Queue<TreeNode> queue=new LinkedList<>();

    queue.offer(tar);
    visited.put(tar,true);
    int cur=0;
    while(!queue.isEmpty()){
        if(cur==target)break;
        cur++;
        int size=queue.size();
        for(int i=0;i<size;i++){
            TreeNode root=queue.poll();
            if(root.left!=null && visited.get(root.left)==null){
queue.offer(root.left);
visited.put(root.left,true);


            }
            if(root.right!=null && visited.get(root.right)==null){
                queue.offer(root.right);
                visited.put(root.
                        right,true);


            }
            if(parentPut.get(root)!=null && visited.get(parentPut.get(root))==null){
                queue.offer(parentPut.get(root));
                visited.put(parentPut.get(root),true);


            }


        }





    }

ArrayList<Integer>  arr=new ArrayList<>();
    while (!queue.isEmpty()){
        arr.add(queue.poll().data);

    }


return arr;


    }

public static  void parent_put(TreeNode node, Map<TreeNode,TreeNode> parentPut){

    Queue<TreeNode> queue=new LinkedList<>();
    queue.offer(node);

    while(!queue.isEmpty()) {
        TreeNode root = queue.poll();
        if (root.left != null) {
            parentPut.put(root.left, root);
            queue.offer(root.left);

        }
        if (root.right != null) {
            queue.offer(root.right);
            parentPut.put(root.right, root);
        }

    }



}







    public static void main(String[] args) {
        TreeNode  tree=new TreeNode(1);
        tree.left=new TreeNode(2);
        tree.left.left=new TreeNode(3);

        tree.right=new TreeNode(4);
        tree.right.right=new TreeNode(5);
        ArrayList<Integer> arr  =new ArrayList<>();

        System.out.println(printNodesAtDisOfK(tree,tree.left,2));
    }








}
