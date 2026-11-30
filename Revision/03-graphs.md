# Graphs — Revision Notes

## Building the graph (adjacency list) from the input

```python
from collections import defaultdict

graph = defaultdict(list)
```

**1. Edge list, undirected** (`edges = [[a, b], ...]`): add both ways.

```python
for a, b in edges:
    graph[a].append(b)
    graph[b].append(a)
```

**2. Edge list, directed** (`a -> b`): add one way only.

```python
for a, b in edges:
    graph[a].append(b)
```

If the question says "`b` must come before `a`" (prerequisites), the edge is `b -> a`, so read the pair carefully before you add it.

**3. Weighted edge list** (`edges = [[a, b, w], ...]`): store the weight with the neighbour.

```python
for a, b, w in edges:
    graph[a].append((b, w))
    graph[b].append((a, w))     # only if undirected
```

**4. Adjacency matrix** (`isConnected[i][j] == 1`):

```python
n = len(isConnected)
for i in range(n):
    for j in range(i + 1, n):
        if isConnected[i][j] == 1:
            graph[i].append(j)
            graph[j].append(i)
```

**5. Grid / matrix:** no need to build anything. The neighbours are the 4 (or 8) cells around, so use the `directions` list (see DFS and BFS below).

- **Check first:** are the nodes numbered `0..n-1` or `1..n`? (a `1..n` graph needs arrays of size `n + 1`.)
- **Check first:** directed or undirected?
- Building the adjacency list costs **O(V + E)** time and space (from a matrix: O(V²) time).

## DFS

### General template for DFS (grid)

```python
def dfs(r: int, c: int) -> None:
            # Base case: Out of bounds or encountered water '0'
            if not (0 <= r < rows and 0 <= c < columns) or grid[r][c] == "0":
                return

            # Mark cell as visited by sinking it to '0'
            grid[r][c] = "0"

            # Traverse all 4 adjacent directions
            dfs(r, c + 1)  # Right
            dfs(r, c - 1)  # Left
            dfs(r + 1, c)  # Down
            dfs(r - 1, c)  # Up

        for i in range(rows):
            for j in range(columns):
                if grid[i][j] == "1":
                    dfs(i, j)
                    count += 1
```

- **Base case:** stop if the cell is out of bounds or is water (`"0"`).
- **Mark visited:** change the cell to `"0"` so we never visit it again.
- **Visit the 4 neighbours:** right, left, down, up.
- **Outer loop:** go through every cell. Each time we find an unvisited `"1"`, start a DFS from it and add 1 to `count`.

### General base case for DFS

While doing DFS there should be a `return` (base case). The general one:

```python
if not (0 <= r < m and 0 <= c < n) or (r, c) in visited or matrix[r][c] != 1:
    return
```

- `1` is the element we are searching for.
- Out of bounds, already visited, or not the element we want: stop.

### Example: Making A Large Island

```python
class Solution:
    def largestIsland(self, grid: List[List[int]]) -> int:
        n = len(grid)
        island_sizes = {}
        area_id = 2

        def dfs(r,c,area_id):
            if r<0 or r>=n or c<0 or c>=n or grid[r][c] != 1:
                return 0
            
            grid[r][c] = area_id
            size = 1

            for dr,dc in [(-1,0),(1,0),(0,-1),(0,1)]:
                size = size + dfs(r+dr,c+dc,area_id)
            return size

        for i in range(n):
            for j in range(n):
                if grid[i][j] == 1:
                    size = dfs(i,j,area_id)
                    island_sizes[area_id] = size
                    area_id = area_id + 1

        if not island_sizes:
            max_area = 0
        else:
            max_area = max(island_sizes.values())


        for i in range(n):
            for j in range(n):
                adjacent_areas = set()
                if grid[i][j] == 0:
                    for dr,dc in [(1,0),(-1,0),(0,1),(0,-1)]:
                        if (0 <= i+dr < n and 0 <= j+dc < n) and grid[i+dr][j+dc] > 1:
                            adjacent_areas.add(grid[i+dr][j+dc])
                    
                    possible_area = 1 + sum(island_sizes[i_id] for i_id in adjacent_areas)

                    max_area = max(max_area,possible_area)
        return max_area
```

