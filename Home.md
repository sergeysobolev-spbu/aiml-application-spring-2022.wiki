Welcome to the aiml-application-spring-2022 wiki!

# Teams (AKA Pairs)

1. Alexander & Maria
2. Danil & Alina R.
3. Elena & Alina K.
4. Daria N. & Nebras

# Assignments

All teams shall implement TSP (Travelling Salesman Problem) solution in Python using different methods

* Team 1: neural networks
* Team 2: mixed-integer linear programming (MILP) 
* Team 3: simulated annealing
* Team 4: genetic algorithm


# Interface

## Input

Nodes are defined by their coordinates (X, Y)

Inputs are defined as a text file with the following format

Line 1: number of nodes 

Line 2 - N: node coordinate - X Y (one node per line).

## Example

The text below represents 15 nodes input

```
15
27 68
30 48
43 67
58 48
58 27
37 69
38 46
46 10
61 33
62 63
63 69
32 22
45 35
59 15
5 6
```

# Output

Text file with two lines:
Line 1: total distance; if the solution is optimal (1) or not (0)
Line 2: sequence of the solution route nodes 

Picture of the route

## Example

```
238.53 0
0 1 6 12 11 14 7 13 4 8 3 9 10 2 5
```