---
notion-id: 28274546152580348a9dcbf38244a8c7
Created by: AAisha
Created time: 2025-10-04T23:05
Category:
  - Algorithm
  - System design
Checkbox: true
Date: 2025-10-04
Files & media:
  - https://www.geeksforgeeks.org/dsa/stack-data-structure/
  - https://www.youtube.com/watch?v=RQN9hItYgvc
---
- [[#Stack|Stack]]
	- [[#Где используется стек|Где используется стек]]
	- [[#Способы реализации стека|Способы реализации стека]]
		- [[#С помощью массива|С помощью массива]]
		- [[#Linked List|Linked List]]
		- [[#🟣 Advantages|🟣 Advantages]]
		- [[#Queue - LinkedList|Queue - LinkedList]]
		- [[#Сравнение|Сравнение]]
	- [[#Монотонный стек|Монотонный стек]]
		- [[#🔍 Практический пример:|🔍 Практический пример:]]
		- [[#🧭 Как понять, что в задаче нужен монотонный стек|🧭 Как понять, что в задаче нужен монотонный стек]]
- [[#Queue|Queue]]
	- [[#📦 Примеры:|📦 Примеры:]]
	- [[#🔄 Deque (Double-Ended Queue)|🔄 Deque (Double-Ended Queue)]]
	- [[#🧠 Где применяется:|🧠 Где применяется:]]
	- [[#ArrayBlockingQueue|ArrayBlockingQueue]]
	- [[#remove()|remove()]]
	- [[#peek()|peek()]]
	- [[#Различие между add() и offer()|Различие между add() и offer()]]
	- [[#🧮 Способы реализации|🧮 Способы реализации]]
		- [[#Array Implementation of Queue|Array Implementation of Queue]]
		- [[#Linked List Implementation|Linked List Implementation]]
		- [[#Queue implemented by Stack|Queue implemented by Stack]]

# Stack

  

Стек (**Stack**) — это **структура данных**, работающая по принципу **LIFO (Last In — First Out)**, то есть:

> последним вошёл — первым вышел.

  

![](photo/image-17.png)

---

🧱 🔹 Основная идея

Представь стопку тарелок 🍽️:

- Ты кладёшь новые тарелки **сверху**.
- И берёшь тоже **верхнюю**.

👉 Это и есть стек — можно добавлять и забирать элементы **только с одной стороны (вершины)**.

  

|Операция|Описание|Пример|
|---|---|---|
|`push(x)`|Поместить элемент `x` на вершину стека|кладём новую тарелку|
|`pop()`|Удалить и вернуть верхний элемент|берём верхнюю тарелку|
|`peek()` или `top()`|Посмотреть, что сверху, **не удаляя**|просто заглядываем|
|`isEmpty()`|Проверить, пуст ли стек|есть ли хоть одна тарелка|

```jsx
import java.util.Stack;

public class Example {
    public static void main(String[] args) {
        Stack<Integer> stack = new Stack<>();

        stack.push(10);
        stack.push(20);
        stack.push(30);

        System.out.println(stack.peek()); // 30
        System.out.println(stack.pop());  // 30
        System.out.println(stack);        // [10, 20]
    }
}
```

### Где используется стек

![](photo/image-19.png)

- 🔁 **Рекурсия** — стек хранит вызовы функций
    
	> Каждый раз, когда функция вызывает саму себя (или другую), **в стек заносится контекст вызова** : значения аргументов, локальные переменные и место, куда нужно вернуться после выполнения.
    
- 🔧 **Отмена действий** (Undo в редакторах)
    
	> В текстовом редакторе или IDE стек используется, чтобы **хранить историю действий**.
	> 
	> - Когда пользователь что-то делает → это **кладётся в стек “undo”**.
	> - Когда жмёт **Ctrl+Z** → программа делает `pop()` — отменяет последнее действие.
	> - Если он хочет вернуть — то помещает это в **“redo” стек**.
    
- 🧮 **Вычисление выражений** (например, постфиксная запись)
    
	> Инфиксная запись (обычная):
	> 
	> ```
	> 3 + 4 * 2
	> ```
	> 
	> Постфиксная запись (обратная польская нотация):
	> 
	> ```
	> 3 4 2 * +
	> ```
	> 
	> Алгоритм:
	> 
	> 1. Читаем по очереди.
	> 2. Если число → кладём в стек.
	> 3. Если оператор → достаём два верхних числа, применяем оператор, результат кладём обратно.
    
- 📚 **Обход [[Tree|дерева]] или [[Graph|графа]]** (DFS)
    
	> DFS (**Depth-First Search**) — обход в **глубину**, где алгоритм использует стек для отслеживания путей возврата.
    
	> Пример (граф):
    
	> A — B — C  
	> | |  
	> D E  
    
	> Алгоритм:
    
	> Кладём начальную вершину A в стек.
    
	> Берём верхний элемент, двигаемся глубже (в D).
    
	> Помещаем D в стек.
    
	> При отсутствии соседей делаем `pop()` и возвращаемся.
    
- 👩‍💻 **Парсинг кода**, проверка скобок `({[]})`
    
	> Когда нужно проверить, правильно ли расставлены скобки:
	> 
	> ```
	> ({[]}) ✅
	> ({[}) ❌
	> ```
    

  

## Способы реализации стека

### С помощью массива

```jsx

/**
 * Every operation gets O(1) time in array representation depends on capacity of array
 */
public class FixedCapacityArrayRepr {

  private String[] array;
  private int N = 0; // capacity
  private int top;

  public FixedCapacityArrayRepr(int capacity) {
    this.N = capacity;
    this.array = new String[capacity];
    top = -1;
  }

  public boolean isEmpty() {
    return N == 0;
  }

  public void push(String item) {
    if (top == N - 1) {
      System.out.println("Stack Overflow");
      return;
    }
    array[++top] = item;
  }

  public String pop() {
    if (top == -1) {
      System.out.println("Stack Underflow");
      return "";
    }
    return array[top--];
  }

  public String peek() {
    if (top == -1) {
      System.out.println("Stack is Empty");
      return null;
    }
    return array[top];
  }

  // check if stack is full
  public boolean isFull() {
    return top == N - 1;
  }
}
```

  

### Linked List

![](photo/image-13.png)

```jsx
public class LinkedListRep {

  /**
   * Every operation get O(n) time in worst case
   **/
  private Node first = null;

  private class Node {

    private Object value;
    private Node next;

    public Node(Object value) {
      this.value = value;
      this.next = null;
    }
  }

  public boolean isEmpty() {
    return first == null;
  }

  public void push(Object val) {
    Node oldfirst = first;
    first = new Node(val);
    first.next = oldfirst;
  }

  public Object pop() {
    Object item = first.value;
    first = first.next;
    return item;
  }

  public Object peek() {
    if (first == null) {
      System.out.println("Stack is Empty");
      return -1;
    }
    return first.value;
  }
}
```

### 🟣 Advantages

- **Dynamic Size — Динамический размер**

> Может увеличиваться или уменьшаться по мере необходимости, без фиксированной ёмкости.

- **Efficient Memory — Эффективное использование памяти**

> Память выделяется только тогда, когда добавляются новые элементы.

- **No Overflow — Нет переполнения**

> Переполнение происходит только если закончилась системная память.

---

- **Easy Operations — Простые операции**

> Операции push и pop — это простые изменения указателей.

---

- **Flexible — Гибкость**

> Не нужно изменять размер, как в массивах.

  

### Queue - LinkedList

```jsx
public class MyStack {

    Queue<Integer> queue = null;

    public MyStack() {
        queue = new LinkedList<>();
    }

    /** Push element x onto stack. */
    public void push(int x) {
        queue.add(x);
    }

    /** Removes the element on top of the stack and returns that element. */
    public int pop() {
        if(empty()) return Integer.MIN_VALUE;
        Queue<Integer> current = new LinkedList<>();
        while (queue.size() != 1){
            current.add(queue.poll());
        }
        int last = queue.poll();
        queue = current;
        return last;
    }

    /** Get the top element. */
    public int top() {
        if(empty()) return Integer.MIN_VALUE;
        Queue<Integer> current = new LinkedList<>();
        int last = 0;
        while (queue.size() != 0){
            last = queue.poll();
            current.add(last);
        }
        queue = current;
        return last;
    }

    /** Returns whether the stack is empty. */
    public boolean empty() {
        return queue.size() == 0;
    }
    
    public static void main(String[] args) {
        MyStack stack = new MyStack();
        stack.push(1);
        stack.push(2);
        stack.push(3);

        stack.pop();
        stack.push(4);
        stack.push(5);
        stack.push(7);
        stack.pop();
        stack.pop();
        System.out.println(stack.top());
    }
}
```

### Сравнение

Отлично 👏 — теперь у нас есть **три конкретные реализации стека**:

1. на **Array**,

2. на **LinkedList** (твой класс `LinkedListRep`),

3. на **Queue** (твой `MyStack`).

Вот подробная сравнительная таблица 👇

|Критерий|**Array Stack**|**LinkedListRep (твоя реализация)**|**MyStack (через Queue)**|
|---|---|---|---|
|⚙️ **Принцип**|Элементы хранятся в массиве (индексы)|Каждый элемент — узел (`Node`) с ссылкой на следующий|Используется очередь FIFO для имитации LIFO|
|🔹 **push()**|Добавляет элемент в конец массива|Создаёт новый `Node`, делает его `first`, ссылается на предыдущий|Добавляет элемент в очередь|
|🔹 **pop()**|Удаляет последний элемент массива|Удаляет `first`, сдвигает ссылку на `next`|Переносит все элементы, кроме последнего, во временную очередь|
|🔹 **peek() / top()**|Возвращает последний элемент массива|Возвращает `first.value`|Пробегает всю очередь, чтобы получить последний|
|🕒 **Сложность push()**|O(1) амортизировано|O(1)|O(1)|
|🕒 **Сложность pop()**|O(1)|O(1)|❌ O(n) — нужно пройти всю очередь|
|🕒 **Сложность peek()**|O(1)|O(1)|❌ O(n) — нужно пройти всю очередь|
|💾 **Использование памяти**|Меньше (только значения)|Больше (узлы + ссылки)|Больше всех (доп. временные очереди)|
|🔁 **Порядок (LIFO)**|Да|Да|Да, но реализуется не напрямую|
|🧠 **Удобство реализации**|Простая|Простая и гибкая|Наиболее сложная|
|📈 **Гибкость (динамичность)**|Размер фиксированный или увеличивается с пересозданием массива|Динамически растёт без ограничений|Динамическая, но с избыточными копиями|
|⚡ **Производительность**|Очень высокая|Высокая|Низкая (из-за O(n) операций)|
|🧩 **Типичные применения**|Быстрые операции, известный размер|Рекурсия, динамические структуры|Учебные задачи, когда можно использовать только Queue API|

---

📘 **Вывод:**

|Если тебе нужно...|То используй...|
|---|---|
|⚡ Максимальную скорость и простоту|**Array**|
|🧠 Гибкость, неограниченный размер, простую структуру|**LinkedListRep**|
|🤓 Продемонстрировать алгоритмическое мышление (LeetCode, интервью)|**MyStack (через Queue)**|

---

## Монотонный стек

  

**Монотонный стек** — это особый вид структуры данных _стек_, в котором элементы хранятся в **строго упорядоченном виде**:

- либо **по возрастанию (increasing stack)**,
- либо **по убыванию (decreasing stack)**.

Главная идея — **сохранять этот порядок** при всех операциях добавления (`push`) и удаления (`pop`) элементов.

Благодаря этому свойству монотонный стек особенно эффективен для решения задач, связанных с **поиском следующего большего или меньшего элемента**, **оптимизацией диапазонов**, **обработкой массивов** и **анализом последовательностей** — всё с **эффективностью O(n)**.

### 🔍 Практический пример:

Допустим, у нас есть массив чисел, и мы хотим найти для каждого элемента **следующий больший элемент справа**.

Стандартный подход требует двойного цикла (O(n²)),

однако с помощью **монотонного стека** мы можем решить эту задачу за **O(n)**:

- В стеке мы поддерживаем элементы **в порядке убывания**,
- При добавлении нового элемента удаляем из стека все элементы меньше текущего,
- Это гарантирует, что стек всегда останется «монотонно убывающим».

  

![](photo/image-14.png)

### 🧭 Как понять, что в задаче нужен **монотонный стек**

Монотонный стек полезен не во всех задачах — но есть типичные **признаки**, по которым можно догадаться, что он подойдёт.

|🔑 Признак|💬 Объяснение|
|---|---|
|**1. Поиск ближайшего большего или меньшего элемента**|Монотонный стек часто используют, когда нужно найти **ближайший больший/меньший элемент** — слева или справа от каждого элемента массива. Например: _для каждого элемента массива найти ближайший больший справа_.|
|**2. Наличие монотонного свойства**|“Монотонный” означает, что элементы в стеке хранятся **в упорядоченном виде** — либо по возрастанию, либо по убыванию. Это помогает быстро определять, когда элемент теряет актуальность.|
|**3. Типы монотонных стеков**|▶️ **Increasing Stack (возрастающий)** — элементы в неубывающем порядке (снизу вверх). Используется, когда ищем **ближайший меньший справа**.▶️ **Decreasing Stack (убывающий)** — элементы в невозрастающем порядке. Используется, когда ищем **ближайший больший справа**.|
|**4. Удаление элементов по условию**|В таких задачах часто нужно **удалять элементы из стека**, когда они больше/меньше текущего — потому что они больше не могут быть «ближайшими». Это и есть «монотонное поведение».|
|**5. Поиск ближайших соседей (Immediate Neighbours)**|Если в условии нужно для каждого элемента найти ближайшего соседа слева/справа (например, «следующий больший элемент» или «следующий меньший элемент»), — это почти всегда задача для монотонного стека.|
|**6. Смена типа монотонности**|Иногда в задаче порядок может меняться (например, сначала растём, потом спадаем) — тогда можно использовать **два разных стека**: возрастающий и убывающий.|
|**7. Типичные применения**|🔹 Next Greater / Smaller Element 🔹 Максимальная площадь под гистограммой🔹 Stock Span Problem🔹 Trapping Rain Water🔹 Преобразование выражений (infix → postfix)🔹 Анализ температур, зданий и пр.|
|**8. Требование линейной сложности (O(n))**|Если в задаче явно указано, что решение должно быть **O(n)**, и при этом нужно работать с соседними элементами или диапазонами — почти наверняка решение через монотонный стек.|

---

📘 **Кратко:**

> Если ты видишь задачу про «следующий больший/меньший элемент»,
> 
> или про _«ближайших соседей»_,или требуется _оптимизация до O(n)_,
> 
> — значит, **монотонный стек** — почти точно правильный инструмент.

  

```jsx
import java.util.Stack;

public class NextGreaterElement {

    // prints element and NGE pair for all elements of arr[] of size n
    static void printNGE(int arr[], int n) {
        Stack<Integer> s = new Stack<>();

        // push the first element to stack
        s.push(arr[0]);

        // iterate for rest of the elements
        for (int i = 1; i < n; i++) {

            if (s.empty()) {
                s.push(arr[i]);
                continue;
            }

            // if stack is not empty, then pop an element from stack.
            // If the popped element is smaller than next, then
            // a) print the pair
            // b) keep popping while elements are smaller and stack is not empty
            while (!s.empty() && s.peek() < arr[i]) {
                System.out.println(s.peek() + " --> " + arr[i]);
                s.pop();
            }

            // push next to stack so that we can find next greater for it
            s.push(arr[i]);
        }

        // After iterating over the loop, the remaining elements in stack
        // do not have the next greater element, so print -1 for them
        while (!s.empty()) {
            System.out.println(s.peek() + " --> " + -1);
            s.pop();
        }
    }

    // Driver code
    public static void main(String[] args) {
        int arr[] = { 11, 13, 21, 3 };
        int n = arr.length;
        printNGE(arr, n);
    }
}
```

# Queue

- **Принцип:** FIFO — _First In, First Out_
    
	Первый вошёл → первый вышел
    
- **Операции:**
	- `enqueue(x)` — добавить элемент в **конец**
	- `dequeue()` — удалить элемент из **начала**

---

### 📦 Примеры:

- **Реальный мир:** очередь в ресторане — люди входят с конца и выходят спереди.
- **В программировании:** очередь заданий на принтер, обработка запросов, поток данных и т.д

---

### 🔄 Deque (Double-Ended Queue)

- Можно добавлять и удалять **с обоих концов**
- Используется, например, в задачах со скользящим окном или в BFS для оптимизации

---

### 🧠 Где применяется:

- **BFS (Breadth-First Search)** — обход графа или дерева по уровням
- Планирование задач, очереди сообщений, буферы потоков и т.д.

  

  

```jsx
// Declaration: Java supports multiple implementations, but we will using
// the Queue interface with the LinkedList implementation. Specify the data type
Queue<Integer> queue = new LinkedList<>();

// If you want to initialize it with some initial values:
Queue<Integer> queue = new LinkedList<>(Arrays.asList(1, 2, 3));

// Enqueueing/adding elements:
queue.offer(4);
queue.offer(5);

// Dequeuing/removing elements:
queue.poll(); // 1
queue.poll(); // 2

// Check if empty
queue.isEmpty(); // false

// Check element at front of queue (next element to be removed)
queue.peek(); // 3

// Get size
queue.size(); // 3
```

---

### **ArrayBlockingQueue**

```java
Queue<Person> people = new ArrayBlockingQueue<Person>(10);
```

Если мы указали размер 10, то мы уже не сможем его расширить

### remove()

удалит эл-т в главе списка

```java
people.remove();
```

### peek()

показывает первый эл-т в очереди

```java
System.out.println(people.peek());
```

---

|   |   |   |
|---|---|---|
||Throws exception|_Returns special value_|
|**Insert**|`[add(e)](https://docs.oracle.com/javase/7/docs/api/java/util/Queue.html#add\(E\))`|`[offer(e)](https://docs.oracle.com/javase/7/docs/api/java/util/Queue.html#offer\(E\))`|
|**Remove**|`[remove()](https://docs.oracle.com/javase/7/docs/api/java/util/Queue.html#remove\(\))`|`[poll()](https://docs.oracle.com/javase/7/docs/api/java/util/Queue.html#poll\(\))`|
|**Examine**|`[element()](https://docs.oracle.com/javase/7/docs/api/java/util/Queue.html#element\(\))`|`[peek()](https://docs.oracle.com/javase/7/docs/api/java/util/Queue.html#peek\(\))`|

эти две группы выполняют один и тот же функционал

единственное отличие в том, что первая группа в случае ошибки выбрасывает исключения

а вторые возвращают специальные значения

### Различие между add() и offer()

```java
Queue<Person> people = new ArrayBlockingQueue<>(3);

people.add(person3);
people.add(person2);
people.add(person4);
people.add(person1);
```

**Вывод**

```java
Exception in thread "main" java.lang.IllegalStateException: Queue full
	at java.base/java.util.AbstractQueue.add(AbstractQueue.java:98)
	at java.base/java.util.concurrent.ArrayBlockingQueue.add(ArrayBlockingQueue.java:326)
	at lesson.Test.main(Test.java:19)
```

---

```java
Queue<Person> people = new ArrayBlockingQueue<>(3);

System.out.println(people.offer(person3));//true
System.out.println(people.offer(person2));//true
System.out.println(people.offer(person4));//true
System.out.println(people.offer(person1));//false
```

  

## 🧮 Способы реализации

### **Array Implementation of Queue**

![](photo/image-10.png)

```jsx
public class ArrayRep {

  int front, rear, size;
  int capacity;
  int array[];

  public ArrayRep(int capacity) {
    this.capacity = capacity;
    this.front = this.size = 0;
    this.rear = this.capacity - 1;
    array = new int[capacity];
  }

  boolean isFull() {
    return this.capacity == this.size;
  }

  boolean isEmpty() {
    return this.size == 0;
  }

  void enqueue(int value) {
    if (isFull()) {
      return;
    }
    this.rear = (this.rear + 1) % capacity;
    this.array[this.rear] = value;
    this.size = this.size + 1;
    System.out.println(value + "enqueued");
  }

  int dequeue() {
    if (isEmpty()) {
      return Integer.MIN_VALUE;
    }
    int item = this.array[this.front];
    this.front = (this.front + 1) % capacity;
    this.size = this.size - 1;
    return item;
  }
}
```

Links

1. https://www.geeksforgeeks.org/dsa/array-implementation-of-queue-simple/
2. https://www.geeksforgeeks.org/dsa/introduction-to-circular-queue/

|**Operations**|**Complexity**|
|---|---|
|Enqueue (insertion)|O(1)|
|**Deque (deletion)**|**O(1)**|
|Front (Get front)|O(1)|
|Rear (Get Rear)|O(1)|
|IsFull (Check queue is full or not)|O(1)|
|IsEmpty (Check queue is empty or not)|O(1)|

### Linked List Implementation

  

![](photo/image-3.png)

```jsx
package kz.algorithm.data_structure.queue;

public class LinkedListRep {

  private Node first = null;
  private Node last = null;

  public class Node {
    private Object value;
    private Node next;

    public Node(Object value) {
      this.value = value;
      this.next = null;
    }
  }

  public boolean isEmpty() {
    return first == null;
  }

  /**
   * The dequeue operation removes an element from the front of the queue.
   *
   * If the queue is empty (front == null), return underflow (queue is empty).
   * Otherwise, store the current front node in a temporary pointer.
   * Move the front pointer to the next node (front = front.next).
   * If the front becomes null, also set rear = null (queue becomes empty).
   * */
  public Object dequeue() {
    Object item = first.value;
    first = first.next;
    if (isEmpty()) {
      last = null;
    }
    return item;
  }
  /**
   * A new node is created with the given value.
   * If the queue is empty (front == null and rear == null), both front and rear are set to this new node.
   * Otherwise, the current rear’s next pointer is set to the new node.
   * The rear pointer is updated to point to the new node.
   * */

  public void enqueue(Object new_val) {
    Node last = new Node(new_val);
    Node old_last = last;

    last.next = null;
    if (isEmpty()) {
      first = last;
    } else {
      old_last.next = last;
    }
  }

  public void toIterate() {

    Node nodes = this.first;
    while (nodes != null) {
      System.out.println(nodes.value + "\t");
      nodes = nodes.next;
    }
  }

  public static void main(String[] args) {
    LinkedListRep queue = new LinkedListRep();
    queue.enqueue(1);
    queue.enqueue(2);
    queue.enqueue(3);
    queue.dequeue();
    queue.toIterate();
  }
}
```

  

https://www.geeksforgeeks.org/dsa/queue-linked-list-implementation/

### Queue implemented by Stack

  

```jsx
package kz.algorithm.data_structure.queue;

import kz.algorithm.data_structure.stack.MyStack;

import javax.swing.*;

import java.util.Deque;
import java.util.LinkedList;
import java.util.List;
import java.util.Map;
import java.util.Queue;
import java.util.Set;
import java.util.Stack;

public class MyQueue {
    Stack<Integer> stack ;
    Integer size;
    /** Initialize your data structure here. */
    public MyQueue(Integer size) {
        stack = new Stack<>();
    }

   List<Integer> numbers = List.of(8,6,7,8);

    /** Push element x to the back of queue. */
    public void push(int x) {
        stack.push(x);
    }

    /** Removes the element from in front of queue and returns that element. */
    public int pop() {
        if(empty()) return Integer.MIN_VALUE;
        Integer first = stack.firstElement();
        stack.remove(first);
        return first;
    }

    /** Get the front element. */
    public int peek() {
        if(empty()){
            return Integer.MIN_VALUE;
        }
        return stack.firstElement();
    }

    /** Returns whether the queue is empty. */
    public boolean empty() {
        return stack.size() == 0;
    }

    public static void main(String[] args) {
      
    }
}
```

## Связанные заметки

- [[Graph]] — обход графа (DFS/BFS)
- [[Tree]] — обход дерева в глубину и по уровням
