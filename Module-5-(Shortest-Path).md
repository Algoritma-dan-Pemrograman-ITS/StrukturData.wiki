# Shortest Path

***Shortest Path*** is a problem to determine shortest path (has minimal *weight*) between 2 *vertex* in a graph. There are several algorithm to solve this problem. In this table below is lists of algorithm that solves Single Source Shortest Path:

 **Algorithm**             | **Time Complexity**
---------------------------|-----------------------
Breadth First Search       | O( $E+V$ )
Dijkstra (with *list*)     | O( $V^2$ )
Dijkstra (with *pqueue*)   | O( $(E+V)log V$ )
Bellman-Ford               | O( $VE$ )

## Case: Unweighted Graph

On *unweighted graph*, shortest path problem could be solved with BFS (*Breadth First Search*).

## Case: Weighted Graph

Due to *weight* on each *edges*, using BFS would not give us an optimal result, and the use of another algorithm is needed such as Dijkstra or Bellman-Ford. This module would explain Dijkstra Algorithm only.

## Dijkstra Algorithm

Dijkstra Algorithm has many variations. The most used one is to determine shortest path from a source vertex to all of other vertex.

### Steps

1. Set each distance of vertex with infinity (a big value or an unused value could be used) except distance from source vertex (we set this value with 0).

2. Push vertex source to a min-priority queue (ascending priority queue) formatted (distance, vertex), so that the min-priority queue would sort the distance ascendingly.

3. Pop vertex with shortest distance from priority queue

4. Update distance from vertex that are connected with popped vertex (vertex from the third step) if “distance of current vertex + edge weight < next vertex distance”, then push that vertex.

5. If the popped vertex is already visited, continue.

6. Do the third step until priority queue is empty.

### Example

Determine shortest path from vertex A to all vertex.

![example graph](https://user-images.githubusercontent.com/86661387/230757697-d730e60d-c5ce-4581-bb94-de754d8c99a1.png)

***

Initial:

![initial](https://user-images.githubusercontent.com/86661387/230757713-1ee56618-e7b8-4953-85f8-a3db0a49ec88.png)

First step:

![First step](https://user-images.githubusercontent.com/86661387/230757720-7d8a9165-1e35-4a06-ab24-f809fd4d8874.png)

Second step:

![Second step](https://user-images.githubusercontent.com/86661387/230757722-d8deea32-08c8-4d84-bc66-63e637acf9d6.png)

Third step:

![Third step](https://user-images.githubusercontent.com/86661387/230757727-d9c8814f-863f-411f-b09b-435d0174cab3.png)

Fourth step:

![Fourth step](https://user-images.githubusercontent.com/86661387/230757729-7840f943-ec6e-4dc2-b421-b9cbb7870443.png)

Fifth step:

![Fifth step](https://user-images.githubusercontent.com/86661387/230757732-8273bc3b-5096-4552-8889-de398837613f.png)

### Implementation

```C++
void dijkstra(vector<long> &result, long start){
    vector<bool> visited(vertexCount, false);
    priority_queue <pair<long, long>, 
                    vector <pair<long, long>>, 
                    greater <pair<long, long>> > pq;
    result = vector<long>(vertexCount, LONG_MAX);
    
    pq.push(make_pair(0, start));
    result[start] = 0;
    /* 
    weight from an edge is placed as the first element of pair, so the priority queue would sort edge based on edge's weight
    */

    while(!pq.empty()){
        auto temp = pq.top();
        pq.pop();

        if(visited[temp.second]) continue;

        visited[temp.second] = true;

        for(auto vertex:adjList[temp.second]){
            long nextVertex = vertex.first;
            long weight = vertex.second;

            if(temp.first + weight < result[nextVertex]) {
                result[nextVertex] = temp.first + weight;
                pq.push(make_pair(result[nextVertex], nextVertex));
            }
        }
    }
}
```

[**To Minimum Spanning Tree >**](https://github.com/Algoritma-dan-Pemrograman-ITS/StrukturData/wiki/Module-5-(Minimum-Spanning-Tree))
