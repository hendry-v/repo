Program 1: Stack using Array
Sample input / practice values:
size 3 → menu: 1 then 10, 1 then 20, 4 (display), 2 (pop), 5 (exit)
How to enter: Enter stack size first. Then enter menu choices: 1 = Push, 2 = Pop, 3 = Peek, 4 = Display, 5 = Exit. After choosing Push, enter the value.
Python code 
# Stack using Array
 
MAX = int(input("Enter stack size: "))
stack = [0] * MAX
top = -1
 
 
def push(x):
    global top
    if top == MAX - 1:
        print("Stack Overflow")
        return
    top += 1
    stack[top] = x
 
 
def pop():
    global top
    if top == -1:
        print("Stack Underflow")
        return
    print("Popped:", stack[top])
    top -= 1
 
 
def peek():
    if top == -1:
        print("Stack is empty")
    else:
        print("Top element:", stack[top])
 
 
def display():
    if top == -1:
        print("Stack is empty")
        return
    print("Stack (top to bottom):", end=" ")
    for i in range(top, -1, -1):
        print(stack[i], end=" ")
    print()
 
 
while True:
    ch = int(input("\n1.Push  2.Pop  3.Peek  4.Display  5.Exit\nEnter choice: "))
    if ch == 1:
        push(int(input("Enter value: ")))
    elif ch == 2:
        pop()
    elif ch == 3:
        peek()
    elif ch == 4:
        display()
    elif ch == 5:
        break
    else:
        print("Invalid choice")

 Program 2: Stack using Linked List
Sample input / practice values:
menu: 1 then 10, 1 then 20, 4 (display), 2 (pop), 5 (exit)
How to enter: Use the same menu sequence as Program 1. After choosing Push, enter the value.
Python code 
# Stack using Linked List
 
class Node:
    def __init__(self, data):
        self.data = data
        self.next = None
 
 
top = None          # top of stack = head of the list
 
 
def push(x):
    global top
    n = Node(x)
    n.next = top    # new node points to old top
    top = n
 
 
def pop():
    global top
    if top is None:
        print("Stack Underflow")
        return
    print("Popped:", top.data)
    top = top.next
 
 
def peek():
    if top is None:
        print("Stack is empty")
    else:
        print("Top element:", top.data)
 
 
def display():
    if top is None:
        print("Stack is empty")
        return
    t = top
    print("Stack (top to bottom):", end=" ")
    while t is not None:
        print(t.data, end=" ")
        t = t.next
    print()
 
 
while True:
    ch = int(input("\n1.Push  2.Pop  3.Peek  4.Display  5.Exit\nEnter choice: "))
    if ch == 1:
        push(int(input("Enter value: ")))
    elif ch == 2:
        pop()
    elif ch == 3:
        peek()
    elif ch == 4:
        display()
    elif ch == 5:
        break
    else:
        print("Invalid choice")

 Program 3: Queue using Array (Circular Queue)
Sample input / practice values:
size 3 → menu: 1 then 10, 1 then 20, 3 (display), 2 (dequeue), 4 (exit)
How to enter: Enter queue size first. Then: 1 = Enqueue, 2 = Dequeue, 3 = Display, 4 = Exit. After choosing Enqueue, enter the value.
Python code (copy everything below):
# Queue using Array (Circular Queue)
 
MAX = int(input("Enter queue size: "))
q = [0] * MAX
front = 0
rear = -1
count = 0
 
 
def enqueue(x):
    global rear, count
    if count == MAX:
        print("Queue Overflow")
        return
    rear = (rear + 1) % MAX
    q[rear] = x
    count += 1
 
 
def dequeue():
    global front, count
    if count == 0:
        print("Queue Underflow")
        return
    print("Dequeued:", q[front])
    front = (front + 1) % MAX
    count -= 1
 
 
def display():
    if count == 0:
        print("Queue is empty")
        return
    print("Queue (front to rear):", end=" ")
    for i in range(count):
        print(q[(front + i) % MAX], end=" ")
    print()
 
 
