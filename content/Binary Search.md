---
notion-id: 2b57454615258014b421c064aa266fe9
Created by: AAisha
Created time: 2025-11-24T21:29
Category:
  - Algorithm
Checkbox: false
---
- [[#Popular Search Algorithms|Popular Search Algorithms]]
- [[#Type of Binary Search|Type of Binary Search]]
- [[#Exact match Code|Exact match Code]]
- [[#Lower bound|Lower bound]]
- [[#Таблица: Как понять, что нужна бинарный поиск|Таблица: Как понять, что нужна бинарный поиск]]
- [[#Бинарный поиск по ответу|Бинарный поиск по ответу]]
	- [[#🔍 Алгоритм (в общем виде)|🔍 Алгоритм (в общем виде)]]
	- [[#Сложность|Сложность]]
	- [[#O(n · log K)|O(n · log K)]]

## Popular Search Algorithms

|**Search Algorithm**|**Time Complexity (Avg / Worst)**|**Space Complexity**|**Requires Sorted Data?**|**Use Case / Notes**|
|---|---|---|---|---|
|**Linear Search**|O(n) / O(n)|O(1)|❌ No|Simple, works on unsorted arrays. Slow for large datasets.|
|**Binary Search**|O(log n) / O(log n)|O(1)|✅ Yes|Fast and efficient on sorted arrays.|
|**Ternary Search**|O(log₃ n)|O(1)|✅ Yes (Unimodal data)|Works on unimodal functions (used in optimization, not general search).|
|**Hash Search**|O(1) / O(n)|O(n)|❌ No|Uses hash tables. Fast average case; collisions may degrade.|

## Type of Binary Search

|   |   |   |   |   |   |
|---|---|---|---|---|---|
|**Exact Match Search**|Find any index of the target|`left <= right`|`nums[mid] < target`|`right = mid - 1`|Index or `-1` if not found|
|**Lower Bound**|Find first index `i` where `nums[i] ≥ target`|`left < right`|`nums[mid] < target`|`right = mid`|`left`|
|**Upper Bound**|Find last index `i` where `nums[i] ≤ target`|`left < right`|`nums[mid] <= target`|`right = mid`|`left - 1`|

## Exact match Code

  

```java
 public int search(int[] nums, int target) {
        int left = 0;
        int right = nums.length - 1;
        while (left <= right) {
            int mid = left + (right - left) / 2;
            if (nums[mid] > target) right = mid - 1;
            else if (nums[mid] < target) left = mid + 1;
            else return mid;
        }
        return -1;
    }
```

  

## Lower bound

  

```java
  public int lowerFunction(int a[], int key) {
    int lowest = 0;
    int highest = a.length - 1;
    while (lowest <= highest) {
      int mid = lowest + (highest - lowest) / 2;
        if (a[mid] < key) {
            lowest = mid + 1;
        } else {
            highest = mid;
        }
    }
    return lowest;
  }
  
 
```

В случай если число повторяются то нудно найти первый попавший и последный соответствующий

```java
public int binarySearchL(int[] arr, int target) {
    int left = 0;
    int right = arr.length;
    while (left < right) {
      int mid = left + (right - left) / 2;
      if (arr[mid] >= target) {
        right = mid;
      } else {
        left = mid + 1;
      }
    }

    return left;
  }

  public int binarySearchR(int[] arr, int target) {
    int left = 0;
    int right = arr.length;
    while (left < right) {
      int mid = left + (right - left) / 2;
      if (arr[mid] > target) {
        right = mid;
      } else {
        left = mid + 1;
      }
    }

    return left-1;
  }
```

  

## **Таблица: Как понять, что нужна бинарный поиск**

|**Тип задачи**|**Признак**|**Пример формулировки в задаче**|**Значит → бинарный поиск**|
|---|---|---|---|
|**1. Отсортированный массив**|Данные заранее упорядочены|«найти X в отсортированном массиве»|✔ Да|
|**2. Поиск границы True/False**|Условие меняется один раз: F F F T T T|«найти первую позицию ≥ X», «первый элемент, который...», «когда условие впервые выполняется»|✔ Да|
|**3. Бинарный поиск по ответу**|Нужно найти минимальный / максимальный X|«найти минимальную скорость», «найти максимальное расстояние»|✔ Да|
|**4. Монотонная проверка**|Проверка: `can(X)` → false…false…true…true|«можем ли мы сделать это за X времени?»|✔ Да|
|**5. Монотонная функция**|f(x) возрастает или убывает|«найти X, где f(X)=K»|✔ Да|
|**6. Частично монотонные структуры**|Массив имеет структуру: горка, проворот, битонический|«найти пик», «найти минимальный элемент в rotated массиве»|✔ Да|
|**7. Оптимизация под ограничение**|Нужно уложиться в лимит: время, количество, расстояние|«минимизировать максимальную сумму», «разделить на K частей»|✔ Да|
|**8. Поиск порога / момента**|Нужно найти точку перехода|«последний день, когда…», «первый момент, когда…»|✔ Да|
|**9. Поиск значения в огромном диапазоне**|Ответ в числовом диапазоне до 1e12+|«найти число, удовлетворяющее условию»|✔ Да|
|**10. Элемент можно проверить, но нельзя посчитать напрямую**|Но проверка монотонная|«можем ли уложиться в X?»|✔ Да|

|Вопрос|Если “да” → бинарный поиск|
|---|---|
|Массив отсортирован?|✔|
|Условие меняется монотонно от false к true?|✔|
|Ты ищешь минимальное/максимальное X?|✔|
|Можно проверить “подходит ли X” за O(n) или O(log n)?|✔|
|f(x) монотонна?|✔|

## Бинарный поиск по ответу

Он работает, когда весь диапазон ответов разбивается на две зоны:

```
невозможно | невозможно | невозможно | ВОЗМОЖНО | возможно | возможно
                                ↑
                           порог (ответ)

```

- если задача говорит “найти **минимальный** X”, ищем **первый возможный**
- если говорит “найти **максимальный** X”, ищем **последний возможный**

---

### 🔍 Алгоритм (в общем виде)

1. Определяем диапазон `low…high`.
2. Определяем функцию:

```
boolean check(x):
    возвращает true, если задачу можно выполнить при параметре x

```

1. Строим бинарный поиск:

- если ищем **минимальный X**, где возможно:
	- если `check(mid)` → идём влево (возможно, есть меньше)
	- иначе → вправо
- если ищем **максимальный X**, где возможно:
	- если `check(mid)` → идём вправо
	- иначе → влево

1. Итог — это порог.

  

---

### Сложность

Если проверка `check(mid)` работает за O(n),

и диапазон ответов от 1 до K,

→ итоговая сложность:

### **O(n · log K)**

Даже если K = 1e12, logK ≈ 40 — это супер эффективно.

## Связанные заметки

- [[Sort]] — бинарный поиск работает на отсортированных данных
- [[Tree]] — бинарное дерево поиска (BST)
