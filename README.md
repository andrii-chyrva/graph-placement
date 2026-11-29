# Optimal Placement on a Weighted Graph

Where should you place one facility (say, an ambulance station) on a road network so it serves every town, and how does the answer change when far-away towns matter more?

![Where the optimal point sits as k grows](plot.png)

## The idea
- The road network is a weighted graph: 8 towns (nodes), 11 roads (edges) with lengths.
- The facility P can sit on a town or anywhere along a road.
- Its score is S = Σ D(P, N)^k: the shortest distance to every town, raised to the power k. The bigger k is, the more far-away towns count.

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
Download `app/index.html` and open it in any browser.

![Graph Placement app](app/screenshot.png)

## Run it
Open `graph_placement.ipynb` in Google Colab, then click Runtime → Run all.

## Background
This started as my IB Mathematics Extended Essay. My original idea was pursuit: how a drone could track and reach a moving target through a road network. Once I started researching it, the maths turned out to be far beyond my level, because as the target is moving, the shortest route is changing. Before starting the essay, my teacher recommended those who were doing the EE in math, to not go too much out of syllabus. So I kept the core of the idea, shortest paths on weighted graphs, and turned it into a problem I could solve fully, which is where to place a fixed point so it serves the whole network best.

## How it was built
Python (NumPy, Matplotlib). Written with step-by-step guidance from an AI assistant (Claude). I ran every step myself and checked it against my own hand calculations.

Andrii Chyrva · 2026