- **Step 1:** DFS every island and give it an id (`2, 3, 4, ...`) by writing the id into the grid. Save the size of each island in `island_sizes`. The id also works as the visited mark.
- **Step 2:** for every `0` cell, look at its 4 neighbours and collect the **different** island ids in a `set` (so the same island is not counted twice).
- Flipping this `0` to `1` gives `1 + sum of the sizes` of those islands. Keep the max.
- `max_area` starts as the biggest existing island, which covers a grid with no `0` at all.

## BFS

### General template for multi-source BFS (grid, level by level)

```python
from collections import deque

rows = len(grid)
columns = len(grid[0])

queue = deque()
directions = [(1, 0), (-1, 0), (0, 1), (0, -1)]

# Step 1: Put ALL the starting cells (sources) in the queue
for i in range(rows):
    for j in range(columns):
        if grid[i][j] == SOURCE:
            queue.append((i, j))

time = 0

# Step 2: Level-by-level BFS
while queue:
    time += 1

    # Process every cell of the current level
    for _ in range(len(queue)):
        r, c = queue.popleft()

        for dr, dc in directions:
            nr, nc = r + dr, c + dc

            # If the neighbour is within bounds and can be visited
            if (
                0 <= nr < rows
                and 0 <= nc < columns
                and grid[nr][nc] == CAN_VISIT
            ):
                grid[nr][nc] = VISITED   # mark visited
                queue.append((nr, nc))   # next level
```

- **Multi-source:** put **all** the starting cells in the queue at the start (not just one), so they all spread at the same time.
- **Level by level:** `for _ in range(len(queue))` processes exactly one level (one minute / one step) before `time += 1` counts the next one.
- **Mark visited** when you add a cell to the queue, so it is never added twice.
- The parts that change per problem: `SOURCE`, `CAN_VISIT`, `VISITED`, and what you return at the end.

## Topological Sort (BFS / Kahn's algorithm)

### General template

```python
from collections import defaultdict, deque

# Build adjacency list and indegree tracker
graph = defaultdict(list)
indegree = [0] * n

# Populate directed edges v -> u (v must come before u)
for u, v in edges:
    graph[v].append(u)
    indegree[u] += 1

# Enqueue all nodes with 0 indegree (nothing needed before them)
queue = deque()
for i in range(n):
    if indegree[i] == 0:
        queue.append(i)

processed = 0

while queue:
    node = queue.popleft()
    processed += 1

    # Decrement indegree for all nodes that depend on 'node'
    for neighbor in graph[node]:
        indegree[neighbor] -= 1

        # If all its prerequisites are done, enqueue it
        if indegree[neighbor] == 0:
            queue.append(neighbor)

# If processed == n, a valid ordering exists (no cycle)
return processed == n
```

- **Indegree** = number of things that must come before a node.
- Start with all nodes that have indegree `0`.
- Each time a node is processed, reduce the indegree of its neighbours. When one reaches `0`, add it to the queue.
- If `processed == n`, there is no cycle. If not, there is a cycle.

## Union Find

### Full code (Number of Provinces)

```python
class Solution:
    def findCircleNum(self, isConnected: List[List[int]]) -> int:

        n = len(isConnected)
        edges = []

        for i in range(n):
            for j in range(i+1,n):
                if isConnected[i][j] == 1:
                    edges.append([i+1,j+1])

        provinces = n

        parent = [i for i in range(n+1)]

        def find(i):
            if parent[i] == i:
                return i
            parent[i] = find(parent[i])
            return parent[i]

        def union(u,v):
            root_u = find(u)
            root_v = find(v)

            if root_u == root_v:
                return False

            parent[root_u] = root_v

            return True

        for u,v in edges:
            if union(u,v):
                provinces -= 1
        
        return provinces
```

- `parent[i]` = the parent of node `i`. At the start every node is its own parent (its own group).
- `find(i)` = the root (leader) of the group of `i`. Path compression: point `i` straight to the root, so the next `find` is fast.
- `union(u, v)` = join the groups of `u` and `v`. Return `False` if they were already in the same group, `True` if we joined two different groups.
- Start with `provinces = n`. Each successful `union` joins two groups, so subtract 1.

