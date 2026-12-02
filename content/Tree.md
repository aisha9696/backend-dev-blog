---
notion-id: 2b574546152580fa9572c5d45528a087
Created by: AAisha
Created time: 2025-11-24T21:36
Category:
  - Algorithm
Checkbox: false
---
- [[#Терминология|Терминология]]
	- [[#Пример|Пример]]
- [[#Типы деревьев|Типы деревьев]]
	- [[#Бинарное дерево|Бинарное дерево]]
	- [[#Специализированные и самобалансирующиеся деревья|Специализированные и самобалансирующиеся деревья]]
- [[#Обход по дереву— traverse tree|Обход по дереву— traverse tree]]
	- [[#Pseudocode|Pseudocode]]
- [[#Binary search tree|Binary search tree]]

  

## Терминология

https://media.licdn.com/dms/image/v2/D5612AQH8-Fc-vAU1VA/article-cover_image-shrink_720_1280/article-cover_image-shrink_720_1280/0/1712656768266?e=2147483647&v=beta&t=l9oxDC-bH2r1kDfxK82BJNiuo9HixRx4RJBfo6ay4Jo

  

### Пример

```java
            A
          /   \
        B       C
      /   \       \
     D     E       F
          /
         G
```

  

|Термин|Определение|Пример|
|---|---|---|
|**Корень (Root)**|Это самый верхний узел дерева, который не имеет родителя. От него начинаются все пути вниз.|A|
|**Ребро (Edge)**|Линия/связь между двумя узлами: соединяет родителя и ребёнка и задаёт структуру дерева.|A–B|
|**Сиблинги (Siblings)**|Узлы, которые имеют одного и того же родителя. Они находятся на одном уровне и «братья» между собой.|B и C|
|**Листья (Leaves)**|Узлы, у которых нет детей. Это конечные точки дерева, дальше от них ничего не растёт.|D, F, G|
|**Родитель (Parent)**|Узел, который имеет хотя бы одного ребёнка и находится выше него в дереве.|B — родитель E|
|**Ребёнок (Child)**|Узел, который исходит от родителя и находится ниже него в структуре.|E — ребёнок B|
|**Путь (Path)**|Последовательность узлов, соединённых рёбрами. Это маршрут, по которому можно пройти от одного узла к другому.|A→B→E→G|
|**Длина пути**|Количество рёбер в пути между двумя узлами. Чем больше переходов, тем длиннее путь.|A→B→E→G = 3|
|**Глубина (Depth)**|Расстояние от корня до узла, измеряемое числом рёбер. Показывает, на каком «уровне» узел расположен.|depth(G)=3|
|**Высота (Height)**|Расстояние от узла до самого глубокого листа в его поддереве. Показывает, насколько «глубоко» дерево под этим узлом. Высота листа = 0.|height(A)=3|
|Ancestor (Предки)|Все узлы по пути от узла вверх до корня.|Предки G: A, B, E.|
|Descendant (Потомки)|Все узлы, которые находятся ниже данного узла.|Потомки B: C, D.|
||||

  

## Типы деревьев

### Бинарное дерево

  

Это особый тип деревьев, где каждый узел имеет **не более двух дочерних элементов**: левого и правого. **Great Learning**

![[AI for cybersecurity 3d1745461525809a9f5edb4b22bed534_all.csv]]

- **Полное двоичное дерево (Full Binary Tree)**: У каждого узла либо 0, либо 2 дочерних элемента.

![](photo/image-16.png)

- **Идеальное двоичное дерево (Perfect Binary Tree)**: Все внутренние узлы имеют ровно два дочерних элемента, и все листовые узлы находятся на одном уровне (глубине).

![](photo/image-4.png)

- **Сбалансированное двоичное дерево (Balanced Binary Tree)**: Разница в высоте между левым и правым поддеревьями каждого узла минимальна (как правило, не более 1).

![](photo/image-12.png)

- **Вырожденное (Degenerate/Skewed) двоичное дерево**: Дерево, в котором каждый родительский узел имеет только одного потомка, по сути, функционирует как связанный список.

![](photo/image-9.png)

  

### **Специализированные и самобалансирующиеся деревья**

Эти деревья обычно основаны на двоичном дереве поиска и имеют дополнительные правила для поддержания баланса и эффективности операций:

- **Двоичное дерево поиска (Binary Search Tree, BST)**: Упорядоченное двоичное дерево, где значения в левом поддереве меньше значения родительского узла, а значения в правом поддереве — больше. Это обеспечивает эффективный поиск (в среднем O(log n)).

![](photo/image-11.png)

- **АВЛ-дерево (AVL Tree)**: Самобалансирующееся двоичное дерево поиска, которое гарантирует, что разница высот левого и правого поддеревьев любого узла не превышает единицы. Это обеспечивает операции поиска, вставки и удаления за время O(log n).

![](photo/image-18.png)

- **Красно-черное дерево (Red-Black Tree)**: Еще одно самобалансирующееся двоичное дерево поиска, в котором каждый узел имеет дополнительный атрибут — цвет (красный или черный). Оно менее строго сбалансировано, чем АВЛ-дерево, но обеспечивает более быструю вставку и удаление в худшем случае за O(log n).
- **B-дерево (B-Tree)**: Самобалансирующееся дерево поиска, в котором узел может иметь несколько дочерних элементов (не только два). Оно широко используется в базах данных и файловых системах благодаря своей эффективности при работе с данными на диске.
- **Куча (Heap)**: Специализированное древовидное представление (обычно реализуемое с помощью массива), которое удовлетворяет свойству кучи: в max-heap'е родительский узел всегда больше своих дочерних, а в min-heap'е — меньше.
    
      
    
	![[AI for cybersecurity 3d1745461525809a9f5edb4b22bed534_all.csv]]
    

  

## Обход по дереву— traverse tree

это прохождение по всему дереву

|**Traversal Type**|**Description**|
|---|---|
|**Inorder**|Left → Root → Right|
|**Preorder**|Root → Left → Right|
|**Postorder**|Left → Right → Root|
|**Level-order**|BFS|

![](photo/image-7.png)

> [!info] Tree Traversal Techniques - GeeksforGeeks  
> Your All-in-One Learning Portal: GeeksforGeeks is a comprehensive educational platform that empowers learners across domains-spanning computer science and programming, school education, upskilling, commerce, software tools, competitive exams, and more.  
> https://www.google.com/url?sa=i&url=https%3A%2F%2Fwww.geeksforgeeks.org%2Fdsa%2Ftree-traversals-inorder-preorder-and-postorder%2F&psig=AOvVaw2Rk9UH-0Qh-6wCJYAsvhn3&ust=1764527923123000&source=images&cd=vfe&opi=89978449&ved=0CBUQjRxqFwoTCKClm_KAmJEDFQAAAAAdAAAAABB0  

### Pseudocode

![](photo/screenshot-2025-11-29-23-50-55.png)

  

  

# Binary search tree

  

- Структура данных, которая эффективно выполняет удаление, добавление, обновление и поиск элементов за логарифмическое время.

```java
package kz.algorithm.data_structure.tree;

import java.util.LinkedList;
import java.util.Queue;

public class BST<Key extends Comparable<Key>, Value> {

  private Node root;

  private class Node {

    private Key key;
    private Value value;
    private Node left, right;
    private int count;

    public Node(Key key, Value value) {
      this.key = key;
      this.value = value;
    }
  }
  public void put(Key key, Value val) {
    root = put(root, key, val);
  }

  private Node put(Node x, Key key, Value value) {
      if (x == null) {
          return new Node(key, value);
      }
    int cmp = key.compareTo(x.key);
      if (cmp < 0) {
          x.left = put(x.left, key, value); // assign to left
      } else if (cmp > 0) {
          x.right = put(x.right, key, value); // assign to rigth val
      } else if (cmp == 0) {
          x.value = value;// reset value
      }
    x.count = 1 + size(x.left) + size(x.right);
    return x;
  }

  public int size() {
    return size(root);

  }

  private int size(Node x) {
      if (x == null) {
          return 0;
      }
    return x.count;
  }


  public int rank(Key key) {
    return rank(key, root);
  }

  private int rank(Key key, Node x) {
      if (x == null) {
          return 0;
      }
    int cpm = key.compareTo(x.key);
      if (cpm < 0) {
          return rank(key, x.left);
      } else if (cpm > 0) {
          return 1 + size(x.left) + rank(key, x.right);
      } else if (cpm == 0) {
          return size(x.left);
      }
    return 0;
  }


  public Key floor(Key key) {
    Node x = floor(root, key);
      if (x == null) {
          return null;
      }
    return x.key;

  }

  private Node floor(Node x, Key key) {
      if (x == null) {
          return null;
      }
    int cmp = key.compareTo(x.key);
      if (cmp == 0) {
          return x;
      }
      if (cmp < 0) {
          return floor(x.left, key);
      }
    Node t = floor(x.right, key);
      if (t != null) {
          return t;
      } else {
          return x;
      }
  }

  public Value get(Key key) {

    Node x = root;
    while (x != null) {
      int cmp = key.compareTo(x.key);
        if (cmp < 0) {
            x = x.left;
        } else if (cmp > 0) {
            x = x.right;
        } else {
            return x.value;
        }
    }
    return null;
  }

  public Node getMin(Node x) {
      if (x.left == null) {
          return x;
      } else {
          return getMin(x.left);
      }

  }


  /**
   * delete Min value 1) Go until finding null left link 2) replace with right link 3) update count
   * subtree
   */
  public void delMin() {
    root = deleteMin(root);
  }

  private Node deleteMin(Node x) {
      if (x.left == null) {
          return x.right;
      }
    x.left = deleteMin(x.left);
    x.count = 1 + size(x.left) + size(x.right);
    return x;
  }

  /**
   * Hibbard deletion
   */
  public void delete(Key key) {
    root = delete(root, key);
  }

  private Node delete(Node x, Key key) {
      if (x == null) {
          return null;
      }
    int cmp = key.compareTo(x.key);
      if (cmp < 0) {
          x.left = delete(x.left, key);// search key
      } else if (cmp > 0) {
          x.right = delete(x.right, key);// search key
      } else {
          if (x.right == null) {
              return x.left;// no left child
          }
          if (x.right == null) {
              return x.right;// no right child
          }

          Node t = x;                     //
          x = getMin(root);               // replacing successor
          x.right = deleteMin(t.right);   //
          x.left = t.left;                //
      }
    x.count = size(x.left) + size(x.right) + 1; // update subtree
    return x;
  }


  public Iterable<Key> iterator() {
    return null;
  }

  // inorder traversals

  public Iterable<Key> keys() {
    Queue<Key> q = new LinkedList<>();
    inorder(root, q);
    return q;
  }


  private void inorder(Node x, Queue<Key> q) {
      if (x == null) {
          return;
      }
    inorder(x.left, q);
    q.add(x.key);
    inorder(x.right, q);
  }


}
```

  

|   |   |
|---|---|
|**Left < Root < Right**|All values in the left subtree are < root, and in right subtree are > root|
|**No Duplicates**|Each value appears once (optional rule)|
|**Efficient Search**|Average-case TC: `O(log n)`|
|**Inorder Traversal**|Produces sorted values in ascending order|
|**Min Value**|Leftmost node|
|**Max Value**|Rightmost node|
|**Balanced BST**|Height is `O(log n)`; better performance|
|**Unbalanced BST**|Can degradate to structure of linked list (`O(n) height`)|

Example of Balanced Search Tree and Unbalanced Search Tree:

```
        8               1
       / \               \
      3   10               2
     / \    \               \
    1   6    14              3
       / \   /                \
      4   7 13                 4
                                \
                                 5
```

Check properties of BST (i.e. on balanced tree):

- Left of 8 is 3, right is 10
- Subtree of 3 has 1 (left) and 6 (right)
- Inorder traversal: 1 3 4 6 7 8 10 13 14 → sorted!

## Связанные заметки

- [[Binary Search]] — бинарное дерево поиска (BST)
- [[Graph]] — дерево — частный случай графа
- [[Stack && Queue|Stack & Queue]] — обходы в глубину и по уровням
- [[Hash Map]] — TreeMap и красно-чёрное дерево
