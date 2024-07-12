public class BstFromPreOrder {

    private static TreeNode buildTree(int[] arr, int maxValue, int[] ints) {
        if(ints[0]==arr.length ||  arr[ints[0]]>maxValue)
            return null;
        TreeNode  node=new TreeNode(arr[ints[0]++]);
      node.left=  buildTree(arr, node.data, ints);
      node.right=buildTree(arr,maxValue,ints);
      return  node;

    }

    public  static  void main(String ars[]){

    int arr[]={8,5,1,7,10,12};

    TreeNode node =buildTree(arr,Integer.MAX_VALUE,new int []{0});
System.out.println(node.left.data);
}



}
public class BstFromPreOrder {

    private static TreeNode buildTree(int[] arr, int maxValue, int[] ints) {
        if(ints[0]==arr.length ||  arr[ints[0]]>maxValue)
            return null;
        TreeNode  node=new TreeNode(arr[ints[0]++]);
      node.left=  buildTree(arr, node.data, ints);
      node.right=buildTree(arr,maxValue,ints);
      return  node;

    }

    public  static  void main(String ars[]){

    int arr[]={8,5,1,7,10,12};

    TreeNode node =buildTree(arr,Integer.MAX_VALUE,new int []{0});
System.out.println(node.left.data);
}



}
tc-on
sc- o1