while True:
    ch = int(input("\n1.Enqueue  2.Dequeue  3.Display  4.Exit\nEnter choice: "))
    if ch == 1:
        enqueue(int(input("Enter value: ")))
    elif ch == 2:
        dequeue()
    elif ch == 3:
        display()
    elif ch == 4:
        break
    else:
        print("Invalid choice")

 Program 4: Queue using Linked List
Sample input / practice values:
menu: 1 then 10, 1 then 20, 3 (display), 2 (dequeue), 4 (exit)
How to enter: Then: 1 = Enqueue, 2 = Dequeue, 3 = Display, 4 = Exit. After choosing Enqueue, enter the value.
Python code (copy everything below):
# Queue using Linked List
 
class Node:
    def __init__(self, data):
        self.data = data
        self.next = None
 
 
front = None        # delete from front
rear = None         # insert at rear
 
 
def enqueue(x):
    global front, rear
    n = Node(x)
    if rear is None:            # queue was empty
        front = rear = n
    else:
        rear.next = n
        rear = n
 
 
def dequeue():
    global front, rear
    if front is None:
        print("Queue Underflow")
        return
    print("Dequeued:", front.data)
    front = front.next
    if front is None:           # queue became empty
        rear = None
 
 
def display():
    if front is None:
        print("Queue is empty")
        return
    t = front
    print("Queue (front to rear):", end=" ")
    while t is not None:
        print(t.data, end=" ")
        t = t.next
    print()
 
 
while True:
    ch = int(input("\n1.Enqueue  2.Dequeue  3.Display  4.Exit\nEnter choice: "))
    if ch == 1:
        enqueue(int(input("Enter value: ")))
    elif ch == 2:
        dequeue()
    elif ch == 3:
        display()
    elif ch == 4:
        break
    else:
        print("Invalid choice")

 Program 5: Strassen's Matrix Multiplication (2 x 2)
Sample input / practice values:
A: 1 2 / 3 4,  B: 5 6 / 7 8  → result 19 22 / 43 50
How to enter: Enter matrix A one row at a time, then matrix B one row at a time. Enter two numbers per row, separated by a space.
Python code (copy everything below):
# Strassen's Matrix Multiplication (2 x 2, simplest version)
 
print("Enter matrix A (2 x 2), one row per line:")
a11, a12 = map(int, input().split())
a21, a22 = map(int, input().split())
 
print("Enter matrix B (2 x 2), one row per line:")
b11, b12 = map(int, input().split())
b21, b22 = map(int, input().split())
 
# ---------- THE 7 STRASSEN PRODUCTS ----------
m1 = (a11 + a22) * (b11 + b22)
m2 = (a21 + a22) * b11
m3 = a11 * (b12 - b22)
m4 = a22 * (b21 - b11)
m5 = (a11 + a12) * b22
m6 = (a21 - a11) * (b11 + b12)
m7 = (a12 - a22) * (b21 + b22)
 
# ---------- COMBINE INTO RESULT C ----------
c11 = m1 + m4 - m5 + m7
c12 = m3 + m5
c21 = m2 + m4
c22 = m1 - m2 + m3 + m6
 
print("Result C = A x B:")
print(c11, c12)
print(c21, c22)

 Program 6: Longest Common Subsequence (LCS)
Sample input / practice values:
AGGTAB → GXTXAYB  → LCS = GTAB (length 4)
How to enter: Enter the first string and then the second string when prompted.
Python code (copy everything below):
# Longest Common Subsequence (LCS) using Dynamic Programming
 
