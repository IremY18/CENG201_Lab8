# Lab 8: Sorting Algorithms

Java solutions for the Week 8 lab assignment on sorting and selection algorithms.

## Exercise 1: Chocolate Distribution (Merge Sort)

Given `n` chocolate packets and `m` students, each student receives exactly one packet. The goal is to minimize the difference between the largest and smallest packet given out.

**Approach**
1. Sort the packets in ascending order with Merge Sort.
2. Slide a window of size `m` over the sorted array.
3. Track the window with the smallest difference between its last and first elements.

**Complexity**
- Merge Sort: O(n log n)
- Examining consecutive groups: O(n)

**Example**
```
Enter total number of chocolate packets: 8
Enter the chocolates in each packet:
3 4 1 9 56 7 9 12
Enter number of students: 5

Selected packets: [3, 4, 7, 9, 9]
Minimum difference: 6
```

## Exercise 2: Kth Smallest and Kth Largest (Quickselect)

Finds the kth smallest and kth largest elements without sorting the whole array. The partition step is implemented manually, and `Arrays.sort()` is not used.

**Complexity**
- Average case: O(n)
- Worst case: O(n²)

**Example**
```
Enter number of elements: 6
Enter array elements:
7 10 4 3 20 15
Enter k: 3

--- Results ---
3th smallest element: 7
3th largest element: 10
```

## Project Structure
```
LAB8_Exercise1/
└── ChocolateDistribution.java
LAB8_Exercise2/
└── QuickSelectKSmallLarge.java
```

## How to Run
```bash
javac ChocolateDistribution.java
java ChocolateDistribution
```
