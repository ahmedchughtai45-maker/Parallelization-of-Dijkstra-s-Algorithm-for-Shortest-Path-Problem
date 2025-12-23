# Parallelization-of-Dijkstra-s-Algorithm-for-Shortest-Path-Problem
Serial vs parallel Dijkstra on random graphs. Serial version uses a heapq priority queue; parallel version uses Python multiprocessing to speed up edge relaxation. Benchmarked runtime across increasing graph sizes to test scaling. Parallel helps, but the priority queue becomes the main bottleneck.