def lcs(X, Y):
    m, n = len(X), len(Y)
 
    # dp[i][j] = LCS length of first i chars of X and first j chars of Y
    dp = [[0] * (n + 1) for _ in range(m + 1)]
 
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            if X[i - 1] == Y[j - 1]:
                dp[i][j] = dp[i - 1][j - 1] + 1
            else:
                dp[i][j] = max(dp[i - 1][j], dp[i][j - 1])
 
    # ---------- BACKTRACK TO GET THE SUBSEQUENCE ----------
    result = ""
    i, j = m, n
 
    while i > 0 and j > 0:
        if X[i - 1] == Y[j - 1]:
            result = X[i - 1] + result
            i -= 1
            j -= 1
        elif dp[i - 1][j] >= dp[i][j - 1]:
            i -= 1
        else:
            j -= 1
 
    return dp[m][n], result
 
 
# ---------- MAIN PROGRAM ----------
X = input("Enter first string : ")
Y = input("Enter second string: ")
 
length, seq = lcs(X, Y)
 
print("LCS length:", length)
print("LCS string:", seq)

 Program 7: Searching: Linear Search and Binary Search
Sample input / practice values:
33 5 47 12 59 18 25 → 47
How to enter: Enter the list of numbers separated by spaces, then enter the number (key) to search.
Python code (copy everything below):
# Linear Search and Binary Search
 
# ---------- LINEAR SEARCH ----------
def linear_search(a, key):
    for i in range(len(a)):
        if a[i] == key:
            return i
 
    return -1
 
 
# ---------- BINARY SEARCH ----------
def binary_search(a, key):
    low, high = 0, len(a) - 1
 
    while low <= high:
        mid = (low + high) // 2
 
        if a[mid] == key:
            return mid
 
        elif key < a[mid]:
            high = mid - 1
 
        else:
            low = mid + 1
 
    return -1
 
 
# ---------- MAIN PROGRAM ----------
a = list(map(int, input("Enter elements (space separated): ").split()))
key = int(input("Enter key to search: "))
 
print("Linear search for", key, ": index", linear_search(a, key))
 
a.sort()                      # binary search needs a sorted list
print("Sorted list:", a)
print("Binary search for", key, ": index", binary_search(a, key))

 Program 8: Hashing: Separate Chaining
Sample input / practice values:
7 → 15 11 27 8 22 36 → 27
How to enter: Enter table size, then the keys separated by spaces, then the key to search.
Python code (copy everything below):
# Hash Table with Separate Chaining
 
SIZE = int(input("Enter table size: "))
 
 
# ---------- NODE CLASS ----------
class Node:
    def __init__(self, key):
        self.key = key
        self.next = None
 
 
# ---------- CREATE HASH TABLE ----------
table = [None] * SIZE
 
 
# ---------- HASH FUNCTION ----------
def h(key):
    return key % SIZE
 
 
# ---------- INSERT ----------
def insert(key):
    i = h(key)
    n = Node(key)
 
    n.next = table[i]
    table[i] = n
 
 
# ---------- SEARCH ----------
def search(key):
    t = table[h(key)]
 
    while t is not None:
        if t.key == key:
            return True
 
        t = t.next
 
    return False
 
 
# ---------- DISPLAY ----------
def display():
    for i in range(SIZE):
        print("[" + str(i) + "]:", end=" ")
 
        t = table[i]
 
        while t is not None:
            print(t.key, end=" -> ")
            t = t.next
 
        print("None")
 
 
# ---------- MAIN PROGRAM ----------
for k in map(int, input("Enter keys to insert (space separated): ").split()):
    insert(k)
 
display()
 
key = int(input("Enter key to search: "))
print("Search", key, ":", "Found" if search(key) else "Not found")

 Program 9: Hashing: Linear Probing (Open Addressing)
Sample input / practice values:
7 → 15 22 8 36 11 → 36
How to enter: Enter table size, then the keys separated by spaces, then the key to search.
Python code (copy everything below):
# Hash Table with Linear Probing (Open Addressing)
 
