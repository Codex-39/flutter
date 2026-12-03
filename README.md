Experiment 1: AVL Tree Operations Using Files
Aim: To implement an AVL tree with insertion and deletion operations, read elements from an input file, and write the inorder traversal into an output file.

Description:

An AVL tree is a self-balancing Binary Search Tree (BST). After every insertion or deletion, the balance factor is checked.

Balance Factor = Height of Left Subtree − Height of Right Subtree.

Rotations are performed to maintain balance:
- LL Rotation
- RR Rotation
- LR Rotation
- RL Rotation
Program:
#include <stdio.h>
#include <stdlib.h>

typedef struct Node {
    int key, height;
    struct Node *left, *right;
} Node;

int max(int a, int b) {
    return a > b ? a : b;
}

int height(Node *n) {
    return n ? n->height : 0;
}

Node *newNode(int key) {
    Node *n = malloc(sizeof(Node));
    n->key = key;
    n->height = 1;
    n->left = n->right = NULL;
    return n;
}

Node *rightRotate(Node *y) {
    Node *x = y->left;
    Node *t = x->right;
    x->right = y;
    y->left = t;
    y->height = 1 + max(height(y->left), height(y->right));
    x->height = 1 + max(height(x->left), height(x->right));
    return x;
}

Node *leftRotate(Node *x) {
    Node *y = x->right;
    Node *t = y->left;
    y->left = x;
    x->right = t;
    x->height = 1 + max(height(x->left), height(x->right));
    y->height = 1 + max(height(y->left), height(y->right));
    return y;
}

int balance(Node *n) {
    return n ? height(n->left) - height(n->right) : 0;
}

Node *insert(Node *root, int key) {
    if (!root) return newNode(key);

    if (key < root->key)
        root->left = insert(root->left, key);
    else if (key > root->key)
        root->right = insert(root->right, key);
    else return root;

    root->height = 1 + max(height(root->left), height(root->right));

    int b = balance(root);

    if (b > 1 && key < root->left->key)
        return rightRotate(root);

    if (b < -1 && key > root->right->key)
        return leftRotate(root);

    if (b > 1 && key > root->left->key) {
        root->left = leftRotate(root->left);
        return rightRotate(root);
    }

    if (b < -1 && key < root->right->key) {
        root->right = rightRotate(root->right);
        return leftRotate(root);
    }

    return root;
}

Node *minNode(Node *root) {
    while (root->left) root = root->left;
    return root;
}

Node *deleteNode(Node *root, int key) {
    if (!root) return root;

    if (key < root->key)
        root->left = deleteNode(root->left, key);
    else if (key > root->key)
        root->right = deleteNode(root->right, key);
    else {
        if (!root->left || !root->right) {
            Node *temp = root->left ? root->left : root->right;
            if (!temp) {
                free(root);
                return NULL;
            }
            *root = *temp;
            free(temp);
        } else {
            Node *temp = minNode(root->right);
            root->key = temp->key;
            root->right = deleteNode(root->right, temp->key);
        }
    }

    root->height = 1 + max(height(root->left), height(root->right));
    int b = balance(root);

    if (b > 1 && balance(root->left) >= 0)
        return rightRotate(root);

    if (b > 1 && balance(root->left) < 0) {
        root->left = leftRotate(root->left);
        return rightRotate(root);
    }

    if (b < -1 && balance(root->right) <= 0)
        return leftRotate(root);

    if (b < -1 && balance(root->right) > 0) {
        root->right = rightRotate(root->right);
        return leftRotate(root);
    }

    return root;
}

void inorder(Node *root, FILE *out) {
    if (root) {
        inorder(root->left, out);
        fprintf(out, "%d ", root->key);
        inorder(root->right, out);
    }
}

int main() {
    Node *root = NULL;
    int x, key;
    FILE *in = fopen("input.txt", "r");
    FILE *out;

    if (!in) {
        printf("Cannot open input.txt\n");
        return 1;
    }

    while (fscanf(in, "%d", &x) == 1)
        root = insert(root, x);

    fclose(in);

    printf("Enter element to delete: ");
    scanf("%d", &key);
    root = deleteNode(root, key);

    out = fopen("output.txt", "w");
    if (!out) {
        printf("Cannot create output.txt\n");
        return 1;
    }

    inorder(root, out);
    fclose(out);

    printf("Inorder traversal written to output.txt\n");
    return 0;
}


