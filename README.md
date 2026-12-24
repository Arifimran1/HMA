# HMA for Generalized Vertex Cover

A C++ program that searches for good solutions of the generalized vertex cover problem with a population of solutions, crossover and a neighbourhood search. It solves the same problem as [CRO](https://github.com/Arifimran1/CRO), so the two can be compared.

In the generalized vertex cover problem, every vertex has a cost, and every edge has a cost that depends on how many of its two ends are chosen. The goal is to choose vertices so that the total cost is as small as possible.

## How it works

1. `popGen()` makes a random first population.
2. `common_cross()` makes two new solutions from two parents. It keeps every vertex on which the parents agree.
3. `ITNS()` looks at the solutions that differ in one vertex and moves to one of them.
4. The best solution found is kept.

## Run it

```bash
g++ -O2 -std=c++14 -o hma main.cpp
./hma
```

The program reads the file name of the dataset from `input.txt`. It runs 20 times and prints the best cost after each run. Big datasets take a long time: one run stops after 2,000 generations or one hour.

## Dataset format

```
<vertices> <edges>
<u> <v> <d0> <d1> <d2>      one line for each edge
<vertex> <cost>             one line for each vertex
```

`d0`, `d1` and `d2` are the cost of an edge when none, one or both of its ends are chosen.

More datasets are in [dataset](https://github.com/Arifimran1/dataset).

## Author

Imran Arif, [github.com/Arifimran1](https://github.com/Arifimran1)
