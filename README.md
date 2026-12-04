# Graph Placement

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/andrii-chyrva/graph-placement/blob/main/graph_placement.ipynb)

Graph Placement finds the most central point of a weighted graph. You give it a set of nodes, the edges between them and a weight on every edge, choose how much the farthest nodes should matter, and it finds the point P that is best connected to the whole graph.

The weights can stand for anything that adds up along a path, such as distance, time, cost or delay. That means the same tool works for a edge map, a computer network, a delivery system or a network of people. The app draws the graph as nodes and edges, but they can represent any nodes and edges.

[Try it live in your browser](https://andrii-chyrva.github.io/graph-placement/app/)

## How it works

The point P does not have to sit on a node. It can also sit anywhere along an edge, part of the way between two nodes. From P to every node the tool takes the cheapest path through the graph, found with Dijkstra's algorithm. In graphs where only the nodes themselves make sense, you can simply compare the scores of the nodes.

Every possible position for P gets a score

S = (cost to node 1)^k + (cost to node 2)^k + … + (cost to the last node)^k

and the position with the smallest score wins.

The number k decides what "best" means.

1. With k = 1 every unit of cost counts the same, so P keeps the total as small as possible.
2. With a bigger k large costs count much more than small ones, so P moves towards the nodes that are hardest to reach.
3. As k grows towards infinity only the single largest cost matters.

A quick example. Two possible positions both have a total cost of 8 to two nodes. The first position costs 6 and 2, the second costs 4 and 4. With k = 1 they tie at 8. With k = 2 the balanced position wins, because 6² + 2² = 40 while 4² + 4² = 32.

## Example result

![How the best position moves as k grows](plot.png)

On the example graph from my essay, with 8 nodes and 11 edges, the best position stays exactly at node C while k is below about 4.47. Above that value the farthest nodes, especially D, pull P off C and along the edge from C towards E, and it keeps moving further as k grows.

## What the code does
1. Finds all shortest distances with my own implementation of Dijkstra's algorithm.
2. Scores every node and every point along a edge.
3. Finds the critical value k_c where the best position starts to leave node C, using Newton's method.
4. Plots how the best position moves as k grows from 1 to 20.
5. Checks all 11 edges to confirm which one contains the optimum.

## Results
| k | Best position |
|---|---|
| below 4.468 | exactly at node C |
| 4.468 (k_c) | starts moving from C towards E |
| 5 | on edge CE, 0.081 from C |
| 10 | on edge CE, 0.388 from C |
| 20 | on edge CE, 0.512 from C |

- The code reproduces every hand calculation in my essay, including k_c = 4.468056562 to 9 decimal places. The last Newton residual is smaller than in the essay because the essay rounded at each step.
- In the essay I chose edge CE by reasoning. The code checks all 11 edges for k = 1 to 20 and confirms CE always contains the optimum.

## Interactive app
Build your own edge network and find the best spot yourself: everything is in [`app/`](app/).
**Try it at:** https://andrii-chyrva.github.io/graph-placement/app/

![Graph Placement app](app/screenshot.png)

## Run it
Open `graph_placement.ipynb` in Google Colab, then click Runtime → Run all.

## Background
This started as my IB Mathematics Extended Essay. My original idea was pursuit: how a drone could track and reach a moving target through a edge network. Once I started researching it, the maths turned out to be far beyond my level, because as the target is moving, the shortest route is changing. Before starting the essay, my teacher recommended those who were doing the EE in math, to not go too much out of syllabus. So I kept the core of the idea, shortest paths on weighted graphs, and turned it into a problem I could solve fully, which is where to place a fixed point so it serves the whole network best.

## How it was built
Python (NumPy, Matplotlib). Written with guidance from an AI assistant. I ran every step myself and checked it against my own hand calculations.

Andrii Chyrva · 2026
