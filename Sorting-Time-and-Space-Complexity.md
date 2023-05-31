# Merge Sort
## Time Complexity
T(n) = 2T(n/2) + O(n), 
2T(n/2) corresponds to the time required to sort the sub-arrays, and O(n) is the time to merge the entire array.
When solved, the time complexity will come to O(nLogn).
## Space Complexity
O(n), as we're creating temporary arrays in every recursive call.
# Quick Sort
## Time Complexity
O(n) + 2*O(n/2) = O(n log n)
## Space Complexity
O(log(n))

***

Quick Sort is preferred over merge sort since space complexity is less. But for linked lists since indices access is not directly possible and need 
to access an element by iterating through each node, Merge Sort is preferred and is implemented without extra space.

***

# Bubble Sort
## Time Complexity
Worst and Average case: O(n*n), when the array is in reverse order
Best case: O(n), when the array is already sorted
## Space Complexity
O(1)

# Selection Sort
## Time Complexity
The sum of first n-1 natural numbers
(n-1)(n-1+1)/2 = (n-1)n/2 = (n^2-n)/2 = O(n^2)
## Space Complexity
O(1)