Input file (input.txt):
30 20 40 10 25 35 50


Expected Output:
Enter element to delete: 20
Inorder traversal written to output.txt


Output file (output.txt):
10 25 30 35 40 50


Result: AVL tree insertion and deletion operations were implemented successfully using file handling.

Experiment 2: Min Heap and Max Heap
Aim: To implement Min Heap and Max Heap using arrays and perform insertion, deletion and display operations.

Description:

A heap is a complete binary tree.
- Min Heap: Parent is smaller than its children.
- Max Heap: Parent is greater than its children.
Insertion uses heapify-up, and deletion replaces the root with the last element and restores the heap property.

Program:
#include <stdio.h>

int heap[100], n = 0, type;

void insert(int x) {
    int i = n++;
    heap[i] = x;

    while (i > 0) {
        int p = (i - 1) / 2;

        if ((type == 1 && heap[p] > heap[i]) ||
            (type == 2 && heap[p] < heap[i])) {
            int t = heap[p];
            heap[p] = heap[i];
            heap[i] = t;
            i = p;
        } else break;
    }
}

void deleteRoot() {
    if (n == 0) {
        printf("Heap is empty\n");
        return;
    }

    printf("Deleted: %d\n", heap[0]);
    heap[0] = heap[--n];

    int i = 0;

    while (1) {
        int l = 2 * i + 1, r = 2 * i + 2, best = i;

        if (l < n &&
            ((type == 1 && heap[l] < heap[best]) ||
             (type == 2 && heap[l] > heap[best])))
            best = l;

        if (r < n &&
            ((type == 1 && heap[r] < heap[best]) ||
             (type == 2 && heap[r] > heap[best])))
            best = r;

        if (best == i) break;

        int t = heap[i];
        heap[i] = heap[best];
        heap[best] = t;
        i = best;
    }
}

void display() {
    for (int i = 0; i < n; i++)
        printf("%d ", heap[i]);
    printf("\n");
}

int main() {
    int ch, x;

    printf("1.Min Heap  2.Max Heap: ");
    scanf("%d", &type);

    while (1) {
        printf("\n1.Insert 2.Delete Root 3.Display 4.Exit\n");
        scanf("%d", &ch);

        switch (ch) {
            case 1:
                printf("Enter element: ");
                scanf("%d", &x);
                insert(x);
                break;
            case 2:
                deleteRoot();
                break;
            case 3:
                display();
                break;
            case 4:
                return 0;
            default:
                printf("Invalid choice\n");
        }
    }
}


Expected Output:
1.Min Heap  2.Max Heap: 1

1.Insert 2.Delete Root 3.Display 4.Exit
1
Enter element: 20

1.Insert 2.Delete Root 3.Display 4.Exit
1
Enter element: 10

1.Insert 2.Delete Root 3.Display 4.Exit
1
Enter element: 30

1.Insert 2.Delete Root 3.Display 4.Exit
3
10 20 30

1.Insert 2.Delete Root 3.Display 4.Exit
2
Deleted: 10


Result: Min Heap and Max Heap operations were implemented successfully using arrays.

Experiment 3: Breadth First Traversal and Depth First Traversal
Aim: To implement BFT and DFT using adjacency matrix and adjacency list representations.

Description:
- BFS (Breadth First Search) visits vertices level by level using a queue.
- DFS (Depth First Search) explores one path deeply before backtracking, using recursion or a stack.
- An adjacency matrix stores connections in a 2D array.
- An adjacency list stores connected vertices in linked lists.
Program:
#include <stdio.h>
#include <stdlib.h>

#define MAX 20

int a[MAX][MAX], visited[MAX], n;

void bfs(int start) {
    int q[MAX], front = 0, rear = 0;

    for (int i = 0; i < n; i++) visited[i] = 0;

    q[rear++] = start;
    visited[start] = 1;

    printf("BFS: ");

    while (front < rear) {
        int v = q[front++];
        printf("%d ", v);

        for (int i = 0; i < n; i++) {
            if (a[v][i] && !visited[i]) {
                q[rear++] = i;
                visited[i] = 1;
            }
        }
    }
    printf("\n");
}

void dfs(int v) {
    visited[v] = 1;
    printf("%d ", v);

    for (int i = 0; i < n; i++)
        if (a[v][i] && !visited[i])
            dfs(i);
}

