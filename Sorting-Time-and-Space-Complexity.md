# Merge Sort
## Time Complexity
T(n) = 2T(n/2) + O(n), 
2T(n/2) corresponds to the time required to sort the sub-arrays, and O(n) is the time to merge the entire array.
When solved, the time complexity will come to O(nLogn).
## Space Complexity
O(n), as we're creating temporary arrays in every recursive call.
# Quick Sort
## Complexity
O(n log n) 