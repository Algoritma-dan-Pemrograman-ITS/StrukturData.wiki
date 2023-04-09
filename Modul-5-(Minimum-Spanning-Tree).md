# Minimum Spanning Tree

## Spanning Tree

Misalkan terdapat sebuah graph G yang merupakan undirected weighted graph, maka Spanning Tree merupakan sebuah subgraph dari G dimana semua vertex dapat dikunjungi dan tidak terdapat cycle pada graph tersebut.

**Minimum Spanning Tree merupakan Spanning Tree yang memiliki cost paling minimum di antara semua Spanning Tree.** Cost yang dimaksud adalah jumlah weight dari semua edge yang ada pada tree tersebut. Memungkinkan untuk terdapat lebih dari 1 Minimum Spanning Tree.

![ilustrasi](https://user-images.githubusercontent.com/86661387/230758011-459c577d-0bba-4a86-b50f-6d6b3f5db727.png)

Terdapat 2 implementasi yang terkenal untuk mengimplementasikan Minimum Spanning Tree, yaitu *Kruskal’s Algorithm* dan *Prim’s Algorithm*. Namun yang akan kita bahas saat ini adalah *Kruskal’s Algorithm*.

## Algoritma Kruskal

**Algoritma Kruskal menambahkan edge satu per satu sehingga menjadi Spanning Tree.** Algoritma Kruskal merupakan pendekatan greedy di mana pada setiap iterasi mencari edge dengan weight terkecil untuk ditambahkan sehingga dapat membentuk Spanning Tree.

Pada Algoritma Kruskal, untuk mendapatkan Minimum Spanning Tree, berikut merupakan 3 langkah yang dilakukan:

1. Buat semua *vertex* menjadi *tree* individu (hanya berisi satu *vertex*)
2. Sort secara *non-descending* (tidak menurun) semua *edge* berdasarkan *weight*-nya
3. Ambil *edge* dengan weight terkecil. Apabila terbentuk *cycle* pada *Spanning Tree*, maka biarkan *edge* tersebut. Apabila tidak, tambahkan *edge* tersebut pada *Spanning Tree*.
4. Lakukan langkah ke-3 hingga terbentuk V – 1 edge pada *Spanning Tree*.

### Contoh

![contoh](https://s3.stackabuse.com/media/articles/graphs-in-python-minimum-spanning-trees-kruskals-algorithm-6.gif)

> Source: <https://stackabuse.com/courses/graphs-in-python-theory-and-implementation/lessons/minimum-spanning-trees-kruskals-algorithm/>

***

## *Disjoint-Set Union*

*Disjoint-Set Union* merupakan sebuah struktur data yang menyimpan sekumpulan himpunan yang tidak saling tumpang tindih (*non-overlapping sets*). Pada Algoritma Kruskal, *DSU* digunakan untuk mengecek apakah penambahan suatu *edge* membentuk *cycle* dan untuk menggabungkan 2 *tree* menjadi satu. Secara umum, fungsi yang ada dalam *DSU* adalah *find* dan *union*.

![ilustrasi](https://user-images.githubusercontent.com/86661387/230759065-550ab5c7-ea72-42f8-8bdc-c38e18e8dd98.png)

### Find

*find* adalah fungsi untuk mengecek *parent* dari suatu *tree*. Fungsi *find* digunakan untuk mengecek apakah 2 *vertex* terdapat dalam satu *tree* yang sama atau tidak dengan mengecek *parent* dari *vertex* tersebut. Jika memiliki *parent* yang sama, maka 2 *vertex* tersebut sudah berada pada satu *tree*. Untuk melakukan pencarian *parent* suatu *vertex*, kita dapat melakukannya secara iteratif maupun rekursif. Implementasi kali ini menggunakan rekursif.

```C++
long find_parent(vector<long> &parent, long v){
    if(v == parent[v]) return v;

    return find_parent(parent, parent[v]);
}  
```

### Union

*union* adalah fungsi untuk menggabungkan 2 *tree* menjadi satu dengan menjadikan *parent* dari sebuah *tree* sebagai *child* pada *tree* satunya.

```c++
void union_set(vector<long> &parent, long vertex1, long vertex2){
    parent[vertex2] = parent[vertex1];
}
```

## Implementasi

```C
void kruskal(vector<pair<long, pair<long, long>>> &result){
    vector<long> parent;
    for(int i=0; i<vertex; i++) parent.push_back(i);

    sort(edgeList.begin(), edgeList.end());
    /*
    Penulis sengaja meletakkan weight dari edge pada bagian awal pair,
    sehingga edge list akan disort berdasarkan weight dari edge
    */
    
    for(auto it:edgeList){
        long vertex1 = it.second.first;
        long vertex2 = it.second.second;
        if(find_parent(parent, vertex1) != find_parent(parent, vertex2)){
            result.push_back(it);
            union_set(parent, vertex1, vertex2);
            if(result.size() == vertex-1) return;
        }
    }
}
```