### Complexity of Union Find

- **Time (for `n` operations):**
  - With **path compression only** (the code above): **O(n log n)**.
  - With path compression **and union by rank / size**: **O(n · α(n))**, where `α` is the inverse Ackermann function. It grows so slowly that it is effectively a constant, so this is almost **O(n)**.
- **Space:** **O(V)** for the `parent` array.

## Minimum Spanning Tree (Kruskal's)

### Example: Min Cost to Connect All Points

```python
class Solution:
    def minCostConnectPoints(self, points: List[List[int]]) -> int:
        n = len(points)
        
        # 1. Build all possible edges: (manhattan_distance, u, v)
        edges = []
        for i in range(n):
            for j in range(i + 1, n):
                dist = abs(points[i][0] - points[j][0]) + abs(points[i][1] - points[j][1])
                edges.append((dist, i, j))
        
        # 2. Sort edges by distance in ascending order
        edges.sort()
        
        # 3. Union-Find setup with Path Compression only
        parent = list(range(n))
        
        def find(i: int) -> int:
            if parent[i] != i:
                parent[i] = find(parent[i])
            return parent[i]
            
        def union(i: int, j: int) -> bool:
            root_i = find(i)
            root_j = find(j)
            
            if root_i == root_j:
                return False  # Already connected
                
            parent[root_j] = root_i
            return True

        # 4. Greedily pick the smallest edges until we have n - 1 edges
        total_cost = 0
        edges_used = 0
        
        for dist, u, v in edges:
            if union(u, v):
                total_cost += dist
                edges_used += 1
                if edges_used == n - 1:
                    break
                    
        return total_cost
```

- **Idea:** connect all the points with the **smallest total cost**. This is a minimum spanning tree (MST), solved with Kruskal's algorithm.
- Build **all** the edges `(distance, u, v)` and **sort** them, smallest first.
- Go through the edges in order. Use **Union Find** to take an edge only if it joins two different groups (`union` returns `True`). If it returns `False`, the edge would make a cycle, so skip it.
- **Stop at `n - 1` edges.** That is enough to connect `n` points.

## Dijkstra's algorithm: min-heap or max-heap

(Example: LeetCode 1631, Path With Minimum Effort.)

- Use a **min-heap** when you want to **minimize** the cost of a path:
  - the **sum** of edge weights,
  - a **bottleneck** edge: `max(curr_cost, edge_cost)`,
  - the minimum **arrival time**.
- Use a **max-heap** when you want to **maximize** the value of a path:
  - the **widest bottleneck**: `min(curr_cost, edge_cost)`,
  - the **highest probability**.
  - In Python, `heapq` is only a min-heap, so **negate the values** to get a max-heap.
- Why it works: we always expand the **best current candidate first**. So once a node is popped from the heap, its answer is **optimal**.

### Template (Path With Minimum Effort)

```python
import heapq


class Solution:
    def minimumEffortPath(self, heights: list[list[int]]) -> int:

        rows = len(heights)
        cols = len(heights[0])

        visited = set()

        directions = [(0,1),(0,-1),(1,0),(-1,0)]

        min_heap = [(0,0,0)]   # (cost so far, row, col)

        while min_heap:
            e,r,c = heapq.heappop(min_heap)

            if (r,c) in visited:
                continue

            visited.add((r,c))

            if r == rows - 1 and c == cols - 1:
                return e

            for dr,dc in directions:
                nr,nc = r + dr,c + dc
                if 0 <= nr < rows and 0 <= nc < cols and (nr, nc) not in visited:
                    effort = abs(heights[nr][nc] - heights[r][c])
                    new_effort = max(e,effort)
                    heapq.heappush(min_heap,(new_effort,nr,nc))

        return 0
```

- The heap holds `(cost so far, row, col)`. The smallest cost is popped first.
- **Skip if already visited:** a node can be pushed many times, but only its first pop (the cheapest) counts.
- **Mark visited when popped**, not when pushed.
- **Return when the target is popped:** its cost is already the best.
- The line that changes per problem is the cost update. Here it is `max(e, effort)` (bottleneck). For a plain shortest path it is `e + edge_weight`.

