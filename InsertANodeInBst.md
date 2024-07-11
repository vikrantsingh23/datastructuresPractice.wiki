public class InsertANodeInBst {


    public static void main(String[] args) {
        TreeNode  tree=new TreeNode(10);
        tree.left=new TreeNode(5);
        tree.right=new TreeNode(12);
        tree.left.left=new TreeNode(2);
        tree.left.right=new TreeNode(6);
        tree.right.left=new TreeNode(11);
        tree.right.right=new TreeNode(14);


        TreeNode insertNode=insertNode(tree,15);

        System.out.println( insertNode.right.right.right.data);
    }

    private static TreeNode insertNode(TreeNode node, int val) {
        if(node==null)
            return new TreeNode(val);
        TreeNode cur=node;
        while(true){
            if(cur.data<=val) {
                if (cur.right != null)
                    cur = cur.right;
                else {
                    cur.right = new TreeNode(val);
                    break;
                }
            }
            else {
                if (cur.left != null)
                    cur = cur.left;
                else {
                    cur.left = new TreeNode(val);
                    break;
                }
            }


            }
return node;


        }


    }

TC-logn