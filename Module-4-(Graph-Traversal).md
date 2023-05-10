# Traversal Graph

## Depth First Search (DFS)

As the name implies, DFS will traversal to the deepest _vertex_. Every time you arrive at a _vertex_ $u$, DFS will select one of the _vertex_ associated(neighbouring) with vertex $u$ that had never been visited before, then continue searching from that _vertex_. This step continues as long as we still find _vertex_ that can still be visited. If it doesn't exist, it will do _backtracking_ then return to look for _vertex_ that can be visited.

An example of implementing in a _weighted_ graph can be done iteratively like the following code:  

```cpp
void dfs(vector<long> &result, long start){
    vector<bool> visited(vertexCount, false);
    stack<long> st;

    st.push(start);
    visited[start] = true;
    result.push_back(start);

    while(!st.empty()){
        long temp = st.top();
        st.pop();

        if(!visited[temp]){
            result.push_back(temp);
            visited[temp] = true;
        }

        for(auto vertex:adjList[temp]){
            if (!visited[vertex])
                st.push(vertex);
        }
    }
}
```

### DFS Pseudocode

![DFS Pseudocode](https://user-images.githubusercontent.com/86661387/230757101-66f12646-150e-4fc3-bfff-2e60ead92035.png)

### DFS Ilustration

![DFS Ilustration](https://skilled.dev/images/dfs.gif)

> Source: <https://skilled.dev/course/depth-first-search>

## Breadth First Search (BFS)  

Traversal using BFS starts from a vertex, then will visit the _vertex_ which is directly connected (neighbouring) to the _vertex_ (layer 1). Then, in the next step we will visit _vertex_ which is directly connected to _vertex_ - _vertex_ on layer 1 (layer 2) and so on until there is no more _vertex_ that can be visited.

This is an iterative BFS implementation:

```cpp
void bfs(vector<long> &result, long start){
    vector<bool> visited(vertexCount, false);
    queue<long> q;

    q.push(start);
    visited[start] = true;
    result.push_back(start);

    while(!q.empty()){
        long temp = q.front();
        q.pop();

        for(auto vertex:adjList[temp]){
            if (!visited[vertex]){
                q.push(vertex);
                visited[vertex] = true;
                result.push_back(vertex);
            }
        }
    }
}
```

### BFS Pseudocode

![BFS Pseudocode](https://user-images.githubusercontent.com/86661387/230757412-5b2ac4af-6080-4bb3-babe-6cb64c3a89d0.png)

### BFS Ilustration

![BFS Ilustration](https://skilled.dev/images/bfs.gif)

> Source: <https://skilled.dev/course/breadth-first-search>

Trivia question: in DFS, we tag the nodes before iterating over the contents of the adjacency list, whereas in BFS, we tag them in iterations. Does the timing of the placement of these marks affect the algorithms? If so, what effect would it have?  

![Graph](https://user-images.githubusercontent.com/86661387/230756660-f44e3a38-30bd-4f93-b763-c7647fd2b92d.png)

If we do BFS on the graph from vertex 1, the vertices for each layer are:  

- Layer 0: 1
- Layer 1: 2 5
- Layer 2: 3 4
- Layer 3: 6

Note that the number of layers is the number of minimal edges that must be passed to get to the vertex from vertex 1 or so-called _shortest path_.
