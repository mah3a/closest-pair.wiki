# Closest Pair
The closest pair of points problem or closest pair problem is a problem of computational geometry: given n points in metric space, find a pair of points with the smallest distance between them.

In this program I used two different method to solve this problem in Euclidean space of 2 dimension:
1. Brute-Force
2. Divide and Conquer

## Time Complexity

The first one is a naive approach toward solving this problem which we measure every possible distance between all the points. It has O(n^2) Time Complexity.

The Second one is a better solution and it will dived the input points to two sub problems and recursively search for the solution. In this program I used "Merge Sort" and Since I sort points based on their x-coordinates and passed it to function "closestPair()" and another time in this function sort some points based on their y-coordinates, it has O(n*log^2 n) Time complexity.

Another better approach is to sort points by their x and y coordinates at the same time. which I didn't implement in my program. In this case we would have O(n*log n) Time Complexity and It's proved to be the lower bound as well.


Reference:
[Closest Point Wiki](https://en.wikipedia.org/wiki/Closest_pair_of_points_problem)