import java.util.List;

public class NodesInCompleteBinaryTree {




    public static  int nodesInCom(TreeNode node){
        if(node==null)
            return 0;

        int left=leftHeight(node);
        int right=rightHeight(node);

        if(left==right)
            return ((2<<(left)) -1);
        else return nodesInCom(node.left)+nodesInCom(node.right)+1;



    }

    public static  int leftHeight(TreeNode node){
        int count=0;
        while(node.left!=null){
            count++;
            node=node.left;

        }

        return count;


    }
    public static  int rightHeight(TreeNode node){
        int count=0;
        while(node.right!=null){
            count++;
            node=node.right;

        }

        return count;


    }

    public static void main(String[] args) {
        TreeNode tree = new TreeNode(1);
        tree.left = new TreeNode(2);
        tree.right = new TreeNode(3);
        tree.left.left = new TreeNode(4);
        tree.left.right = new TreeNode(5);
        tree.left.left.left = new TreeNode(10);
        tree.left.left.right = new TreeNode(12);


        tree.right.left = new TreeNode(6);
        tree.right.right = new TreeNode(7);
        tree.left.right.left = new TreeNode(8);
        tree.left.right.right = new TreeNode(9);

int count = nodesInCom(tree);

        System.out.println(count);
    }

}



time complexity-(logn)*logn

space complexity-logn