# Shortest Path

## Shortest Path Problem

**Pada permasalahan graph, Shortest Path Problem merupakan pencarian path dari 2 vertex pada suatu graph yang mempunyai penjumlahan weight yang paling minimum.** Permasalahan ini dapat diselesaikan dengan mudah menggunakan BFS apabila semua edge mempunyai weight 1. Namun, pada permasalahan kali ini, weight dapat bernilai berapapun. Terdapat banyak sekali implementasi untuk penyelesaian Shortest Path Problem, tapi yang akan kita bahas saat ini adalah *Dijkstra’s Algorithm*.

## Algoritma Dijkstra

Algoritma Dijkstra sendiri mempunyai banyak variasi, tapi yang paling umum adalah untuk mencari shortest path dari source vertex ke semua vertex lainnya.

- ### Langkah-langkah

1. Set semua jarak vertex dengan infinity (dapat digantikan dengan nilai yang sangat besar atau nilai yang tidak akan terpakai) kecuali jarak dari source yang akan di-set 0.

2. Push vertex source ke min-priority queue (priority queue dengan pengurutan dari kecil ke besar) dengan format (distance, vertex), untuk pembanding dari min-priority queue akan menggunakan distance dari vertex.

3. Pop vertex dengan distance yang paling minimum dari priority queue

4. Update distance dari vertex yang terhubung ke vertex yang telah di-pop (vertex dari hasil langkah ke-3) dengan case “distance vertex yang sekarang + edge weight < next vertex distance”, lalu push vertex tersebut.

5. Apabila hasil dari pop vertex tersebut telah di visit sebelumnya, maka lakukan continue.

6. Lakukan langkah ke-3 sampai ke-5 hingga priority queue kosong.

- ### Contoh

Cari shortest path dari vertex A ke semua vertex lainnya.

![contoh graf](https://user-images.githubusercontent.com/86661387/230757697-d730e60d-c5ce-4581-bb94-de754d8c99a1.png)

***

Inisial:

![inisial](https://user-images.githubusercontent.com/86661387/230757713-1ee56618-e7b8-4953-85f8-a3db0a49ec88.png)

Step 1:

![step 1](https://user-images.githubusercontent.com/86661387/230757720-7d8a9165-1e35-4a06-ab24-f809fd4d8874.png)

Step 2:

![step 2](https://user-images.githubusercontent.com/86661387/230757722-d8deea32-08c8-4d84-bc66-63e637acf9d6.png)

Step 3:

![step 3](https://user-images.githubusercontent.com/86661387/230757727-d9c8814f-863f-411f-b09b-435d0174cab3.png)

Step 4:

![step 4](https://user-images.githubusercontent.com/86661387/230757729-7840f943-ec6e-4dc2-b421-b9cbb7870443.png)

Step 5:

![step 5](https://user-images.githubusercontent.com/86661387/230757732-8273bc3b-5096-4552-8889-de398837613f.png)

- ### Implementasi

    ```C++
        void dijkstra(vector<long> &result, long start){
            vector<bool> visited(vertex, false);
            priority_queue <pair<long, long>, 
                            vector <pair<long, long>>, 
                            greater <pair<long, long>> > pq;
            result = vector<long>(vertex, -1);
            result[start] = 0;
            pq.push(make_pair(0, start));

            while(!pq.empty()){
                auto temp = pq.top();
                pq.pop();

                if(visited[temp.second]) continue;

                visited[temp.second] = true;

                for(auto it:adjList[temp.second]){
                    long nextVertex = it.first;
                    long weight = it.second;

                    if(temp.first + weight < result[nextVertex] || result[nextVertex] == -1) {
                        result[nextVertex] = temp.first + weight;
                        pq.push({result[nextVertex], nextVertex});
                    }
                }
            }
        }
    ```

[**Lanjut ke Minimum Spanning Tree >**](https://github.com/Algoritma-dan-Pemrograman-ITS/StrukturData/wiki/Modul-5-(Minimum-Spanning-Tree))