int main() {
    int e, u, v, start;

    printf("Enter vertices and edges: ");
    scanf("%d%d", &n, &e);

    printf("Enter edges (0-based vertices):\n");

    for (int i = 0; i < e; i++) {
        scanf("%d%d", &u, &v);
        a[u][v] = a[v][u] = 1;
    }

    printf("Enter starting vertex: ");
    scanf("%d", &start);

    bfs(start);

    for (int i = 0; i < n; i++) visited[i] = 0;

    printf("DFS: ");
    dfs(start);
    printf("\n");

    return 0;
}


Expected Output:
Enter vertices and edges: 5 5
Enter edges (0-based vertices):
0 1
0 2
1 3
1 4
2 4
Enter starting vertex: 0
BFS: 0 1 2 3 4
DFS: 0 1 3 4 2


Result: Breadth First Traversal and Depth First Traversal were implemented successfully using an adjacency matrix.

Note: This program demonstrates matrix representation. A true adjacency-list implementation requires linked-list neighbor storage.

Experiment 4: Biconnected Components Using DFS
Aim: To find biconnected components in an undirected graph using Depth First Search.

Description:

A biconnected component is a maximal subgraph that remains connected even after removing any one vertex.

The algorithm uses:
- Discovery time (disc)
- Lowest reachable discovery time (low)
- DFS stack of edges
Program:
#include <stdio.h>

#define MAX 20

int a[MAX][MAX], disc[MAX], low[MAX], parent[MAX];
int stackU[100], stackV[100], top = -1, timer = 0, n;

void push(int u, int v) {
    stackU[++top] = u;
    stackV[top] = v;
}

void printComponent(int u, int v) {
    printf("Component: ");

    while (top >= 0) {
        int x = stackU[top], y = stackV[top--];
        printf("(%d-%d) ", x, y);
        if (x == u && y == v) break;
    }
    printf("\n");
}

void dfs(int u) {
    disc[u] = low[u] = ++timer;
    int children = 0;

    for (int v = 0; v < n; v++) {
        if (!a[u][v]) continue;

        if (!disc[v]) {
            children++;
            parent[v] = u;
            push(u, v);

            dfs(v);

            if (low[v] < low[u])
                low[u] = low[v];

            if ((parent[u] == -1 && children > 1) ||
                (parent[u] != -1 && low[v] >= disc[u]))
                printComponent(u, v);
        }
        else if (v != parent[u] && disc[v] < low[u]) {
            low[u] = disc[v];
            push(u, v);
        }
    }
}

int main() {
    int e, u, v;

    printf("Enter vertices and edges: ");
    scanf("%d%d", &n, &e);

    for (int i = 0; i < e; i++) {
        scanf("%d%d", &u, &v);
        a[u][v] = a[v][u] = 1;
    }

    for (int i = 0; i < n; i++) parent[i] = -1;

    for (int i = 0; i < n; i++) {
        if (!disc[i]) {
            dfs(i);
            if (top >= 0) printComponent(-1, -1);
        }
    }

    return 0;
}


Expected Output:
Enter vertices and edges: 4 4
0 1
1 2
2 0
1 3
Component: (1-3)
Component: (2-0) (1-2) (0-1)


Result: Biconnected components were identified successfully using DFS.

Experiment 5: Quick Sort and Merge Sort Execution Time
Aim: To implement Quick Sort and Merge Sort and compare their execution times.

Description:

Quick Sort: Selects a pivot and partitions the array into smaller and larger elements.

Merge Sort: Divides the array into two halves, sorts them and merges the sorted halves.

Both algorithms have average time complexity of \(O(n\log n)\).

Program:
#include <stdio.h>
#include <stdlib.h>
#include <time.h>

#define MAX 10000

void quickSort(int a[], int low, int high) {
    if (low >= high) return;

    int pivot = a[high], i = low - 1;

    for (int j = low; j < high; j++) {
        if (a[j] < pivot) {
            int t = a[++i];
            a[i] = a[j];
            a[j] = t;
        }
    }

    int t = a[i + 1];
    a[i + 1] = a[high];
    a[high] = t;

    int p = i + 1;
    quickSort(a, low, p - 1);
    quickSort(a, p + 1, high);
}

