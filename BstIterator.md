import com.sun.source.tree.Tree;

import java.util.Stack;

public class BstIterator {

    private Stack<TreeNode>  stack=new Stack<>();

public  BstIterator(TreeNode node){
    pushAll(node);



}
public boolean hasNext(){
 return !stack.isEmpty();

}
public  int next(){
    TreeNode popTemp=stack.pop();
    pushAll(popTemp.right);
    return  popTemp.data;


}


    private void pushAll(TreeNode node) {

    for(;node!=null;stack.push(node),node=node.left);
    }


    public static  void main (String args[]){
        TreeNode  node = new TreeNode(5);
        node.left=new TreeNode(2);
        node.right=new TreeNode(8);
        node.left.left=new TreeNode(1);


        BstIterator  bst=new BstIterator(node);
        System.out.println(bst.next());



    }
}
Tc-o1
sc-oh