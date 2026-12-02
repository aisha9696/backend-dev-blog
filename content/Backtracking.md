---
notion-id: 2a3745461525807b9cadd946ee128dfd
Created by: AAisha
Created time: 2025-11-06T23:55
Category:
  - Algorithm
  - Leetcode
TODo: "Порешать задачи "
Checkbox: false
---
### 🧩 Обратный поиск (Backtracking)

Самый грубый способ решить задачу — это **полный перебор (exhaustive search)**. Нужно сгенерировать все возможные варианты и проверить каждый из них, чтобы найти решение.

### Разница между полным перебором и обратным поиском:

- **Полный перебор:** генерирует все возможные варианты и потом проверяет каждый.
- **Обратный поиск:** отбрасывает (не создаёт) варианты, которые не могут привести к решению.

  

Каждый вызов backtrack — это узел [[Tree|дерева]]. Каждая итерация в цикле — это переход к потомку, а отмена изменений — это шаг возвращения обратно к родителю.

# Pseudocode

  

```
// let curr represent the thing you are building
// it could be an array or a combination of variables

function backtrack(curr) {
    if (base case) {
        Increment or add to answer
        return
    }

    for (iterate over input) {
        Modify curr
        backtrack(curr)
        Undo whatever modification was done to curr
    }
}
```

# Permutation — Перестановка

```java
package kz.algorithm.nfactorial.backtracking;

import java.util.ArrayList;
import java.util.List;

class Solution {
//permutation  ---
    /**
     * curr -- это текущий узел
     * ans -- ответ куда собираем
     * */
    public static List<List<Integer>> permute(int[] nums) {
        List<List<Integer>> ans = new ArrayList<>();
        backtrack(new ArrayList<>(), ans, nums);
        return ans;
    }
    
    public static void backtrack(List<Integer> curr, List<List<Integer>> ans, int[] nums) {
        if (curr.size() == nums.length) {   // нужно чтобы создать узел
            ans.add(new ArrayList<>(curr));
            return;
        }
        
        for (int num: nums) {
            if (!curr.contains(num)) {
                curr.add(num);
                backtrack(curr, ans, nums); //
                curr.remove(curr.size() - 1);  // где происходить backtrack
            }
        }
    }

    public static void main(String[] args) {

        /**
         * back([], [], nums):
         *      back ([1], [], nums):
         *         back([1,2], [], nums) 
         *            back([1,2,3], [[1,2,3]], nums)
         *        back([1,3], [[1,2,3]], nums) --->  curr.remove(curr.size() - 1); 
         *          ``back([1,3, 2], [[1,2,3],[1,3,2]], nums)
         *      ....
         * */
        permute(new int[]{1,2,3});
    }
}
```

|Операция|Time Complexity|Space Complexity|Пояснение|
|---|---|---|---|
|Генерация всех перестановок|**O(n × n!)**|**O(n)**|Каждая перестановка длиной `n`, и их всего `n!`|
|Добавление копии списка в ответ|**O(n)**|—|Копирование текущего списка занимает O(n)|
|Проверка `curr.contains(num)`|**O(n)**|—|Так как используется `ArrayList`, поиск линейный|
|Общая сложность алгоритма|**O(n² × n!)**|**O(n)**|Из-за линейного поиска при каждой итерации|

💡 **Вывод:**

Текущее решение работает корректно, но неэффективно из-за `curr.contains(num)` (линейный поиск).

👉 **Оптимизация:** использовать булев массив `used[]`, чтобы за O(1) проверять, был ли элемент использован. Тогда:

|Операция|Time Complexity|Space Complexity|
|---|---|---|
|Генерация всех перестановок (оптимизированное решение)|**O(n × n!)**|**O(n)**|

Это делает решение максимально выгодным по времени без потери читаемости.

  

# Subset - Подмножество

  

```java
  public static List<List<Integer>> combine(int n, int k) {
    List<List<Integer>> ans = new ArrayList<>();
    backtrack3(new ArrayList<>(), 1, ans, n, k);
    return ans;
  }

  public static void backtrack3(List<Integer> curr, int i, List<List<Integer>> ans, int n, int k) {
    if (curr.size() == k) {  // выход из узла
      ans.add(new ArrayList<>(curr)); // создание узла
      return;
    }

    for (int num = i; num <= n; num++) { // узел
      curr.add(num); // добавление в узед
      backtrack3(curr, num + 1, ans, n, k); // переход след элем узла
      curr.remove(curr.size() - 1);  // передущий узел
    }
  }
 
  /**
     * comb(curr: [] , 1, ans [], n: 2, k:4)
     *    comb(curr: [1] , 1, ans [], n: 2, k:4)
     *        comb(curr: [1, 2] , 2, ans [[1,2]], n: 2, k:4)
     *        comb(curr: [1, 3] , 3, ans [[1,2], [1,3]], n: 2, k:4)
     *        comb(curr: [1, 4] , 4, ans [[1,2], [1,3],[1,4]], n: 2, k:4)
     *    comb(curr: [2] , 2, ans [[1,2], [1,3],[1,4]], n: 2, k:4)
     *      comb(curr: [2, 3] , 3, ans [[1,2], [1,3],[1,4], [2,3]], n: 2, k:4)
     *      comb(curr: [2, 4] , 3, ans [[1,2], [1,3],[1,4], [2,3]], n: 2, k:4)
     * */
```

  

