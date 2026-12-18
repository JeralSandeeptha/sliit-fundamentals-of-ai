# Symbolic AI vs. Search & Optimization

## Symbolic AI ("Glass Box" / GOFAI)

Uses explicit rules (IF-THEN), ontologies, and logic rather than learning from training data.

**Strengths**: Transparent, auditable, and explainable.

**Weaknesses**: Brittle on unfamiliar cases and suffers from the knowledge acquisition bottleneck (hard to encode every rule).

<br/>

## Search Algorithms (Finding a path when rules and goal are known)

**BFS (Breadth-First Search)**: Explores level by level; guaranteed shortest path, but high memory/time cost in large spaces.

**DFS (Depth-First Search)**: Goes deep along a branch first; lower memory usage, but can get stuck in deep/infinite branches and does not guarantee the shortest path.

**$A^*$ Search (Informed)**: Uses $f(n) = g(n) + h(n)$, where $g(n)$ is exact cost from start to node $n$ and $h(n)$ is the heuristic estimate from $n$ to the goal.

<br/>

## Optimization (Finding the best state/configuration)

**Hill Climbing**: Greedy local improvements; can get trapped in a local maximum.

**Simulated Annealing**: Allows occasional worse ("downhill") moves early on to escape local maxima before settling down.

**Genetic Algorithms (GA)**: Evolves candidate solutions across generations using selection, crossover, and mutation.
