import java.util.*;

public class BottomviewTraversal {

public static List<Integer> topViewTraversal(TreeNode root){
    ArrayList<Integer> arr=new ArrayList<>();
Map<Integer,Integer>  map=new TreeMap<>();

    Queue<Pair>  queue=new LinkedList<>();
queue.add(new Pair(root,0));
while(!queue.isEmpty()){

    Pair  pair=queue.remove();
    int x=pair.x;
    TreeNode node=pair.node;
  map.put(x,node.data);
if(node.left!=null)
    queue.add(new Pair(node.left,x-1));
if(node.right!=null)
    queue.add(new Pair(node.right,x+1));





}
for(Map.Entry<Integer,Integer> ma:map.entrySet()){

    arr.add(ma.getValue());
}


return arr;


}


    public static void main(String[] args) {
        TreeNode  tree=new TreeNode(1);
        tree.left=new TreeNode(2);
        tree.right=new TreeNode(3);
        tree.left.left=new TreeNode(4);
        tree.left.right=new TreeNode(5);
        tree.right.left=new TreeNode(6);
        tree.right.right=new TreeNode(7);
        tree.left.right.left=new TreeNode(8);
        tree.left.right.right=new TreeNode(9);

       List<Integer> lists=topViewTraversal(tree);

        System.out.println(lists);
    }

}