SIZE = int(input("Enter table size: "))
table = [-1] * SIZE
 
 
# ---------- INSERT ----------
def insert(key):
    i = key % SIZE
    tries = 0
 
    while table[i] != -1 and tries < SIZE:
        i = (i + 1) % SIZE
        tries += 1
 
    if tries == SIZE:
        print("Table full")
        return
 
    table[i] = key
 
 
# ---------- SEARCH ----------
def search(key):
    i = key % SIZE
 
    for _ in range(SIZE):
        if table[i] == key:
            return i
 
        if table[i] == -1:
            return -1
 
        i = (i + 1) % SIZE
 
    return -1
 
 
# ---------- MAIN PROGRAM ----------
for k in map(int, input("Enter keys to insert (space separated): ").split()):
    insert(k)
 
for i in range(SIZE):
    print("[" + str(i) + "] =", table[i])
 
key = int(input("Enter key to search: "))
print("Index of", key, ":", search(key))

 Program 10: Binary Search Tree (BST)
Sample input / practice values:
50 30 70 20 40 60 80 → search 60 → delete 50
How to enter: Enter the BST values separated by spaces. Follow the prompts for the search and delete operations.
Python code (copy everything below):
# Binary Search Tree (BST)
 
class Node:
    def __init__(self, key):
        self.key = key
        self.left = None
        self.right = None
 
 
# ---------- INSERT ----------
def insert(root, key):
    if root is None:
        return Node(key)
 
    if key < root.key:
        root.left = insert(root.left, key)
 
    elif key > root.key:
        root.right = insert(root.right, key)
 
    return root
 
 
# ---------- SEARCH ----------
def search(root, key):
    if root is None or root.key == key:
        return root
 
    if key < root.key:
        return search(root.left, key)
 
    return search(root.right, key)
 
 
# ---------- FIND MINIMUM NODE ----------
def min_node(root):
    while root.left is not None:
        root = root.left
 
    return root
 
 
# ---------- DELETE ----------
def delete(root, key):
    if root is None:
        return None
 
    if key < root.key:
        root.left = delete(root.left, key)
 
    elif key > root.key:
        root.right = delete(root.right, key)
 
    else:
        if root.left is None:
            return root.right
 
        if root.right is None:
            return root.left
 
        succ = min_node(root.right)
        root.key = succ.key
        root.right = delete(root.right, succ.key)
 
    return root
 
 
# ---------- INORDER ----------
def inorder(root):
    if root:
        inorder(root.left)
        print(root.key, end=" ")
        inorder(root.right)
 
 
# ---------- PREORDER ----------
def preorder(root):
    if root:
        print(root.key, end=" ")
        preorder(root.left)
        preorder(root.right)
 
 
# ---------- POSTORDER ----------
def postorder(root):
    if root:
        postorder(root.left)
        postorder(root.right)
        print(root.key, end=" ")
 
 
# ---------- HEIGHT ----------
def height(root):
    if root is None:
        return 0
 
    return 1 + max(height(root.left), height(root.right))
 
 
# ---------- MAIN PROGRAM ----------
root = None
 
for k in map(int, input("Enter keys to insert (space separated): ").split()):
    root = insert(root, k)
 
print("Inorder  :", end=" ")
inorder(root)
print()
 
print("Preorder :", end=" ")
preorder(root)
print()
 
print("Postorder:", end=" ")
postorder(root)
print()
 
print("Height:", height(root))
 
key = int(input("Enter key to search: "))
print("Search", key, ":", "Found" if search(root, key) else "Not found")
 
key = int(input("Enter key to delete: "))
root = delete(root, key)
 
