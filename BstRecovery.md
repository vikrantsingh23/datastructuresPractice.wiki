import sun.reflect.generics.tree.Tree;

public class BstRecovery {

private static TreeNode prev;
private static  TreeNode first;
private  static  TreeNode mid;
private  static  TreeNode last;

public  static void bstRec(TreeNode  node){
  first=mid=last=null;
  prev=new TreeNode(Integer.MIN_VALUE);
  inorder(node);

if(first!=null && last!=null){
    int  swap;
    swap=first.data;
    first.data=last.data;
    last.data=swap;

}
else if(first!=null  && mid!=null){
int swap;
swap=first.data;
first.data=mid.data;
mid.data=swap;

}



}

    private static void inorder(TreeNode node) {
         
     if(node==null)
         return ;
     inorder(node.left);
     if(prev!=null && node.data<prev.data){
         if(first==null)
         {

             first=prev;
             mid=node;

         }
         else
             last=node;


     }


prev=node;
     inorder(node.right);


    }

    public static void main(String[] args) {
        TreeNode  tree=new TreeNode(3);
        tree.left=new TreeNode(1);
        tree.right=new TreeNode(4);
        tree.right.left=new TreeNode(2);

  bstRec(tree);

        System.out.println(tree.data);
    }
}
tc-on
sc-o1