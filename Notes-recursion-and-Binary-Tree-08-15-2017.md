int f(int x)
{
    if (x == 0)
        return 0;
    return 2* f(x-1) + x * x;
}

f(5) = 2 * f(4) + 5 * 5
     = 2 * 2 * f(3) + 4 * 4 + 5 * 5
     = 2 * 2 * 2 * f(2) + 3 * 3 + 4 * 4 + 5 * 5
     
     f(3) = 2 * f(2) + 3 * 3
etc...

Linked Lists

for binary trees 
- the head is called the root.


recursion BST example

public class Nod
{
    private int value;
    private Node left;
    private Node right;
    
    public Node(int value)
    {
        this.value = value;
        left = right = null;
    } 
}

--
public class BST
{
    private Node root;
    
    public BST()
    {
        root = null;
    }
   
    public boolean search(int x)
    {
        search(x, root);
    }
    private boolean search(int x, Node tree)
    {
        if (tree == null)
            return false;   // checks to see if the tree is empty and if the value is in the tree.
        else if(tree.value == x)
            return true;
        else if (tree.value > x)
            return search(x, tree.left);     //if the value is less than search value we search the left tree.
        else 
            return search(x, tree.right);
    }
    public boolean add(int x)
    {
        return add(x, root);
    }

    private boolean add(int x, Node tree)
    {
        if (tree == null)
            tree = new Node(x);   // if empty tree we are passing back a new  Node.
            return true;
        else if(tree.value == x)
            return false;
        else if (tree.value > x)
            return add(x, tree.left);     //if the value is less than search value we search the left tree.
        else 
            return add(x, tree.right);
    }
    
    public void preorder() 
    {
        preordere(root);
    }
    private void preOrder(Node tree)
    {
        if(tree != null)
        {
            System.out.println(tree.value);
            preOrder(tree.left);
            preOrder(tree.right);
        }
    }

    public void inOrder(Node tree)
    {
         exactly the same just change the order of previous lines.
    }
    
    public void postOrder(Node tree)
    {
        exactly the same just change the order of previous lines.
    }
}
--
Deleting Nodes

public class BST
{
    private Node root;

    public BST()
    {
        root = null;
    }
    
    public void remove(int val)
    {
        //Search
        if(root != null)
        {
            Node parent = null; 
            Node delNode = root; 
            boolean found = false;
        while(delNoe != null && !found)
        {
            if(delNode.value == val)
                found = true;
            else
            {
                parent = delNode;
                delNode = delNode.value < val;
                                ? delNode.right;
                                : delNode.left;
            }    
        }

        //if found, delete
        if (found)
        {
             //two children
             if (delNode.left && delNode.right)
             {
                 Node pre = getInOrderPredecessor(delNode);
                 
                 if (pred != null)
                 {
                     int temp = delNode.value;
                     delNode.value = pred.value;
                     pred.value = temp;
                     remove(temp);
                     //delNode = pred;
                 }
             }
             //no children
             if (!delNode.left && !delNode.right)
             {
                 if (parent.left)
                     parent.left = null;
                 else
                     parent.right = null;
             }
             // one child
             else
             {
                 Node child = delNode.left == null ? delNode.right : delNode.left;
                 if (parent.left == delNode)
                    parent.left = child
                 else
                    parent.right = child; 
             }
        }
    }
    
    private Node getInOrderPredecessor(Node tree)
    {
         Node currNode = tree;
         if (curr != null)
         {
              while(curr.right != null)
                  curr = curr.right;
              return curr;
         }
         return null;
    }

--
public static void main(String[] args) {
    BST tree = new BST();
    tree.add(52);
    tree.add(48);
    tree.add(12);

    tree.search(12);
    tree.search(14);




---------------------------

Traversals
----------
Preorder5

inOrder

postOrder