## Bellman-Ford

### Example (Cheapest Flights Within K Stops)

```python
class Solution:
    def findCheapestPrice(self, n: int, flights: list[list[int]], src: int, dst: int, k: int) -> int:
        prices = [float('inf')] * n
        prices[src] = 0

        # Relax edges exactly k + 1 times
        for _ in range(k + 1):
            temp = list(prices)
            for u, v, price in flights:
                if prices[u] == float('inf'):
                    continue
                if prices[u] + price < temp[v]:
                    temp[v] = prices[u] + price
            prices = temp

        return prices[dst] if prices[dst] != float('inf') else -1
```

- `prices[i]` = the cheapest cost found so far to reach node `i`. Start with `inf`, and `0` for the source.
- **Relax** an edge `u -> v`: if going through `u` is cheaper than the current price of `v`, update `v`.
- Each round relaxes **all** the edges. After round `i`, we know the best price using at most `i` edges.
- `k` stops means `k + 1` edges, so we do `k + 1` rounds.
- `temp` is a copy: in a round, read from `prices` (the last round) and write to `temp`. This way a round only moves **one** more edge, not several.
- Skip `u` if its price is still `inf` (not reachable yet).
- If `dst` is still `inf` at the end, it can't be reached, so return `-1`.

## Visited set: when it is not needed

- Some problems already have their **own tracker** that does the job of a visited set. Then a separate `visited` set is **not needed**:
  - **Bipartite:** the colour array (a node with a colour has been visited).
  - **Union Find:** the `parent` array.
  - **Topological Sort:** the `indegree` array (a node is only processed when its indegree reaches `0`, so it is processed once).

## Complexity (important)

When the input is an **adjacency list**:

- **Time:** O(V + E). Every vertex is visited once, and every edge is looked at once (twice in an undirected graph, which is still O(E)).
- **Space:**
  - **O(V + E)** if we **construct a new graph** (for example, build an adjacency list from an edge list).
  - **O(V)** otherwise. This is only the extra space: the `visited` set plus the recursion stack (DFS) or the queue (BFS). The input graph itself is not counted.

### Possible time and space complexities

`V` = vertices, `E` = edges, `r × c` = grid. Space means extra space.

| Algorithm / case | Time | Space |
| --- | --- | --- |
| Build an adjacency list from an edge list | O(V + E) | O(V + E) |
| Build an adjacency list from a matrix | O(V²) | O(V + E) |
| DFS / BFS on an adjacency list | O(V + E) | O(V) (visited plus stack or queue) |
| DFS / BFS on a grid | O(r · c) | O(r · c) worst case |
| Traversal when the input is an adjacency matrix | O(V²) | O(V) |
| Topological sort (Kahn's) | O(V + E) | O(V) (indegree and queue) |
| Cycle detection / bipartite check | O(V + E) | O(V) |
| Union Find (n operations) | O(n log n) with path compression only; O(n · α(n)) with union by rank too | O(V) |
| Kruskal (MST) | O(E log E), which is O(E log V), because the sort dominates | O(V + E) for the sorted edges plus O(V) for `parent` |
| Prim (MST, with a heap) | O(E log V) | O(V + E) |
| Dijkstra (with a heap) | O((V + E) log V), usually written O(E log V) | O(V + E) (the heap can hold up to E entries) |
| Dijkstra on a grid | O(r · c · log(r · c)) | O(r · c) |
| Bellman-Ford | O(V · E) | O(V) |
| Bellman-Ford limited to k edges (Cheapest Flights) | O(k · E) | O(V) |
| Floyd-Warshall (all pairs) | O(V³) | O(V²) |

- **Dense graph:** `E` can be up to V², so O(V + E) becomes O(V²). In Min Cost to Connect All Points, every pair of points is an edge, so Kruskal costs O(n² log n) time and O(n²) space.
- **Grid:** `V = r · c` and `E` is about 4 · r · c, so everything becomes O(r · c) (with a log factor if you use a heap).
- **Dijkstra** does not work with negative edge weights. Bellman-Ford does.
