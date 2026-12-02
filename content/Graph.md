---
notion-id: 2ca74546152580b1a6e2c8a19e0054fe
Created by: AAisha
Created time: 2025-12-15T15:39
Category:
  - Algorithm
Checkbox: false
---
- [[#Свойства|Свойства]]
- [[#Типы ввода задач|Типы ввода задач]]
	- [[#1) Array of edges|1) Array of edges]]
	- [[#2) Adjacency Matrix|2) Adjacency Matrix]]
	- [[#3) Adjacency List — список смежностей|3) Adjacency List — список смежностей]]
	- [[#4) Edge list|4) Edge list]]
- [[#Найти цикл в графе|Найти цикл в графе]]
- [[#Алгоритмы по поиску в графе|Алгоритмы по поиску в графе]]
- [[#DFS - depth first search - поиск в глубину|DFS - depth first search - поиск в глубину]]
- [[#Breadth first search - поиск ширину|Breadth first search - поиск ширину]]
- [[#Алгоритмы кратчайшей пути|Алгоритмы кратчайшей пути]]
	- [[#Djeikstra|Djeikstra]]
	- [[#Bellman Ford|Bellman Ford]]
	- [[#Finding path|Finding path]]
	- [[#Поиск кратчайшего пути в бинарной матрице с помощью BFS|Поиск кратчайшего пути в бинарной матрице с помощью BFS]]
- [[#Topologocal sort|Topologocal sort]]
- [[#Компонент сильной связанности|Компонент сильной связанности]]
	- [[#Kosaraju’s algorithm|Kosaraju’s algorithm]]
	- [[#Tarjan|Tarjan]]

## Свойства

|   |   |   |   |
|---|---|---|---|
|**Directed**|Directed / Undirected|Edges have direction (`→`) or not (`—`).||
|**Weighted**|Weighted / Unweighted|Edges have weights (e.g. distance, cost) or not||
|**Cyclic**|Cyclic / Acyclic|Cyclic graphs have at least one cycle (loop); acyclic do not||
|**Connected**|Connected / Disconnected|All nodes reachable from any node (only applies to **undirected graphs**)||
|**Components**|One / Many components|A "component" is a connected subgraph||
|**Dense**|Dense / Sparse|Dense graphs have many edges (`~n²`), sparse have few edges (`~n`).||
|**Tree**|Yes / No|A **connected**, **acyclic**, **undirected graph**||
|**Bipartite**|Yes / No|Vertices can be split into 2 sets with no edges within same set||
|**In-degree**|Number of incoming edges to a vertex|`in-degree(C) = 2` (from A, B)||
|**Out-degree**|Number of outgoing edges from a vertex|`out-degree(A) = 2` (to B, C)||
|Complete graph|A graph where an edge exists wherever one can possibly exist.|||
|Sourse node|это **вершина ориентированного графа, у которой нет входящих ребер, то есть ее входящая степень равна 0**.|||
|Sink node|это **узел (вершина) ориентированного графа, в который входят ребра, но из которого не выходит ни одного ребра (степень исхода равна 0)**|||

## Типы ввода задач

### 1) Array of edges

это когда ввод виде [a,b ] - где a соеденен с b

![](photo/image-2.png)

и массив выглядит

`edges = [[0, 1], [1, 2], [2, 0], [2, 3]]`.

### 2) Adjacency Matrix

- SC(O(n^2))
- если не плотный Sparse — то рекомендуется использовать ее
- реализация

```java
   0 1 2
0 [0 1 0]
1 [1 0 1]
2 [0 1 0]

public class GraphAdjMatrix {

    private int[][] matrix;
    private int vertices;

    public GraphAdjMatrix(int vertices) {
        this.vertices = vertices;
        matrix = new int[vertices][vertices];
    }

    // add edge
    public void addEdge(int source, int destination) {
        matrix[source][destination] = 1;
        matrix[destination][source] = 1; // remove this line for directed graph
    }

    // print matrix
    public void printGraph() {
        for (int i = 0; i < vertices; i++) {
            for (int j = 0; j < vertices; j++) {
                System.out.print(matrix[i][j] + " ");
            }
            System.out.println();
        }
    }

    public static void main(String[] args) {

        GraphAdjMatrix graph = new GraphAdjMatrix(3);

        graph.addEdge(0,1);
        graph.addEdge(1,2);

        graph.printGraph();
    }
}
```

  

- из матрицы связей в список смежностей

```java
  public List<List<Integer>> buildGraphFromMatrix(int[][] connections) {
    List<List<Integer>> graph = new ArrayList<>();
    for (int i = 0; i < connections.length; i++) {
      graph.add(new ArrayList<>());
    }
    for (int i = 0; i < connections.length; i++) {
      for (int j = i + 1; j < connections[i].length; j++) {
        if (connections[i][j] == 1) {
          graph.get(i).add(j);
          graph.get(j).add(i);
        }
      }
    }

    return graph;
  }
```

  

### 3) Adjacency List — список смежностей

- SC(O(e+v))
- если граф плотный (Dense )рекомендуется использовать ее
- реализация
- ниже в примере описание графа который превращается из массива связи в список смежностей

```java
 Map<Integer, List<Integer>> graph = new HashMap<>(); // adjacency list  as map
  boolean[] seen;
  //

  // graph from an array of edges: edges = [[0, 1], [1, 2], [2, 0], [2, 3]]
  // типа тут 0 связан с 1 
  // 1 с 2 итд 
  public Map<Integer, List<Integer>> buildGraph(int[][] edges) {
    Map<Integer, List<Integer>> graph = new HashMap<>();
    for (int[] edge : edges) {
      int a = edge[0];
      int b = edge[1];
      if (!graph.containsKey(a)) {
        graph.put(a, new ArrayList<>());
      }
      graph.get(a).add(b);
    }

    return graph;
  }

  // adjacency list -- graph = [[1], [2], [0, 3], []]
  public List<List<Integer>> buildGraphList(int[][] edges) {
    if (edges.length == 0) {
      return new ArrayList<>();
    }
    List<List<Integer>> graph = new ArrayList<>();
    for (int i = 0; i < edges.length; i++) {
      graph.add(new ArrayList<>());
    }
    for (int[] edge : edges) {
      int a = edge[0];
      int b = edge[1];
      graph.get(a).add(b);
    }
    return graph;
  }
```

### 4) Edge list

```java
import java.util.ArrayList;
import java.util.List;

public class EdgeListGraph {

    static class Edge {
        int from;
        int to;
        int weight;

        Edge(int from, int to, int weight) {
            this.from = from;
            this.to = to;
            this.weight = weight;
        }
    }

    List<Edge> edges = new ArrayList<>();

    public void addEdge(int from, int to, int weight) {
        edges.add(new Edge(from, to, weight));
    }

    public void printGraph() {
        for (Edge e : edges) {
            System.out.println(e.from + " -> " + e.to + " weight: " + e.weight);
        }
    }

    public static void main(String[] args) {

        EdgeListGraph graph = new EdgeListGraph();

        graph.addEdge(0,1,5);
        graph.addEdge(0,2,2);
        graph.addEdge(1,3,4);
        graph.addEdge(2,3,1);

        graph.printGraph();
    }
}
```

  

## Найти цикл в графе

**Cycle Detection in Directed Graphs**

|**Algorithm**|**Approach**|**Notes**|
|---|---|---|
|**DFS + Recursion Stack**|Use DFS and track visited nodes in the call stack|Most commonly used, simple and effective|
|**Kahn’s Algorithm**|Topological Sort with in-degrees|If not all nodes processed → cycle exists|
|**Tarjan’s SCC Algorithm**|Find strongly connected components|Detects cycles in components|

## Алгоритмы по поиску в графе

|**Feature**|**DFS (Depth-First Search)**|**BFS (Breadth-First Search)**||
|---|---|---|---|
|**Traversal Style**|Goes deep before backtracking|Explores level by level||
|**Data Structure**|Stack (recursive or explicit)|Queue||
|**Path Discovery**|May not find shortest path|Always finds shortest path (unweighted)||
|**Time Complexity**|O(V + E)|O(V + E)||
|**Useful For**|Topological sort, maze solving|Shortest path, level-order traversal||
|**Order of Visit**|Deepest unexplored node next|Closest unexplored node next||
|**Cycle Detection**|Yes (with visited set)|Yes (with visited set)||
|**Recursive Version**|Common and easy to implement|Typically iterative with queue||

## DFS - depth first search - поиск в глубину

```java
 public void dfsTraversal(List<List<Integer>> graph, int step, boolean[] visited) {
    visited[step] = true;
    System.out.println(step);
    List<Integer> list = graph.get(step);
    for (Integer i : list) {
      if (!visited[i]) {
        dfsTraversal(graph, i, visited);
      }
    }
  }
  
   // 2D traverse
  int m;
  int n;
  int[][] directions = new int[][]{{0, 1}, {1, 0}, {0, -1}, {-1, 0}};
  boolean[][] visited;

  public boolean valid(int row, int col, char[][] grid) {
    return 0 <= row && row < m && 0 <= col && col < n && grid[row][col] == '1';
  }

  public void dfs(int row, int col, char[][] grid) {
    for (int[] direction : directions) {
      int nextRow = row + direction[0], nextCol = col + direction[1];

      if (valid(nextRow, nextCol, grid) && !visited[nextRow][nextCol]) {
        visited[nextRow][nextCol] = true;
        dfs(nextRow, nextCol, grid);
      }
    }
  }
```

## Breadth first search - поиск ширину

```java
public void bsf(List<List<Integer>> graph, int c) {
    Queue<Integer> queue = new LinkedList<>();
    boolean[] visited = new boolean[graph.size()];
    queue.offer(c);
    visited[c] = true;
    while (!queue.isEmpty()) {
      int cur = queue.poll();
      System.out.println(cur);
      visited[cur] = true;
      for (int neighbor : graph.get(cur)) {
        if (!visited[neighbor]) {
          queue.offer(neighbor);
          visited[neighbor] = true;
        }
      }
    }
  }
```

  

## Алгоритмы кратчайшей пути

Note: DFS explores deep, so it doesn’t guarantee the shortest path

|**Algorithm**|**Type**|**Negative Weights**|**Main idea**|**Time Complexity**|**Space Complexity**|**Notes**|
|---|---|---|---|---|---|---|
|BFS|From Source to All other vertices in Unweighted Graph|N/A||`O(V+E)`|`O(V)`|Only works for unweighted graphs|
|Bellman-Ford|From Source to All other Vertices in Weighted Graph|✅|Repeat V-1 times: iterate over list of edges and do relaxation|`O(V * E)`|`O(V)`|Can detect negative cycles|
|Dijkstra (no Heap)|From Source to All other Vertices in Weighted Graph|❌|Iterate over not-visited vertexes in order of minimal distance|`O(V^2)`|`O(V)`|Slower on large graphs|
|Dijkstra (with Heap)|From Source to All other Vertices in Weighted Graph|❌|Iterate over not-visited vertexes in order of minimal distance|`O((V + E) * log V)`|`O(V)`|Efficient with priority queue|
|Floyd-Warshall|All-Pairs|✅|For each pair of nodes `(i, j)`, check if going through an intermediate node `k` gives a shorter path|`O(V^3)`|`O(V^2)`|Good for dense graphs|

Note: DFS explores deep, so it doesn’t guarantee the shortest path

### Djeikstra

  

```java
import java.util.Arrays;
import java.util.Comparator;
import java.util.List;
import java.util.PriorityQueue;

public class DijkstraAlgos {

  static class Node {

    int vertex;
    int distance;

    Node(int vertex, int distance) {
      this.vertex = vertex;
      this.distance = distance;
    }
  }

  static class Edge {

    int to;
    int weight;

    Edge(int to, int weight) {
      this.to = to;
      this.weight = weight;
    }
  }

  public int[] dijkstra(List<List<Edge>> graph, int start, int n) {
    int[] distance = new int[n]; ///Сюда буде&#1084; записывать вес каждой вершины
    Arrays.fill(distance, Integer.MAX_VALUE);
    distance[start] = 0;

    int[] parent = new int[n];  /// Для того чтобы восстановить путь
    Arrays.fill(parent, -1);

    boolean[] visited = new boolean[n]; /// Чтобы не проходиться дважды по графу

    PriorityQueue<Node> queue = new PriorityQueue<>(
        Comparator.comparing(a -> a.distance)); /// Сравнение идет через вес в пути

    distance[start] = 0;
    queue.offer(new Node(start, 0));

    while (!queue.isEmpty()) {
      Node current = queue.poll();
      int from = current.vertex;

      if (visited[from]) {
        continue;
      }
      visited[from] = true;

      for (Edge edge : graph.get(from)) { ///  продвигае&#1084;ся по adj List
        int to = edge.to;
        int weight = edge.weight;
        if (!visited[to] && distance[from] + weight < distance[to]) {

          distance[to] = distance[from] + weight;
          parent[to] = from;

          queue.offer(new Node(to, distance[to]));
        }

      }
    }
    return distance;
  }

  public static List<Integer> getPath(int start, int end, int[] path) {
			List<Integer> path = new java.util.ArrayList<>();

    for (int v = end; v != -1; v = parent[v]) {
        path.add(v);
    }

    java.util.Collections.reverse(path);

    if (path.get(0) != start) {
        return java.util.Collections.emptyList(); // no path
    }

    return path;
  }

  public static void main(String[] args) {
			List<List<Edge>> graph = List.of(
            List.of(new Edge(1, 2), new Edge(2, 4)),  // 0
            List.of(new Edge(2, 1), new Edge(3, 7)),  // 1
            List.of(new Edge(4, 3)),                  // 2
            List.of(new Edge(4, 1)),                  // 3
            List.of()                                 // 4
    );

    DijkstraAlgos algo = new DijkstraAlgos();

    int[] dist = algo.dijkstra(graph, 0, n);

  }

}
```

### Bellman Ford

```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

public class BellmanFordAlgos {

  static class Edge{
    int from;
    int to;
    int weight;

    public Edge(int from, int to, int weight) {
      this.from = from;
      this.to = to;
      this.weight = weight;
    }
  }

  void bellmanFord(int vertices, List<Edge> edges, int sourse){
    int[] dist = new int[vertices];
    Arrays.fill(dist, Integer.MAX_VALUE);
    dist[sourse] = 0;

    for(int v = 0; v < vertices-1; v++){
        for (Edge e : edges) {
          if(dist[e.from] != Integer.MAX_VALUE && dist[e.from] + e.weight < dist[e.to]){
            dist[e.to] = dist[e.from] + e.weight;
          }
        }
    }

    for (Edge e : edges) {
      if (dist[e.from] != Integer.MAX_VALUE && dist[e.from] + e.weight < dist[e.to]) {
        System.out.println("Graph contains negative weight cycle");
        return;
      }
    }

  }


  public static void main(String[] args) {
    int V = 5; // Number of vertices
    int E = 5; // Number of edges
    BellmanFordAlgos graph = new BellmanFordAlgos();

    List<Edge> edges = new ArrayList<>();
    edges.add(new Edge(0,1,1));
    edges.add(new Edge(0,2,10));
    edges.add(new Edge(1,3,2));
    edges.add(new Edge(2,3,-10));
    edges.add(new Edge(3,4,3));

    graph.bellmanFord(V, edges,0);


  }

}
```

### Finding path

```java
public static List<Integer> getPath(int start, int end, int[] path) {
			List<Integer> path = new java.util.ArrayList<>();

    for (int v = end; v != -1; v = parent[v]) {
        path.add(v);
    }

    java.util.Collections.reverse(path);

    if (path.get(0) != start) {
        return java.util.Collections.emptyList(); // no path
    }

    return path;
  }
```

### **Поиск кратчайшего пути в бинарной матрице** с помощью **BFS**

```java
package kz.algorithm.nfactorial.graph;

import java.util.LinkedList;
import java.util.Queue;

public class GraphBFS {
  int n;
  int[][] directions = new int[][]{{-1, -1}, {-1, 0}, {-1, 1}, {0, -1}, {0, 1}, {1, -1}, {1, 0}, {1, 1}};

  public int shortestPathBinaryMatrix(int[][] grid) {
    if (grid[0][0] == 1) {
      return -1;
    }

    n = grid.length;

    // more convenient to use a 2d array instead of a set for seen
    boolean[][] seen = new boolean[n][n];
    seen[0][0] = true;
    Queue<State> queue = new LinkedList<>();
    queue.add(new State(0, 0, 1)); // row, col, steps

    while (!queue.isEmpty()) {
      State state = queue.remove();
      int row = state.row, col = state.col, steps = state.steps;
      if (row == n - 1 && col == n - 1) {
        return steps;
      }

      for (int[] direction: directions) {
        int nextRow = row + direction[0], nextCol = col + direction[1];
        if (valid(nextRow, nextCol, grid) && !seen[nextRow][nextCol]) {
          seen[nextRow][nextCol] = true;
          queue.add(new State(nextRow, nextCol, steps + 1));
        }
      }
    }

    return -1;
  }

  public boolean valid(int row, int col, int[][] grid) {
    return 0 <= row && row < n && 0 <= col && col < n && grid[row][col] == 0;
  }
  class State {
    int row;
    int col;
    int steps;
    State(int row, int col, int steps) {
      this.row = row;
      this.col = col;
      this.steps = steps;
    }
  }
  public static void main(String[] args) {

  }
}
```

  

## Topologocal sort

  

## Компонент сильной связанности

**Компоненты сильной связности (Strongly Connected Components, SCC)** — это понятие из теории **ориентированных графов**.

Определение:

Компонента сильной связности — это **максимальное множество вершин ориентированного графа**, в котором **каждая вершина достижима из любой другой вершины**.

Иначе говоря:

для любых двух вершин `u` и `v` внутри такой компоненты существуют пути:

- `u → v`
- `v → u`

Если хотя бы в одну сторону путь отсутствует, вершины уже не находятся в одной компоненте сильной связности.

![](photo/image-5.png)

_**Компонентой сильной связности**_ называется класс эквивалентности множества вершин ориентированного графа относительно отношения сильной связности. Другими словами компонента сильной связности = сильно связный подграф. Так как сильная связность — это отношение эквивалентности, то граф разбивается на сильно связные компоненты. Наша задача найти все такие классы эквивалентности.

![](photo/image-15.png)

  

Основные алгоритмы поиска SCC:

1. **Алгоритм Косараджу** — два DFS
2. **Алгоритм Тарьяна** — один DFS + стек
3. **Алгоритм Габоу**

### Kosaraju’s algorithm

Шаги алгоритма:

1. Выполнить **DFS** по исходному графу.
2. При завершении обработки вершины добавить её в **[[Stack && Queue|стек]] (по времени выхода)**.
3. Построить **транспонированный граф** (развернуть все рёбра).
4. Доставать вершины из стека.
5. Запускать **DFS на транспонированном графе**.
    
	Каждое дерево DFS будет одной **SCC**.
    

Интуиция:

порядок выхода из DFS гарантирует, что мы начинаем обход со **вершин "конца" графа**.

Сложность:

- DFS: `O(V + E)`
- построение транспонированного графа: `O(V + E)`
- второй DFS: `O(V + E)`

Итого: `O(V + E)`.

> https://www.baeldung.com/cs/kosaraju-algorithm-scc

```java
class Kosaraju {
    int V;
    List<List<Integer>> graph = new ArrayList<>();
    List<List<Integer>> reverse = new ArrayList<>();
    boolean[] visited;
    Stack<Integer> stack = new Stack<>();

    Kosaraju(int v) {
        V = v;
        visited = new boolean[v];
        for (int i = 0; i < v; i++) {
            graph.add(new ArrayList<>());
            reverse.add(new ArrayList<>());
        }
    }

    void addEdge(int u, int v) {
        graph.get(u).add(v);
        reverse.get(v).add(u);
    }

    void dfs1(int v) {
        visited[v] = true;
        for (int u : graph.get(v))
            if (!visited[u])
                dfs1(u);
        stack.push(v);
    }

    void dfs2(int v) {
        visited[v] = true;
        System.out.print(v + " ");
        for (int u : reverse.get(v))
            if (!visited[u])
                dfs2(u);
    }

    void findSCC() {
        for (int i = 0; i < V; i++)
            if (!visited[i])
                dfs1(i);

        Arrays.fill(visited, false);

        while (!stack.isEmpty()) {
            int v = stack.pop();
            if (!visited[v]) {
                dfs2(v);
                System.out.println();
            }
        }
    }
}
```

### Tarjan

Алгоритм Tarjan использует **один DFS** и **стек**.

Основная идея:

Каждой вершине присваиваются два значения:

- **index** — порядок посещения вершины
- **low-link** — минимальный index достижимой вершины

Если для вершины:

```
low[v] == index[v]
```

то она является **корнем SCC**.

```java
class TarjanSCC {

    int time = 0;
    Stack<Integer> stack = new Stack<>();
    boolean[] onStack;
    int[] ids;
    int[] low;
    List<List<Integer>> graph;

    TarjanSCC(int n) {
        graph = new ArrayList<>();
        for (int i = 0; i < n; i++)
            graph.add(new ArrayList<>());

        ids = new int[n];
        low = new int[n];
        onStack = new boolean[n];

        Arrays.fill(ids, -1);
    }

    void addEdge(int u, int v) {
        graph.get(u).add(v);
    }

    void dfs(int at) {
        stack.push(at);
        onStack[at] = true;
        ids[at] = low[at] = time++;

        for (int to : graph.get(at)) {

            if (ids[to] == -1) {
                dfs(to);
                low[at] = Math.min(low[at], low[to]);
            }
            else if (onStack[to]) {
                low[at] = Math.min(low[at], ids[to]);
            }
        }

        if (ids[at] == low[at]) {
            while (true) {
                int node = stack.pop();
                onStack[node] = false;
                System.out.print(node + " ");
                if (node == at) break;
            }
            System.out.println();
        }
    }
}
```

## Связанные заметки

- [[Tree]] — дерево — частный случай графа
- [[Stack && Queue|Stack & Queue]] — стек и очередь в DFS/BFS
- [[Backtracking]] — возврат назад при обходе в глубину
