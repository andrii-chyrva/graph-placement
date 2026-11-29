# Optimal Placement on a Weighted Graph

**Where should you build one ambulance station so it can reach every town in a region?**
This project answers that for a small road network, and shows how the answer changes depending on what you mean by "best".

## The problem in plain words
- **The map:** 8 towns (A to H) connected by 11 roads, each with a length (think kilometres). In maths this is a *weighted graph*: towns are *nodes*, roads are *edges*, lengths are *weights*.
- **The station:** we place one facility, called **P**. It can go in a town or anywhere along a road.
- **Travel:** from P to each town, the ambulance takes the shortest route along the roads. These routes are found with *Dijkstra's algorithm*.
- **What counts as "best"?** Two sensible goals pull in different directions:
  - keep the **total** travel to all towns as small as possible, or
  - make sure **no town is left too far away**, even if the total gets a bit bigger.

## The score, and the dial k
Every possible position for P gets a score:

S = (distance to A)^k + (distance to B)^k + … + (distance to H)^k

The position with the **smallest score** wins. The power **k** works like a dial between the two goals:
- **k = 1:** every kilometre counts the same, so P simply minimises the total distance.
- **Bigger k:** long trips are punished much more than short ones, so P moves to protect the towns that are far away.
- **k → ∞:** only the single longest trip matters.

**Example:** two possible spots, each 8 km in total from two towns. Spot 1 is 6 km and 2 km away, spot 2 is 4 km and 4 km away.
- With k = 1 they tie: 6 + 2 = 8 and 4 + 4 = 8.
- With k = 2 the balanced spot wins: 6² + 2² = 40, but 4² + 4² = 32.

## The result in one picture
![Where the optimal point sits as k grows](plot.png)

For small k, the best spot is exactly **town C**. Once k passes **≈ 4.47**, the far-away towns (especially D) matter enough to pull P off the town and along the road from C towards E. The bigger k gets, the further it moves.

## What the code does
1. Finds all shortest distances with my own implementation of Dijkstra's algorithm.
2. Scores every town and every point along a road.
3. Finds the critical value k_c where the best position starts to leave town C, using Newton's method.
4. Plots how the best position moves as k grows from 1 to 20.
5. Checks all 11 roads to confirm which one contains the optimum.

## Results
| k | Best position |
|---|---|
| below 4.468 | exactly at town C |
| 4.468 (k_c) | starts moving from C towards E |
| 5 | on road CE, 0.081 from C |
| 10 | on road CE, 0.388 from C |
| 20 | on road CE, 0.512 from C |

- The code reproduces every hand calculation in my essay, including k_c = 4.468056562 to 9 decimal places. The last Newton residual is smaller than in the essay because the essay rounded at each step.
- In the essay I chose road CE by reasoning. The code checks all 11 roads for k = 1 to 20 and confirms CE always contains the optimum.

## Interactive app
Build your own road network and find the best spot yourself: everything is in [`app/`](app/).
**Try it at:** https://andrii-chyrva.github.io/graph-placement/app/

![Graph Placement app](app/screenshot.png)

## Run it
Open `graph_placement.ipynb` in Google Colab, then click Runtime → Run all.

## Background
This started as my IB Mathematics Extended Essay. My original idea was pursuit: how a drone could track and reach a moving target through a road network. Once I started researching it, the maths turned out to be far beyond my level, because as the target is moving, the shortest route is changing. Before starting the essay, my teacher recommended those who were doing the EE in math, to not go too much out of syllabus. So I kept the core of the idea, shortest paths on weighted graphs, and turned it into a problem I could solve fully, which is where to place a fixed point so it serves the whole network best.

## How it was built
Python (NumPy, Matplotlib). Written with guidance from an AI assistant. I ran every step myself and checked it against my own hand calculations.

Andrii Chyrva · 2026