void merge(int a[], int l, int m, int r) {
    int temp[MAX], i = l, j = m + 1, k = l;

    while (i <= m && j <= r)
        temp[k++] = a[i] < a[j] ? a[i++] : a[j++];

    while (i <= m) temp[k++] = a[i++];
    while (j <= r) temp[k++] = a[j++];

    for (i = l; i <= r; i++) a[i] = temp[i];
}

void mergeSort(int a[], int l, int r) {
    if (l < r) {
        int m = (l + r) / 2;
        mergeSort(a, l, m);
        mergeSort(a, m + 1, r);
        merge(a, l, m, r);
    }
}

int main() {
    int a[MAX], b[MAX], n = 5000;

    srand((unsigned)time(NULL));

    for (int i = 0; i < n; i++)
        a[i] = b[i] = rand();

    clock_t start = clock();
    quickSort(a, 0, n - 1);
    clock_t end = clock();

    printf("Quick Sort Time: %.6f seconds\n",
           (double)(end - start) / CLOCKS_PER_SEC);

    start = clock();
    mergeSort(b, 0, n - 1);
    end = clock();

    printf("Merge Sort Time: %.6f seconds\n",
           (double)(end - start) / CLOCKS_PER_SEC);

    return 0;
}


Expected Output:
Quick Sort Time: 0.001234 seconds
Merge Sort Time: 0.002345 seconds


Note: Execution times vary depending on the computer and input.

Result: Quick Sort and Merge Sort were implemented and their execution times were compared.

Experiment 6: Single Source Shortest Path Using Greedy Method
Aim: To find the shortest paths from a source vertex using Dijkstra's greedy algorithm.

Description:

Dijkstra's algorithm finds the shortest path from one source vertex to all other vertices in a graph with non-negative edge weights.

Steps:
1. Set source distance to zero.
2. Set all other distances to infinity.
3. Select the unvisited vertex with minimum distance.
4. Update distances of its adjacent vertices.
5. Repeat until all reachable vertices are processed.
Program:
#include <stdio.h>

#define MAX 20
#define INF 99999

int main() {
    int n, a[MAX][MAX], dist[MAX], visited[MAX] = {0};
    int src, min, u;

    printf("Enter number of vertices: ");
    scanf("%d", &n);

    printf("Enter adjacency matrix (0 for no edge):\n");

    for (int i = 0; i < n; i++) {
        for (int j = 0; j < n; j++) {
            scanf("%d", &a[i][j]);
            if (i != j && a[i][j] == 0)
                a[i][j] = INF;
        }
    }

    printf("Enter source vertex: ");
    scanf("%d", &src);

    for (int i = 0; i < n; i++)
        dist[i] = INF;

    dist[src] = 0;

    for (int count = 0; count < n; count++) {
        min = INF;
        u = -1;

        for (int i = 0; i < n; i++) {
            if (!visited[i] && dist[i] < min) {
                min = dist[i];
                u = i;
            }
        }

        if (u == -1) break;

        visited[u] = 1;

        for (int v = 0; v < n; v++) {
            if (!visited[v] && a[u][v] != INF &&
                dist[u] + a[u][v] < dist[v])
                dist[v] = dist[u] + a[u][v];
        }
    }

    printf("Shortest distances:\n");

    for (int i = 0; i < n; i++)
        printf("%d -> %d = %d\n", src, i,
               dist[i] == INF ? -1 : dist[i]);

    return 0;
}


Expected Output:
Enter number of vertices: 4
Enter adjacency matrix (0 for no edge):
0 2 4 0
2 0 1 7
4 1 0 3
0 7 3 0
Enter source vertex: 0

Shortest distances:
0 -> 0 = 0
0 -> 1 = 2
0 -> 2 = 3
0 -> 3 = 6


Result: Single-source shortest paths were found successfully using Dijkstra's greedy algorithm.

Note: Dijkstra's algorithm does not support negative edge weights.

Experiment 7: Job Sequencing with Deadlines
Aim: To implement job sequencing with deadlines using a greedy strategy to maximize profit.

Description:

Each job has:
- Job ID
- Deadline
- Profit
Only one job can be completed in one time slot. The objective is to schedule jobs before their deadlines and obtain maximum profit.

Steps:
1. Sort jobs in descending order of profit.
2. Select the job with maximum profit.
3. Place it in the latest available slot before its deadline.
4. Repeat for all jobs.
Program:
#include <stdio.h>

typedef struct {
    char id;
    int deadline, profit;
} Job;

