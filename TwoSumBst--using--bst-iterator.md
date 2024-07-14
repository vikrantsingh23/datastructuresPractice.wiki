import com.sun.source.tree.Tree;

import java.util.Stack;

public class BstIterator {

    private Stack<TreeNode>  stack=new Stack<>();
boolean reverse=true;
public  BstIterator(TreeNode node,Boolean isReverse){
   reverse=isReverse;
    pushAll(node);



}
public boolean hasNext(){
 return !stack.isEmpty();

}
public  int next(){
    TreeNode popTemp=stack.pop();
   if(!reverse)
    pushAll(popTemp.right);
   else
       pushAll(popTemp.left);
    return  popTemp.data;


}


    private void pushAll(TreeNode node) {
while(node!=null)
{
   stack.push(node);
   if(!reverse)
   node=node.left;
else
    node=node.right;


}
    }



}

public class TwoSumBst {


    public static void main(String args[]){

        TreeNode  node = new TreeNode(5);
        node.left=new TreeNode(4);
        node.right=new TreeNode(8);
        node.right.left=new TreeNode(6);
        node.right.right=new TreeNode(9);
        node.left.left=new TreeNode(2);


        TwoSumBst  tw=new TwoSumBst();
   boolean res=     tw.findTarget(node,10);
System.out.println(res);

    }

    public  boolean findTarget(TreeNode node, int target) {

        BstIterator next=new BstIterator(node,false);
        BstIterator prev=new BstIterator(node,true);
int i= next.next();
int j= prev.next();
        while(i<j){

if(i+j==target)return true;
else if(i+j<target)i= next.next();
else
    j=prev.next();

        }
return false;
    }
}

tc-on
sc -oh*2

