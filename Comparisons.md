Welcome to the OOP_Ex3 wiki!


# Here we will show the comparisons we performed between this project, our last project and NetworkX package

First, we performed comparisons over connected_componenet algorithm and connected_componenets algorithm:

| Graph                 | algorithm            | python          | java   | networkX |
|-----------------------|----------------------|-----------------|--------|----------|
|                       |                      | Time in seconds |        |          |
| G_10_80_1.json        | connected component  | 0.0             | 0.0004 | 0        |
|                       | connected components | 0.0             |        |          |
| G_100_800_1.json      | connected component  | 0.0029          | 0.0016 | 0        |
|                       | connected components | 0.0029          |        |          |
| G_1000_8000_1.json    | connected component  | 0.3769          | 0.018  | 0        |
|                       | connected components | 0.1795          |        |          |
| G_10000_80000_1.json  | connected component  | 20.3829         | 0.168  | 0        |
|                       | connected components | 17.9517         |        |          |
| G_20000_160000_1.json | connected component  | 80.4905         | 0.291  | 0        |
|                       | connected components | 323.5540        |        |          |
| G_30000_240000_1.json | connected component  | 188.0609        | 0.265  | 0        |
|                       | connected components | 2047.8583       |        |          |


After that, we performed comparisons over shortest_path algorithm:

 | Graph                 | algorithm     | python          | java   | networkX |
|-----------------------|---------------|-----------------|--------|----------|
|                       |               | Time in seconds |        |          |
| G_10_80_1.json        | shortest path | 0.0000          | 0.0019 | 0        |
|                       |               |                 |        |          |
| G_100_800_1.json      |               | 0.0039          | 0.002  | 0        |
|                       |               |                 |        |          |
| G_1000_8000_1.json    |               | 0.0797          | 0.0291 | 0        |
|                       |               |                 |        |          |
| G_10000_80000_1.json  |               | 1.5356          | 0.2308 | 0        |
|                       |               |                 |        |          |
| G_20000_160000_1.json |               | 3.2947          | 0.2838 | 0        |
|                       |               |                 |        |          |
| G_30000_240000_1.json |               | 4.7575          | 0.2037 | 0.0009   |
|                       |               |                 |        |          |