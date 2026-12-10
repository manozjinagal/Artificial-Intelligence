# Artificial Intelligence – Travelling Salesman (Greedy)

A Java program that finds a short tour for the **Travelling Salesman Problem (TSP)** using a **greedy nearest-neighbour** strategy.

Starting from city 1, the program repeatedly moves to the closest city that hasn't been visited yet, then returns to the start. It prints the total cost of the route it found.

> Greedy TSP is fast (O(n²)) but doesn't always find the best route. It's a good baseline to compare against exact methods such as dynamic programming or branch and bound.

## How to run

Requires Java 8 or newer.

```bash
javac TSPGreedy.java
java TSPGreedy
```

## Input

1. The number of cities `n`
2. An `n × n` distance matrix, one row per line. `matrix[i][j]` is the cost of travelling from city `i` to city `j`.

### Example

```
Enter The number of city :
4
0 10 15 20
10 0 35 25
15 35 0 30
20 25 30 0
```

Output:

```
Minimum Cost is : 80
```

## Files

| File | Description |
|------|-------------|
| `TSPGreedy.java` | Greedy nearest-neighbour TSP solver |

## License

[MIT](LICENSE)
