# Assignment-4
3 Results of Code
"
Bubble Sort Time: 153 ms
20 elements: [8, 15, 25, 28, 30, 46, 47, 57, 70, 77, 80, 82, 82, 112, 131, 140, 143, 186, 187, 195]

Selection Sort Time: 38 ms
20 elements: [8, 15, 25, 28, 30, 46, 47, 57, 70, 77, 80, 82, 82, 112, 131, 140, 143, 186, 187, 195]

Insertion Sort Time: 27 ms
20 elements: [8, 15, 25, 28, 30, 46, 47, 57, 70, 77, 80, 82, 82, 112, 131, 140, 143, 186, 187, 195]

Bubble Sort Time: 279 ms
20 elements: [12, 37, 39, 46, 54, 55, 72, 81, 85, 93, 109, 122, 128, 160, 162, 167, 176, 191, 195, 220]

Selection Sort Time: 112 ms
20 elements: [12, 37, 39, 46, 54, 55, 72, 81, 85, 93, 109, 122, 128, 160, 162, 167, 176, 191, 195, 220]

Insertion Sort Time: 57 ms
20 elements: [12, 37, 39, 46, 54, 55, 72, 81, 85, 93, 109, 122, 128, 160, 162, 167, 176, 191, 195, 220]

Bubble Sort Time: 279 ms
20 elements: [6, 9, 14, 14, 42, 79, 100, 101, 103, 117, 122, 124, 142, 143, 146, 148, 171, 178, 179, 219]

Selection Sort Time: 103 ms
20 elements: [6, 9, 14, 14, 42, 79, 100, 101, 103, 117, 122, 124, 142, 143, 146, 148, 171, 178, 179, 219]

Insertion Sort Time: 60 ms
20 elements: [6, 9, 14, 14, 42, 79, 100, 101, 103, 117, 122, 124, 142, 143, 146, 148, 171, 178, 179, 219]
"
Which algorithm was the fastest?
Insertion Sort was the fastest Algorithm by a large margin.

Which was the slowest?
Bubble Sort was the slowest Algorithm by a large margin.

Explain why based on Big-O complexity
Though all three algorithms have the same Big-O complexity, each algorithm has a different method on sorting elements. Insertion Sort was the fastest because it placed the element all the way to the correct position which is behind the number that it is not greater than. Selection Sort was the second fastest because it swaps elements that aren't necessarily next to each other. Bubble Sort was the slowest because it repeatedly compares and swaps every single element next to each other.

Time complexity of each algorithm.
Bubble Sort: Compares close elements and swaps them when they are in the wrong number order.
Selection Sort: Searches for the smallest element in the array and swaps it into the correct position. 
Insertion Sort: Takes each element and inserts it into its correct position without swap.

Observed performance differences.
Although the exact millisecond of the response time is never the same, the order of which algorithm finishes is. The order is Insertion, then Selection, and finally Bubble. Each 20 elements are different in each result.

Why results match or differ from theoretical expectations
The results match the theoretical expectations because all three algorithms have an average time complexity of O(n^2). Insertion Sort was better because it inserts elements into their correct positions rather than repeatedly swapping. Selection Sort was a bit better than Bubble Sort because it doesn't need to do that many swaps as the elements don't need to be close. Bubble Sort required repeated comparisons and swaps, which caused its long execution times. The execution times also varied between tests because each test generated different random numbers.