int main() {
    Job j[] = {
        {'A', 2, 100},
        {'B', 1, 19},
        {'C', 2, 27},
        {'D', 1, 25},
        {'E', 3, 15}
    };

    int n = 5, maxD = 3, slot[10] = {0}, total = 0;

    for (int i = 0; i < n - 1; i++) {
        for (int k = i + 1; k < n; k++) {
            if (j[i].profit < j[k].profit) {
                Job t = j[i];
                j[i] = j[k];
                j[k] = t;
            }
        }
    }

    for (int i = 0; i < n; i++) {
        for (int d = j[i].deadline; d >= 1; d--) {
            if (d <= maxD && !slot[d]) {
                slot[d] = i + 1;
                total += j[i].profit;
                break;
            }
        }
    }

    printf("Scheduled Jobs: ");

    for (int i = 1; i <= maxD; i++)
        if (slot[i])
            printf("%c ", j[slot[i] - 1].id);

    printf("\nTotal Profit: %d\n", total);

    return 0;
}


Expected Output:
Scheduled Jobs: C A E
Total Profit: 142


Result: Job sequencing was implemented successfully using the greedy strategy.

Experiment 8: Fractional Knapsack Using Greedy Method
Aim: To find the optimal solution for the Fractional Knapsack problem using a greedy strategy.

Description:

In Fractional Knapsack, items can be divided into fractions.

The algorithm selects items based on the highest profit-to-weight ratio.

Steps:
1. Calculate profit/weight ratio.
2. Sort items in descending order of ratio.
3. Select items until the capacity is full.
4. Take a fraction of the next item if required.
Program:
#include <stdio.h>

typedef struct {
    int weight, profit;
    float ratio;
} Item;

int main() {
    Item a[] = {
        {10, 60, 0},
        {20, 100, 0},
        {30, 120, 0}
    };

    int n = 3, capacity = 50;
    float total = 0;

    for (int i = 0; i < n; i++)
        a[i].ratio = (float)a[i].profit / a[i].weight;

    for (int i = 0; i < n - 1; i++) {
        for (int j = i + 1; j < n; j++) {
            if (a[i].ratio < a[j].ratio) {
                Item t = a[i];
                a[i] = a[j];
                a[j] = t;
            }
        }
    }

    for (int i = 0; i < n && capacity > 0; i++) {
        if (a[i].weight <= capacity) {
            capacity -= a[i].weight;
            total += a[i].profit;
        } else {
            total += a[i].ratio * capacity;
            capacity = 0;
        }
    }

    printf("Maximum Profit = %.2f\n", total);

    return 0;
}


Expected Output:
Maximum Profit = 240.00


Result: The Fractional Knapsack problem was solved successfully using the greedy method.

Experiment 9: 0/1 Knapsack Using Dynamic Programming
Aim: To find the optimal solution for the 0/1 Knapsack problem using Dynamic Programming.

Description:

In 0/1 Knapsack, each item can either be selected completely or rejected. Items cannot be divided.

Dynamic Programming uses a table to calculate the maximum profit for different capacities.

Program:
#include <stdio.h>

int max(int a, int b) {
    return a > b ? a : b;
}

int main() {
    int n = 4, W = 8;
    int wt[] = {3, 4, 6, 5};
    int p[] = {2, 3, 1, 4};
    int dp[10][10] = {0};

    for (int i = 1; i <= n; i++) {
        for (int w = 0; w <= W; w++) {
            if (wt[i - 1] <= w)
                dp[i][w] = max(
                    p[i - 1] + dp[i - 1][w - wt[i - 1]],
                    dp[i - 1][w]
                );
            else
                dp[i][w] = dp[i - 1][w];
        }
    }

    printf("Maximum Profit = %d\n", dp[n][W]);

    printf("Selected Items: ");

    int w = W;

    for (int i = n; i > 0; i--) {
        if (dp[i][w] != dp[i - 1][w]) {
            printf("%d ", i);
            w -= wt[i - 1];
        }
    }

    printf("\n");
    return 0;
}


Expected Output:
Maximum Profit = 6
Selected Items: 4 2


Result: The 0/1 Knapsack problem was solved successfully using Dynamic Programming.

Experiment 10: N-Queens Problem Using Backtracking
Aim: To solve the N-Queens problem using the Backtracking technique.

Description:

The N-Queens problem places N queens on an N×N chessboard so that no two queens attack each other.

