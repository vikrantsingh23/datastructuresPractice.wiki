import java.util.*;

public class TopViewTraversal {

public static List<Integer> topViewTraversal(TreeNode root){
    ArrayList<Integer> arr=new ArrayList<>();
Map<Integer,Integer>  map=new TreeMap<>();

    Queue<Pair>  queue=new LinkedList<>();
queue.add(new Pair(root,0));
while(!queue.isEmpty()){

    Pair  pair=queue.remove();
    int x=pair.x;
    TreeNode node=pair.node;
    if(map.get(x)==null)map.put(x,node.data);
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
        tree.left.left=new TreeNode(3);
        tree.left.right=new TreeNode(6);
        tree.right=new TreeNode(4);
        tree.right.right=new TreeNode(5);



       List<Integer> lists=topViewTraversal(tree);

        System.out.println(lists);
    }

}
