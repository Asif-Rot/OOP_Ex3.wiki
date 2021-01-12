## Here we will show the comparisons we performed between this project, our last project and NetworkX package

_The comparisons below were tested on:_

* Processor: Intel® Core™ i5-8265U Quad Core Processor, 6M Cache, 1.6 GHz up to 3.9 GHz

* RAM Memory: 8GB

* OS: Windows 10 Pro

### First, we performed comparisons over connected_componenet algorithm:

| connected component   | python | java |
|-----------------------|--------|------|
| G_10_80_1.json        | 0.00   | 0.00 |
| G_100_800_1.json      | 0.00   | 0.00 |
| G_1000_8000_1.json    | 0.004  | 0.02 |
| G_10000_80000_1.json  | 0.0869 | 0.17 |
| G_20000_160000_1.json | 0.1799 | 0.29 |
| G_30000_240000_1.json | 0.268  | 0.27 |

![](https://i.ibb.co/BzH1X1P/connected-component.png)

### Second, we performed comparisons over connected_componenets algorithm:

| connected components  | python | java | networkX |
|-----------------------|--------|------|----------|
| G_10_80_1.json        | 0.00   | 0.00 | 0        |
| G_100_800_1.json      | 0.00   | 0.00 | 0        |
| G_1000_8000_1.json    | 0.00   | 0.02 | 0        |
| G_10000_80000_1.json  | 0.09   | 0.17 | 0        |
| G_20000_160000_1.json | 0.18   | 0.29 | 0        |
| G_30000_240000_1.json | 0.27   | 0.27 | 0        |

![](https://i.ibb.co/4tgX9Hb/connected-components.png)

### At last, we performed comparisons over shortest_path algorithm:

| shortest path         | python | java   | networkX |
|-----------------------|--------|--------|----------|
| G_10_80_1.json        | 0.0000 | 0.0019 | 0        |
| G_100_800_1.json      | 0.0039 | 0.002  | 0        |
| G_1000_8000_1.json    | 0.0797 | 0.0291 | 0        |
| G_10000_80000_1.json  | 1.5356 | 0.2308 | 0        |
| G_20000_160000_1.json | 3.2947 | 0.2838 | 0        |
| G_30000_240000_1.json | 4.7575 | 0.2037 | 0.0009   |

![](https://i.ibb.co/sCW3vgc/Shortest-Path.png)