print("After deleting", key, ", inorder:", end=" ")
inorder(root)
print()

 Program 11: Topological Sort (Kahn's Algorithm and DFS)
Sample input / practice values:
6 vertices, 6 edges: 5 2, 5 0, 4 0, 4 1, 2 3, 3 1
How to enter: Enter the number of vertices, number of directed edges, then each edge as u v on a separate line. An edge u v means u → v. Use a DAG (no directed cycle).
Python code (copy everything below):
# Topological Sort using Kahn's Algorithm and DFS
 
# ---------- KAHN'S ALGORITHM (BFS) ----------
def topo_kahn(n, edges):
    adj = [[] for _ in range(n)]
    indegree = [0] * n
 
    for u, v in edges:
        adj[u].append(v)
        indegree[v] += 1
 
    queue = [i for i in range(n) if indegree[i] == 0]
    head = 0
    order = []
 
    while head < len(queue):
        u = queue[head]
        head += 1
        order.append(u)
 
        for v in adj[u]:
            indegree[v] -= 1
 
            if indegree[v] == 0:
                queue.append(v)
 
    if len(order) != n:
        return None            # graph has a cycle
 
    return order
 
 
# ---------- TOPOLOGICAL SORT USING DFS ----------
def topo_dfs(n, edges):
    adj = [[] for _ in range(n)]
 
    for u, v in edges:
        adj[u].append(v)
 
    visited = [False] * n
    stack = []
 
    def dfs(u):
        visited[u] = True
 
        for v in adj[u]:
            if not visited[v]:
                dfs(v)
 
        stack.append(u)
 
    for i in range(n):
        if not visited[i]:
            dfs(i)
 
    return stack[::-1]
 
 
# ---------- MAIN PROGRAM ----------
n = int(input("Enter number of vertices (numbered 0 to n-1): "))
e = int(input("Enter number of edges: "))
 
edges = []
print("Enter each edge as: u v   (means u -> v)")
for _ in range(e):
    u, v = map(int, input().split())
    edges.append((u, v))
 
order = topo_kahn(n, edges)
 
if order is None:
    print("Graph has a cycle - no topological order")
else:
    print("Kahn's order:", order)
    print("DFS order   :", topo_dfs(n, edges))

 Program 12: Dijkstra's Shortest Path Algorithm
Sample input / practice values:
5 vertices, 6 edges: 0 1 4, 0 2 1, 1 3 1, 2 1 2, 2 3 5, 3 4 3 → source 0
How to enter: Enter number of vertices, number of directed edges, each edge as u v weight on a separate line, and finally the source vertex. Dijkstra requires non-negative weights.
Python code (copy everything below):
# Dijkstra's Shortest Path Algorithm
 
INF = 10**9
 
 
# ---------- DIJKSTRA ALGORITHM ----------
def dijkstra(graph, src):
    n = len(graph)
 
    dist = [INF] * n
    parent = [-1] * n
    visited = [False] * n
 
    dist[src] = 0
 
    for _ in range(n):
        u = -1
 
        for i in range(n):
            if not visited[i] and (u == -1 or dist[i] < dist[u]):
                u = i
 
        if dist[u] == INF:
            break
 
        visited[u] = True
 
        for v, w in graph[u]:
            if dist[u] + w < dist[v]:
                dist[v] = dist[u] + w
                parent[v] = u
 
    return dist, parent
 
 
# ---------- GET SHORTEST PATH ----------
def get_path(parent, target):
    path = []
 
    while target != -1:
        path.append(target)
        target = parent[target]
 
    return path[::-1]
 
 
# ---------- MAIN PROGRAM ----------
n = int(input("Enter number of vertices (numbered 0 to n-1): "))
e = int(input("Enter number of edges: "))
 
graph = [[] for _ in range(n)]
print("Enter each edge as: u v weight   (directed u -> v)")
for _ in range(e):
    u, v, w = map(int, input().split())
    graph[u].append((v, w))
 
src = int(input("Enter source vertex: "))
 
dist, parent = dijkstra(graph, src)
 
for i in range(n):
    if dist[i] == INF:
        print(src, "->", i, ": not reachable")
    else:
        print(src, "->", i, ": distance =", dist[i],
              ", path =", get_path(parent, i))

 Program 13: Minimum Spanning Tree: Prim's and Kruskal's
Sample input / practice values:
5 vertices, 7 edges: 0 1 2, 0 3 6, 1 2 3, 1 3 8, 1 4 5, 2 4 7, 3 4 9  → total 16
How to enter: Enter number of vertices, number of undirected edges, then each edge as u v weight on a separate line. Use a connected graph with positive weights for a complete MST.
Python code (copy everything below):
# Minimum Spanning Tree: Prim's and Kruskal's Algorithms
 
INF = 10**9
 
# ---------------- PRIM'S ALGORITHM ----------------
 
def prim(n, edges):
    g = [[0] * n for _ in range(n)]
 
    for u, v, w in edges:
        g[u][v] = w
        g[v][u] = w
 
    in_mst = [False] * n
    key = [INF] * n
    parent = [-1] * n
 
    key[0] = 0
 
    for _ in range(n):
        u = -1
 
        for i in range(n):
            if not in_mst[i] and (u == -1 or key[i] < key[u]):
                u = i
 
        if u == -1 or key[u] == INF:
            break
 
        in_mst[u] = True
 
        for v in range(n):
            if g[u][v] != 0 and not in_mst[v] and g[u][v] < key[v]:
                key[v] = g[u][v]
                parent[v] = u
 
    return [(parent[v], v, g[parent[v]][v])
            for v in range(1, n) if parent[v] != -1]
 
 
# ---------------- KRUSKAL'S ALGORITHM ----------------
 
def find(p, x):
    while p[x] != x:
        p[x] = p[p[x]]
        x = p[x]
    return x
 
 
def kruskal(n, edges):
    p = list(range(n))
    result = []
 
    for u, v, w in sorted(edges, key=lambda e: e[2]):
        ru = find(p, u)
        rv = find(p, v)
 
        if ru != rv:
            p[ru] = rv
            result.append((u, v, w))
 
        if len(result) == n - 1:
            break
 
    return result
 
 
# ---------------- MAIN PROGRAM ----------------
 
N = int(input("Enter number of vertices (numbered 0 to n-1): "))
e = int(input("Enter number of edges: "))
 
edges = []
print("Enter each edge as: u v weight   (undirected)")
for _ in range(e):
    u, v, w = map(int, input().split())
    edges.append((u, v, w))
 
pm = prim(N, edges)
print("Prim   :", pm, "Total =", sum(w for _, _, w in pm))
 
km = kruskal(N, edges)
print("Kruskal:", km, "Total =", sum(w for _, _, w in km))

 Program 14: Dynamic Programming: 0/1 Knapsack
Sample input / practice values:
weights 1 3 4 5 → values 1 4 5 7 → capacity 7  → max value 9
How to enter: Enter weights separated by spaces, values separated by spaces (same number of items), and then the knapsack capacity.
Python code (copy everything below):
# 0/1 Knapsack using Dynamic Programming
 
def knapsack(weights, values, W):
    n = len(weights)
 
    # Create DP table
    dp = [[0] * (W + 1) for _ in range(n + 1)]
 
    # Fill the DP table
    for i in range(1, n + 1):
        for w in range(W + 1):
 
            # Option 1: Do not take the item
            dp[i][w] = dp[i - 1][w]
 
            # Option 2: Take the item
            if weights[i - 1] <= w:
                take = values[i - 1] + dp[i - 1][w - weights[i - 1]]
 
                if take > dp[i][w]:
                    dp[i][w] = take
 
    # Find the selected items
    chosen = []
    w = W
 
    for i in range(n, 0, -1):
        if dp[i][w] != dp[i - 1][w]:
            chosen.append(i)
            w -= weights[i - 1]
 
    return dp[n][W], chosen[::-1]
 
 
# Main program
weights = list(map(int, input("Enter weights (space separated): ").split()))
values = list(map(int, input("Enter values  (space separated): ").split()))
W = int(input("Enter knapsack capacity: "))
 
best, items = knapsack(weights, values, W)
 
print("Maximum value:", best)
print("Items chosen (1-indexed):", items)
