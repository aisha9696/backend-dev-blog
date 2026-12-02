---
notion-id: 29d745461525802289e2efb2ff60b81f
Created by: AAisha
Created time: 2025-10-31T11:33
Category:
  - Algorithm
  - Sort
Checkbox: true
---
- [[#Сортировки O(n2)|Сортировки O(n2)]]
	- [[#Selection Sort|Selection Sort]]
	- [[#Insertion Sort|Insertion Sort]]
	- [[#Bubble Sort|Bubble Sort]]
	- [[#Анализ сравнения|Анализ сравнения]]
- [[#Сортировки за O(n)|Сортировки за O(n)]]
	- [[#Counting sort|Counting sort]]
	- [[#Radix sort|Radix sort]]
- [[#Сортировки O(log(n))|Сортировки O(log(n))]]
	- [[#Heap Sort|Heap Sort]]
	- [[#Merge Sort|Merge Sort]]
	- [[#Quick Sort|Quick Sort]]
- [[#Визуализация|Визуализация]]

  

# Сортировки O(n2)

## Selection Sort

![](photo/1_5WXRN62ddiM_Gcf4GDdCZg.gif)

```java
 /**
     * O(n*n) время даже если массив сортированный
     * выбирем из цикла минимальный элемент и ставим постепенно на нужное место
     * **/
    public static void intSort(int[] a) {
        for (int i = 0; i < a.length; i++) {
            int min = i;
            for (int j = i + 1; j < a.length; j++) {
                if (a[min] > a[j]) {
                    min = j;
                }
            }
            int swap = a[i];
            a[i] = a[min];
            a[min] = swap;
        }
    }
```

## Insertion Sort

  

[![](https://upload.wikimedia.org/wikipedia/commons/0/0f/Insertion-sort-example-300px.gif)](https://upload.wikimedia.org/wikipedia/commons/0/0f/Insertion-sort-example-300px.gif)

```java

 public void intSort(int []a){
        for (int i = 0; i < a.length; i++) {
            for (int j = i; j > 0; j--) {
                if (a[j] < a[j - 1]) {
                    int swap = a[j];
                    a[j] = a[j-1];
                    a[j-1] = swap;
                } else break;
            }
        }
    }
```

## Bubble Sort

```java
/**
 * Bubble Sort — простой алгоритм сортировки.
 * Идея: многократно проходим по массиву,
 * сравнивая соседние элементы и меняя их местами,
 * если они стоят в неправильном порядке.
 *
 * В лучшем случае (уже отсортированный массив) — O(n)
 * В худшем и среднем — O(n²)
 * Алгоритм стабильный.
 */
public class BubbleSort {
    public static void sort(int[] arr) {
        boolean swapped;
        for (int i = 0; i < arr.length - 1; i++) {
            swapped = false;
            for (int j = 0; j < arr.length - 1 - i; j++) {
                if (arr[j] > arr[j + 1]) {
                    int temp = arr[j];
                    arr[j] = arr[j + 1];
                    arr[j + 1] = temp;
                    swapped = true;
                }
            }
            if (!swapped) break; // оптимизация — выходим, если массив уже отсортирован
        }
    }

    public static void main(String[] args) {
        int[] nums = {5, 3, 8, 4, 2};
        sort(nums);
        for (int n : nums) {
            System.out.print(n + " ");
        }
    }
}
```

  

## Анализ сравнения

  

|Алгоритм сортировки|Лучшая сложность|Средняя сложность|Худшая сложность|Память|Стабильность|
|---|---|---|---|---|---|
|**Selection Sort**|O(n²)|O(n²)|O(n²)|O(1)|❌ Нет|
|**Bubble Sort**|O(n)|O(n²)|O(n²)|O(1)|✅ Да|
|**Insertion Sort**|O(n)|O(n²)|O(n²)|O(1)|✅ Да|
|**Merge Sort**|O(n log n)|O(n log n)|O(n log n)|O(n)|✅ Да|
|**Quick Sort**|O(n log n)|O(n log n)|O(n²)|O(log n)|❌ Нет|
|**Heap Sort**|O(n log n)|O(n log n)|O(n log n)|O(1)|❌ Нет|
|**Counting Sort**|O(n + k)|O(n + k)|O(n + k)|O(k)|✅ Да|
|**Radix Sort**|O(nk)|O(nk)|O(nk)|O(n + k)|✅ Да|
|**Bucket Sort**|O(n + k)|O(n + k)|O(n²)|O(n)|✅ Да|

# Сортировки за O(n)

## Counting sort

  

Counting Sort — это некомпаративный алгоритм сортировки, который основан на подсчёте количества вхождений каждого уникального элемента. Он особенно эффективен, когда диапазон возможных значений (k) невелик по сравнению с числом элементов (n).

**Идея алгоритма:**

1. Определить диапазон значений (min и max).
2. Создать вспомогательный массив `count`, где индекс соответствует элементу, а значение — количеству его вхождений.
3. Пройтись по исходному массиву и увеличить счётчик для каждого элемента.
4. Преобразовать массив `count`, чтобы каждый элемент содержал позицию элемента в отсортированном массиве.
5. Использовать `count` для размещения элементов на правильные позиции в новом массиве.

**Сложность:**

- Время: O(n + k)
- Память: O(k)
- Стабильность: ✅ стабильный

**Особенности:**

- Подходит только для целых чисел или символов.
- Не использует сравнения, что делает его быстрым при ограниченном диапазоне значений.
- Можно адаптировать для отрицательных чисел.

```java
package kz.algorithm.algorithm.sort;

public class CountSort {

    public static void sort(int a[], int size){
        int count[]= new int[size];
        for(int i = 0; i<size;i++){
            count[i] = 0;
        }
        int out []= new int[a.length];

        for(int i = 0; i<a.length;i++){
            ++count[a[i]];
        }
        int k = 0;
        for(int i = 0; i<size;i++){
            int n = count[i];
            while (n!=0){
                out[k++] = i;
                n--;
            }
        }
        a = out;
    }

    /**
     * отсортировать негативные числа
     * */
    public static void sort(int a[]){
       int min = Integer.MAX_VALUE;
       int max = Integer.MIN_VALUE;

        for(int i = 0; i<a.length;i++){
            if(a[i]>max) max =a[i];
            if(a[i]<min) min = a[i];
        }

        int range = max - min +1;

        int count[] = new int[range];
        for (int i = 0; i < a.length; i++) {
            count[a[i] - min]++;
        }
        int out []= new int[a.length];
        int k = 0;
        for(int i = 0; i < range; i++){
            int n = count[i];
            while (n!=0){
                out[k++] = i + min;
                n--;
            }
        }
        a = out;

    }


    public static void sort(char arr[])
    {
        int n = arr.length;

        // The output character array that will have sorted arr
        char output[] = new char[n];

        // Create a count array to store count of inidividul
        // characters and initialize count array as 0
        int count[] = new int[256];
        for (int i = 0; i < 256; ++i)
            count[i] = 0;

        // store count of each character
        for (int i = 0; i < n; ++i)
            ++count[arr[i]];

        // Change count[i] so that count[i] now contains actual
        // position of this character in output array
        for (int i = 1; i <= 255; ++i)
            count[i] += count[i - 1];

        // Build the output character array
        // To make it stable we are operating in reverse order.
        for (int i = n - 1; i >= 0; i--) {
            output[count[arr[i]] - 1] = arr[i];
            --count[arr[i]];
        }

        // Copy the output array to arr, so that arr now
        // contains sorted characters
        for (int i = 0; i < n; ++i)
            arr[i] = output[i];
    }


    public static void main(String[] args) {
        sort(new int[]{5,1,2,7,2,1,3,9,4,10,2,6,1,52,44,32,1,0},100);
        sort(new int[]{-1,5,-8,10,4,-2,3,-7,5,8,2,3,3,1,0});


        char arr[] = { 'g', 'e', 'e', 'k', 's', 'f', 'o',
                'r', 'g', 'e', 'e', 'k', 's' };

        sort(arr);

        System.out.print("Sorted character array is ");
        for (int i = 0; i < arr.length; ++i)
            System.out.print(arr[i]);
    }
}
```

  

## Radix sort

**Radix Sort** — это алгоритм сортировки, который работает не через сравнение элементов, а через **поразрядную сортировку** чисел.

🧩 **Идея:**

Сортировка выполняется поразрядно — сначала по младшему разряду (единицы), затем по следующему (десятки), и так далее, пока не будут обработаны все разряды.

📊 **Как работает (на примере чисел):**

1. Берём все числа, например: `170, 45, 75, 90, 802, 24, 2, 66`.
2. Сначала сортируем по **единицам** → `[170, 90, 802, 2, 24, 45, 75, 66]`.
3. Потом по **десяткам** → `[802, 2, 24, 45, 66, 170, 75, 90]`.
4. Затем по **сотням** → `[2, 24, 45, 66, 75, 90, 170, 802]`.

После последнего прохода массив становится отсортированным.

⚙️ **Особенности:**

- Использует **Counting Sort** как вспомогательную стабильную сортировку для каждого разряда.
- **Сложность:** `O(n * k)`, где`n` — количество элементов,`k` — количество разрядов (цифр).
- **Память:** `O(n + k)`
- **Стабильный** алгоритм.
- Работает только с **целыми числами или строками фиксированной длины**.

✅ **Лучше использовать**, когда:

диапазон чисел большой, но количество разрядов невелико (например, ID, телефоны, даты).

```java
package kz.algorithm.algorithm.sort;

public class RadixSort {

    // Функция для получения максимального значения в массиве
    private static int getMax(int[] arr) {
        int max = arr[0];
        for (int value : arr) {
            if (value > max) max = value;
        }
        return max;
    }

    // Сортировка по разряду с помощью Counting Sort
    private static void countingSort(int[] arr, int exp) {
        int n = arr.length;
        int[] output = new int[n];
        int[] count = new int[10];

        // Подсчёт количества цифр в текущем разряде
        for (int j : arr) {
            count[(j / exp) % 10]++;
        }

        // Преобразование count для хранения фактических позиций
        for (int i = 1; i < 10; i++) {
            count[i] += count[i - 1];
        }

        // Построение выходного массива (в обратном порядке для стабильности)
        for (int i = n - 1; i >= 0; i--) {
            int index = (arr[i] / exp) % 10;
            output[count[index] - 1] = arr[i];
            count[index]--;
        }

        // Копируем отсортированные элементы обратно в исходный массив
        System.arraycopy(output, 0, arr, 0, n);
    }

    // Основной метод Radix Sort
    public static void sort(int[] arr) {
        int max = getMax(arr);

        // Проходим по всем разрядам
        for (int exp = 1; max / exp > 0; exp *= 10) {
            countingSort(arr, exp);
        }
    }

    public static void main(String[] args) {
        int[] arr = {170, 45, 75, 90, 802, 24, 2, 66};
        sort(arr);
        System.out.print("Отсортированный массив: ");
        for (int num : arr) {
            System.out.print(num + " ");
        }
    }
}
```

  

  

# Сортировки O(log(n))

## Heap Sort

Heap Sort — это алгоритм сортировки, основанный на структуре данных «куча» (heap).

Он сначала превращает массив в двоичную кучу (max-heap), где каждый родитель больше своих потомков,

а затем многократно извлекает наибольший элемент (корень) и помещает его в конец массива.

📘 Шаги алгоритма:

1. Построить max-heap из исходного массива.
2. Повторять:
	- поменять местами первый (наибольший) элемент с последним неотсортированным;
	- уменьшить размер кучи на 1;
	- снова восстановить свойство max-heap.

📊 Сложность:

- Время: **O(n log n)** во всех случаях.
- Память: **O(1)** (сортировка выполняется на месте).
- Стабильность: ❌ не стабильная.

✅ Используется, когда нужно гарантировать O(n log n) без дополнительной памяти.

```java
package kz.algorithm.algorithm.sort;

public class HeapSort {

    public void sort(int arr[])
    {
        int n = arr.length;

        // Build heap (rearrange array)
        for (int i = n / 2 - 1; i >= 0; i--)
            heapify(arr, n, i);

        // One by one extract an element from heap
        for (int i = n - 1; i > 0; i--) {
            // Move current root to end
            int temp = arr[0];
            arr[0] = arr[i];
            arr[i] = temp;

            // call max heapify on the reduced heap
            heapify(arr, i, 0);
        }
    }

    // To heapify a subtree rooted with node i which is
    // an index in arr[]. n is size of heap
    void heapify(int arr[], int n, int i)
    {
        int largest = i; // Initialize largest as root
        int l = 2 * i + 1; // left = 2*i + 1
        int r = 2 * i + 2; // right = 2*i + 2

        // If left child is larger than root
        if (l < n && arr[l] > arr[largest])
            largest = l;

        // If right child is larger than largest so far
        if (r < n && arr[r] > arr[largest])
            largest = r;

        // If largest is not root
        if (largest != i) {
            int swap = arr[i];
            arr[i] = arr[largest];
            arr[largest] = swap;

            // Recursively heapify the affected sub-tree
            heapify(arr, n, largest);
        }
    }

    /* A utility function to print array of size n */
    static void printArray(int arr[])
    {
        int n = arr.length;
        for (int i = 0; i < n; ++i)
            System.out.print(arr[i] + " ");
        System.out.println();
    }

    // Driver code
    public static void main(String args[])
    {
        int arr[] = { 12, 11, 13, 5, 6, 7 };
        int n = arr.length;

        HeapSort ob = new HeapSort();
        ob.sort(arr);

        System.out.println("Sorted array is");
        printArray(arr);
    }
}
```

  

  

  

## Merge Sort

  

```java
package kz.algorithm.algorithm.sort;


/**
 * Сортировка слиянием
 * цель разделить массив, отсортировать рекурсивно и обьеденить
 * <p>
 * Выч.сложность O(N*log(N))
 */
public class MergeSort extends ComparableClass {
    /**
     * вместо swap используем конструкцию для мерджинга
     * обьеденяем
     */
    private static void merge(Comparable a[], Comparable aux[], int L, int mid, int R) {
        int i = L;
        int j = mid + 1;
        for (int k = L; k <= R; k++) {
            aux[k] = a[k];
        }
        for (int k = L; k <= R; k++) {
            if (i > mid) {
                a[k] = aux[j++];
            } else if (j > R) {
                a[k] = aux[i++];
            } else if (less(aux[j], aux[i])) {
                a[k] = aux[j++];
            } else {
                a[k] = aux[i++];
            }
        }

    }

    private static void sort(Comparable a[], Comparable aux[], int L, int R) {
        if (L >= R) return;
        int mid = L + (R - L) / 2; // найти средний элемент
        sort(a, aux, L, mid);
        sort(a, aux, mid + 1, R);
        if (!less(a[mid + 1], a[mid])) return; //проверка если правая часть больше левой
        merge(a, aux, L, mid, R);
    }

    private static void sort(Comparable a[]) {
        if (a.length < 0) return;
        Comparable aux[] = new Comparable[a.length];
        int mid = a.length / 2;
        sort(a, aux, 0, a.length - 1);
    }

    private static void bottomUpSort(Comparable a[]) {
        if (a.length < 0) return;
        int N = a.length;
        Comparable[] aux = new Comparable[N];
        for (int sz = 1; sz < N; sz = sz + sz) {
            for (int lo =0; lo<N-sz; lo+=sz+sz) {
                merge(a,aux,lo,lo+sz-1, Math.min(lo+sz+sz-1,N-1));
            }

        }
    }

    public static void main(String[] args) {
        MergeSort ss = new MergeSort();
        Comparable<Character>[] a = new Comparable[]{'m', 'e', 'r', 'g', 'e', 's', 'o', 'r', 't', 'e', 'x', 'a', 'm', 'p', 'l', 'e'};
        System.out.println(ss.isSorted(a));
        ss.sort(a);
        System.out.println(ss.isSorted(a));
        Shuffling shuffling = new Shuffling();
        shuffling.shuffle (a);
        System.out.println(ss.isSorted(a));
        ss.bottomUpSort(a);
        System.out.println(ss.isSorted(a));
    }

}
```

  

## Quick Sort

  

```java
package kz.algorithm.algorithm.sort;

//import edu.princeton.cs.algs4.StdRandom;

import java.util.Arrays;

/**
 * Быстрая сортировка
 * <p>
 * 1) является одним из самых эффективных алгоритмов
 * 2)
 */
public class QuickSort extends ComparableClass {


    public void sortedInt(int a[], int left, int right) {
        if (left < right) {
            int partitioning = partition(a, left, right);

            sortedInt(a, left, partitioning - 1);
            sortedInt(a, partitioning + 1, right);
        }
    }

    public int partition(int a[], int left, int right) {
        int pivot = a[right];
        int j = left;

        for (int i = left; i < right; i++) {
            if (a[i] < pivot) {
                int temp = a[i];
                a[i] = a[j];
                a[j] = temp;
                j++;
            }
        }
        int temp = a[j];
        a[j] = pivot;
        a[right] = temp;

        return j;
    }

    public static int partition(Comparable a[], int left, int right) {
        int i = left;
        int j = right + 1;
        while (true) {
            while (less(a[++i], a[left])) {
                if (i == right) break;
            }
            while (less(a[left], a[--j])) {
                if (j == left) break;
            }
            if (i >= j) break;
            exch(a, i, j);
        }
        exch(a, left, j);
        return j;
    }

    private void sort(Comparable a[], int L, int R) {
        if (R <= L) return;
        int j = partition(a, L, R);
        sort(a, L, j - 1);
        sort(a, j + 1, R);
    }

    private void sort(Comparable a[]) {
      //  StdRandom.shuffle(a);
        sort(a, 0, a.length - 1);
    }

    /**
     * If key is duplicated EX: k,a,n,a,d,a,b,b,n,k,n,n,d,d
     * efficient quicksort implementation Sedgewick
     * 3Way quick sort
     */

    public static void editedSort(Comparable a[], int L, int R) {
        if (R <= L) return;
        int lt = L, gt = R;
        Comparable v = a[L];
        int i = L;
        while (i <= gt) {
            int cmp = a[i].compareTo(v);
            if (cmp < 0) exch(a, lt++, i++);
            else if (cmp > 0) exch(a, i, gt--);
            else i++;
        }
        editedSort(a, L, lt - 1);
        editedSort(a, gt + 1, R);

    }


    public static void main(String[] args) {
        int[] a = {1, 23, 6, -2, 64, 15, 3, -9, 0};
        QuickSort sort = new QuickSort();
        sort.sortedInt(a, 0, a.length - 1);
        System.out.println(Arrays.toString(a));


        Comparable<Character>[] array = new Comparable[]{'q', 'u', 'i', 'c', 'k', 's', 'o', 'r', 't', 'e', 'x', 'a', 'm', 'p', 'l', 'e'};
        System.out.println(sort.isSorted(array));
        sort.sort(array);
        System.out.println(sort.isSorted(array));

        Shuffling shuffling = new Shuffling();
        shuffling.shuffle(array);
        System.out.println(sort.isSorted(array));
        sort.editedSort(array, 0, array.length - 1);
        System.out.println(sort.isSorted(array));
    }
}
```

  

# Визуализация

  

[https://algorithm-visualizer.org](https://algorithm-visualizer.org/)

https://visualgo.net/en/sorting

мой гид https://github.com/aisha9696/interview/tree/main/interview/src/main/java/kz/algorithm/algorithm/sort

## Связанные заметки

- [[Binary Search]] — поиск по отсортированному массиву