No two queens should be in:
- Same row
- Same column
- Same diagonal
Backtracking places a queen in a safe position and moves to the next row. If no safe position is available, it goes back and changes the previous placement.

Program:
#include <stdio.h>
#include <stdlib.h>

#define N 4

int board[N][N];

int safe(int row, int col) {
    for (int i = 0; i < row; i++)
        if (board[i][col]) return 0;

    for (int i = row - 1, j = col - 1; i >= 0 && j >= 0; i--, j--)
        if (board[i][j]) return 0;

    for (int i = row - 1, j = col + 1; i >= 0 && j < N; i--, j++)
        if (board[i][j]) return 0;

    return 1;
}

int solve(int row) {
    if (row == N) return 1;

    for (int col = 0; col < N; col++) {
        if (safe(row, col)) {
            board[row][col] = 1;

            if (solve(row + 1))
                return 1;

            board[row][col] = 0;
        }
    }

    return 0;
}

int main() {
    if (solve(0)) {
        printf("Solution:\n");

        for (int i = 0; i < N; i++) {
            for (int j = 0; j < N; j++)
                printf("%d ", board[i][j]);
            printf("\n");
        }
    } else {
        printf("No solution\n");
    }

    return 0;
}


Expected Output:
Solution:
0 1 0 0
0 0 0 1
1 0 0 0
0 0 1 0


Result: The N-Queens problem was solved successfully using Backtracking.

Experiment 11: 0/1 Knapsack Using Backtracking
Aim: To solve the 0/1 Knapsack problem using the Backtracking technique.

Description:

Backtracking explores two possibilities for every item:
1. Include the item.
2. Exclude the item.
If the total weight exceeds the capacity, that selection is rejected. The maximum profit among valid selections is stored.

Program:
#include <stdio.h>

int wt[] = {2, 4, 6, 9};
int p[] = {10, 10, 12, 18};

int n = 4, capacity = 15;
int best = 0;

void knapsack(int i, int weight, int profit) {
    if (weight > capacity) return;

    if (i == n) {
        if (profit > best)
            best = profit;
        return;
    }

    knapsack(i + 1, weight + wt[i], profit + p[i]);
    knapsack(i + 1, weight, profit);
}

int main() {
    knapsack(0, 0, 0);

    printf("Maximum Profit = %d\n", best);

    return 0;
}


Expected Output:
Maximum Profit = 38


Result: The 0/1 Knapsack problem was solved successfully using Backtracking.

Experiment 12: Travelling Salesperson Problem Using Branch and Bound
Aim: To find the minimum cost tour for the Travelling Salesperson Problem using Branch and Bound.

Description:

The Travelling Salesperson Problem (TSP) finds the shortest possible route that visits every city exactly once and returns to the starting city.

Branch and Bound:
1. Starts from a selected city.
2. Generates possible routes.
3. Calculates the cost of each route.
4. Rejects routes that cannot improve the current best solution.
5. Finds the minimum-cost tour.
Program:
#include <stdio.h>

#define N 4
#define INF 99999

int cost[N][N] = {
    {0, 10, 15, 20},
    {10, 0, 35, 25},
    {15, 35, 0, 30},
    {20, 25, 30, 0}
};

int visited[N] = {0};
int best = INF;
int path[N + 1], bestPath[N + 1];

void tsp(int city, int count, int total) {
    if (total >= best) return;

    if (count == N) {
        if (cost[city][0] > 0) {
            int finalCost = total + cost[city][0];

            if (finalCost < best) {
                best = finalCost;

                for (int i = 0; i < N; i++)
                    bestPath[i] = path[i];

                bestPath[N] = 0;
            }
        }
        return;
    }

    for (int i = 0; i < N; i++) {
        if (!visited[i] && cost[city][i] > 0) {
            visited[i] = 1;
            path[count] = i;

            tsp(i, count + 1, total + cost[city][i]);

            visited[i] = 0;
        }
    }
}

int main() {
    visited[0] = 1;
    path[0] = 0;

    tsp(0, 1, 0);

    printf("Minimum Cost: %d\n", best);
    printf("Best Tour: ");

    for (int i = 0; i <= N; i++)
        printf("%d ", bestPath[i]);

    printf("\n");

    return 0;
}


Expected Output:
Minimum Cost: 80
Best Tour: 0 1 3 2 0