```java
public static List<List<Integer>> subsets(int[] nums) {
    List<List<Integer>> ans = new ArrayList<>();
    backtrack2(new ArrayList<>(), 0, ans, nums);
    return ans;
  }

  public static void backtrack2(List<Integer> curr, int i, List<List<Integer>> ans, int[] nums) {
    if (i > nums.length) {
      return;
    }

    ans.add(new ArrayList<>(curr));  // создать узел
    for (int j = i; j < nums.length; j++) {
      curr.add(nums[j]); // добвыить узел
      backtrack2(curr, j + 1, ans, nums); // перейти в узел
      curr.remove(curr.size() - 1); /// откатить
    }
  }

  public static void main(String[] args) {


    /**
     * sub(curr: [] , 0, ans [], num:[1,2,3]):
     *   sub(curr: [1] , 1, ans [[], [1]],num: [1,2,3]):
     *      sub(curr: [1, 2] , 2, ans [[], [1], [1,2]], num:[1,2,3]):
     *         sub(curr: [1, 2, 3 ] , 3, ans [[], [1], [1,2],[1,2,3] ], num:[1,2,3]):
     *      sub(curr: [1, 3] , 3, ans [[], [1], [1,2]], [1,2,3],[1,3]], num:[1,2,3] ):
     *    sub(curr: [2] , 2, ans [[], [1], [1,2]], [1,2,3],[1,3],[2]], num:[1,2,3]):
     */

    subsets(new int[]{1, 2, 3});
  }
```

|Операция|Time Complexity|Space Complexity|Пояснение|
|---|---|---|---|
|Генерация всех подмножеств|O(2ⁿ × n)|O(n)|Всего 2ⁿ подмножеств, каждое копируется длиной до n|
|Добавление копии списка в ответ|O(n)|—|Копирование текущего списка занимает линейное время|
|Рекурсивные вызовы (дерево решений)|O(2ⁿ)|O(n)|Каждый элемент может быть либо включён, либо нет|
|Общая сложность алгоритма|O(n × 2ⁿ)|O(n)|Оптимальная для задачи генерации подмножеств|

  

# Combination - Комбинации

  

```java
 public static List<List<Integer>> combine(int n, int k) {
    List<List<Integer>> ans = new ArrayList<>();
    backtrack3(new ArrayList<>(), 1, ans, n, k);
    return ans;
  }

  public static void backtrack3(List<Integer> curr, int i, List<List<Integer>> ans, int n, int k) {
    if (curr.size() == k) {  // выход из узла
      ans.add(new ArrayList<>(curr)); // создание узла
      return;
    }

    for (int num = i; num <= n; num++) { // узел
      curr.add(num); // добавление в узед
      backtrack3(curr, num + 1, ans, n, k); // переход след элем узла
      curr.remove(curr.size() - 1);  // передущий узел
    }
  }
  
  /**
     * comb(curr: [] , 1, ans [], n: 2, k:4)
     *    comb(curr: [1] , 1, ans [], n: 2, k:4)
     *        comb(curr: [1, 2] , 2, ans [[1,2]], n: 2, k:4)
     *        comb(curr: [1, 3] , 3, ans [[1,2], [1,3]], n: 2, k:4)
     *        comb(curr: [1, 4] , 4, ans [[1,2], [1,3],[1,4]], n: 2, k:4)
     *    comb(curr: [2] , 2, ans [[1,2], [1,3],[1,4]], n: 2, k:4)
     *      comb(curr: [2, 3] , 3, ans [[1,2], [1,3],[1,4], [2,3]], n: 2, k:4)
     *      comb(curr: [2, 4] , 3, ans [[1,2], [1,3],[1,4], [2,3]], n: 2, k:4)
     * */
```

📘 **Описание решения (Combination — Комбинации):**

Код генерирует все возможные комбинации из чисел от `1` до `n`, выбирая ровно `k` элементов без повторений.

Используется подход **backtracking (обратный поиск)** — на каждом шаге алгоритм добавляет число в текущую комбинацию `curr`, рекурсивно продолжает построение, а затем **откатывает изменение** (удаляет последний элемент), чтобы попробовать другие варианты.

Когда длина `curr` достигает `k`, создаётся копия и добавляется в ответ `ans`.

📊 **Асимптотическая сложность:**

|Операция|Time Complexity|Space Complexity|Пояснение|
|---|---|---|---|
|Генерация всех комбинаций|O(C(n, k) × k)|O(k)|Всего C(n, k) комбинаций, каждая создаётся и копируется длиной k|
|Добавление копии списка в ответ|O(k)|—|Копирование текущего списка длиной k|
|Рекурсивные вызовы (дерево решений)|O(C(n, k))|O(k)|Каждый элемент может быть либо выбран, либо пропущен, глубина рекурсии ≤ k|
|**Общая сложность**|**O(k × C(n, k))**|**O(k)**|Оптимальное решение для генерации всех сочетаний без повторений|

💡 **Вывод:**

Метод прост, читаем и эффективно создаёт все возможные комбинации. Благодаря пошаговому возврату (`backtrack`), он не дублирует варианты и экономит память.

## Связанные заметки

- [[Tree]] — дерево решений и рекурсивные вызовы
