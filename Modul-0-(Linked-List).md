# Linked List

## Terminologi

Sebelum masuk kepada definisi, terdapat istilah yang sering digunakan dalam mendeskripsikan linked list.

- **Node** – Sebuah node merepresentasikan satu elemen data yang dapat berisi nilai dan/atau informasi lain yang dibutuhkan serta terdapat hubungan atau link/_reference_ ke node lain.
- **Head** – merupakan node pertama/paling depan dari linked list.
- **Tail** – merupakan node terakhir/paling belakang dari linked list.

## Definisi

**Linked List** adalah struktur data yang menyimpan data dalam bentuk linear, dimana tiap-tiap data direpresentasikan oleh node-node yang membentuk sekuens secara berurutan. Pada dasarnya, satu node dalam linked list terdiri dari:

- Data yang disimpan, dan
- Referensi (link) kepada node selanjutnya

Contoh ilustrasi sebuah node dalam linked list.

![first image](https://user-images.githubusercontent.com/86661387/218318319-9f65bbe0-89ce-48ed-afd6-2ec588760205.png)

## Karakteristik**

Linked list merupakan struktur data yang bersifat **dinamis**, yang artinya ukurannya dapat berubah mengikuti banyaknya data yang dimasukkan/ditambahkan, tidak seperti Static Array. Namun, data pada linked list tidak bisa diakses secara random layaknya pengaksesan indeks pada array, melainkan harus melalui proses traversing terlebih dahulu.

## Ilustrasi

Linked list dapat diilustrasikan sebagai kumpulan node yang saling terhubung secara sekuensial membentuk rangkaian secara berurutan. Misalkan, terdapat list 𝐴 dengan kumpulan data 𝐴 = [2,3,6,11,13].

![ilustrasi satu](https://user-images.githubusercontent.com/86661387/218318324-0c0786be-8131-44f4-b9fd-d69c939e21ba.png)

## Operasi Dasar

- **isEmpty** - untuk memeriksa apakah list kosong atau tidak.
- **pushBack** - operasi untuk menambahkan data baru dari belakang list.

    ![ilustrasi dua](https://user-images.githubusercontent.com/86661387/218318327-b347cfc4-d08f-4280-81b3-ab7b4aa472e9.png)

- **pushFront** - operasi untuk menambahkan data baru dari depan list.

    ![ilustrasi tiga](https://user-images.githubusercontent.com/86661387/218318335-dc96bd3d-5efa-4c91-8f94-c8f6d70edf72.png)

- **insertAt** - operasi untuk menambahkan data baru pada posisi yang diinginkan.

    ![ilustrasi empat](https://user-images.githubusercontent.com/86661387/218318357-2067c0b3-3d51-4d47-8e15-dda00d806265.png)

- **back** - untuk memperoleh data yang berada pada paling belakang.

- **front** - untuk memperoleh data yang berada pada paling depan.

- **getAt** - untuk mendapatkan data pada posisi tertentu.

- **popBack** - operasi untuk menghapus data yang berada pada paling belakang.

    ![ilustrasi lima](https://user-images.githubusercontent.com/86661387/218318501-1c893e61-3334-4626-b250-c99859d69525.png)

- **popFront** - operasi untuk menghapus data yang berada pada paling depan.

    ![ilustrasi enam](https://user-images.githubusercontent.com/86661387/218318538-87d4c2cd-9993-437a-b55b-5107e45ed2db.png)

- **remove(x)** - untuk menghapus data x yang pertama muncul pada list.

    ![ilustrasi tujuh](https://user-images.githubusercontent.com/86661387/218318521-4420572a-369e-4b07-8ba9-58442369384e.png)

## Variasi Linked List

- ### Singly-Linked List

    Node dalam **Singly-Linked List** hanya menyimpan referensi/link kepada node selanjutnya saja. Biasanya referensi ini direpresentasikan oleh variabel **`next`**.

    ![singly linked](https://user-images.githubusercontent.com/86661387/218318400-3152d0a9-e15a-4430-9a94-7d9021b52329.png)
- ### Doubly-Linked List

    Pada **Doubly-Linked List**, setiap node mempunyai dua referensi/link, yakni link yang mengarah ke node selanjutnya dan node sebelumnya. Dua referensi/link ini biasa disebut dengan **`next`** dan **`prev`** (previous).

    ![doubly linked](https://user-images.githubusercontent.com/86661387/218318596-2bd5fc3b-b425-4743-b3db-aa863f91a6d5.png)

![first meme](https://user-images.githubusercontent.com/86661387/218318615-831adb15-0117-466d-b0fb-1175c32eeed7.jpg)

## Implementasi ADT: **`SinglyList`**

[**Link Implementasi Lengkap `SinglyList` dapat dilihat di sini**](https://github.com/AlproITS/StrukturData/)

Representasi dan Implementasi yang dijelaskan dalam modul ini adalah **Singly Linked List** yang menyimpan tipe data int. Representasi akan dibawa ke dalam bentuk Abstract Data Type (ADT) yang nantinya akan menjadi tipe data baru bernama SinglyList.

![singly list linked list](https://user-images.githubusercontent.com/86661387/218318386-f688c7b7-67b7-4321-b6a5-784cbafd513a.png)

Dalam implementasi ini, kompleksitas waktunya adalah :

**Operasi**|**Keterangan**|**Kompleksitas Waktu**
-----|-----|-----
pushBack|Memasukkan data baru dari belakang.|O( $N$ )
pushFront|Memasukkan data baru dari depan.|O( $1$ )
insertAt|Memasukkan data baru pada posisi tertentu.|O( $N$ ) (Worst-case)
popBack|Menghapus node paling belakang.|O( $N$ )
popFront|Menghapus node paling depan.|O( $1$ )
remove(x)|Menghapus node pertama dengan data x.|O( $N$ ) (Worst-case)
front|Mendapatkan nilai node terdepan.|O( $1$ )
back|Mendapatkan nilai node paling belakang.|O( $N$ )
getAt|Mendapatkan nilai node pada posisi tertentu.|O( $N$ ) (Worst-case)
isEmpty|Memeriksa apakah list kosong.|O( $1$ )

Implementasi **`Linked List`** pada bahasa C++ dapat dilakukan dengan **`std::list`**.

```c++
#include <list>

int main(){
    std::list<int> l;
    return 0;
}
```

- ### Representasi Node

    Node direprsentasikan oleh **`struct`** bernama `SListNode` yang menyimpan variabel `data` bertipe `int` dan referensi kepada node selanjutnya `next`.

    ![node](https://user-images.githubusercontent.com/86661387/218318400-3152d0a9-e15a-4430-9a94-7d9021b52329.png)

    ```c
    typedef struct snode_t {
        int data;
        struct snode_t *next;
    } SListNode;
    ```

- ### Struktur SinglyList

    ```c
    typedef struct slist_t {
        unsigned _size;
        SListNode *_head;
    } SinglyList;
    ```

- ### isEmpty

    Untuk memeriksa apakah list kosong, cukup dengan memeriksa apakah **`head`** dari list tersebut bernilai `NULL` atau tidak.

    ```c
    bool slist_isEmpty(SinglyList *list) {
        return (list->_head == NULL);
    }
    ```

    Berikut adalah padanan fungsi diatas pada **`std::list`**

    ```c++
    #include <iostream>
    #include <list>

    int main(){
        std::list<int> l;

        if(l.empty()){
            std::cout << "List ini kosong" << std::endl;
        }

        return 0;
    }
    ```

- ### pushBack

    Secara umum langkah-langkah untuk melakukan **pushBack** adalah sebagai berikut.
        - Buat node baru
        - Jika list kosong, maka sudah jelas bahwa **`head`**-nya adalah node baru tadi.
        - Jika tidak kosong, telusuri hingga paling belakang, kemudian node paling belakang diarahkan kepada node baru. Penelusuran dilakukan dengan bantuan variabel temporary **`temp`**.

    ```c
    void slist_pushBack(SinglyList *list, int value)
    {
        SListNode *newNode = (SListNode*) malloc(sizeof(SListNode));
        if (newNode) {
            list->_size++;
            newNode->data = value;
            newNode->next = NULL;
            
            if (slist_isEmpty(list)) 
                list->_head = newNode;
            else {
                SListNode *temp = list->_head;
                while (temp->next != NULL) 
                    temp = temp->next;
                temp->next = newNode;
            }
        }
    }
    ```

    ```c++
    #include <iostream>
    #include <list>

    int main(){
        std::list<int> l;

        l.push_back(5);
        l.push_back(10);
        
        while(!l.empty()){
            /*
            karena struktur linked list berbeda dengan struktur array
            maka proses iterasi pada linked list juga sedikit berbeda
            */
            std::cout << l.front() << std::endl;
            l.pop_front();
        }

        return 0;
    }
    ```

- ### pushFront

    Untuk melakukan **pushFront**, langkah-langkahnya adalah sebagai berikut.
        - Buat node baru.
        - Jika list kosong, jadikan node baru sebagai **`head`**.
        - Jika tidak kosong, maka jelas bahwa **`next`** dari node baru adalah **`head`**.

    ```c
    void slist_pushFront(SinglyList *list, int value) 
    {
        SListNode *newNode = (SListNode*) malloc(sizeof(SListNode));
        if (newNode) {
            list->_size++;
            newNode->data = value;
            
            if (slist_isEmpty(list)) newNode->next = NULL;
            else newNode->next = list->_head;
            list->_head = newNode;
        }
    }
    ``````c++
    #include <iostream>
    #include <list>

    int main(){
        std::list<int> l;

        l.push_back(5);
        l.push_back(10);
        l.push_front(1);
        
        while(!l.empty()){
            std::cout << l.front() << std::endl;
            l.pop_front();
        }

        return 0;
    }
    ```

- ### insertAt

    Operasi **inserAt** mempunyai proses yang cukup rumit. Terdapat beberapa kasus yang harus diperhatikan.

    **Kasus 1: index 0**
        - Cukup melakukan **pushFront** dan selesai.

    **Kasus 2: index berada di akhir**
        - Cukup melakukan **pushBack** dan selesai.

    **Kasus 3: index berada di tengah**
        - Buat node baru.
        - Dengan bantuan variabel **`temp`**, lakukan penelusuran hingga mencapai posisi node berada pada `index`-1.
        - Arahkan **`next`** dari node baru menuju node selanjutnya dari node terakhir hasil penelusuran.
        - Sambungkan node hasil penelusuran menuju node baru.

    ```c
    void slist_insertAt(SinglyList *list, int index, int value)
    {
        if (slist_isEmpty(list) || index >= list->_size) {
            slist_pushBack(list, value);
            return;    
        }
        else if (index == 0) {
            slist_pushFront(list, value);
            return;
        }
        
        SListNode *newNode = (SListNode*) malloc(sizeof(SListNode));
        if (newNode) {
            SListNode *temp = list->_head;
            int _i = 0;
            
            while (temp->next != NULL && _i < index-1) {
                temp = temp->next;
                _i++;
            }
            newNode->data = value;
            newNode->next = temp->next;
            temp->next = newNode;
            list->_size++;
        }
    }
    ```

    ```c++
    #include <iostream>
    #include <list>

    int main(){
        std::list<int> l;

        l.push_back(5);
        l.push_back(10);
        l.push_front(1);

        /*
        merasa tidak familiar dengan potongan kode dibawah?
        tenang, modul ini akan menjelaskan maksud dari
        syntax yang asing ini
        */
    
        auto pointer = l.begin();

        for(int i=0; i<2; i++){
            pointer++;
        }

        l.insert(pointer, 30);
        // angka 30 akan menjadi angka ke-3 pada list
        
        while(!l.empty()){
            std::cout << l.front() << std::endl;
            l.pop_front();
        }

        return 0;
    }
    ```

- ### back

    Cukup dengan menelusuri hingga paling akhir dan return nilainya.

    ```c
    int slist_back(SinglyList *list)
    {
        if (!slist_isEmpty(list)) {
            SListNode *temp = list->_head;
            while (temp->next != NULL) 
                temp = temp->next;
            return temp->data;
        }
        return 0;
    }
    ```

    ```c++
    #include <iostream>
    #include <list>

    int main(){
        std::list<int> l;

        l.push_back(5);
        l.push_back(10);
        l.push_front(1);

        std::cout << l.back() << std::endl;

        return 0;
    }
    ```

- ### front

    Manfaatkan nilai data dari **`head`**.

    ```c
    int slist_front(SinglyList *list)
    {
        if (!slist_isEmpty(list)) {
            return list->_head->data;
        }
        return 0;
    }
    ```

    ```c++
    #include <iostream>
    #include <list>

    int main(){
        std::list<int> l;

        l.push_back(5);
        l.push_back(10);
        l.push_front(1);

        std::cout << l.front() << std::endl;

        return 0;
    }
    ```

- ### getAt

    Untuk melakukan operasi **getAt**, caranya cukup mudah, yakni:
        - Lakukan penelusuran dengan mencatat index penelusurannya.
        - Ketika sudah mencapai index yang diinginkan, maka return nilai data yang ada pada node tersebut.

    ```c
    int slist_getAt(SinglyList *list, int index)
    {
        if (!slist_isEmpty(list)) {
            SListNode *temp = list->_head;
            int _i = 0;
            while (temp->next != NULL && _i < index) {
                temp = temp->next;
                _i++;
            }
            return temp->data;
        }
        return 0;
    }
    ```

    Operasi **getAt** pada **`std::list`** dapat dengan memanfaatkan **`iterator`** dari **`std::list`**.

    ```c++
    #include <iostream>
    #include <list>

    int main(){
        std::list<int> l;

        l.push_back(5);
        l.push_back(10);
        l.push_front(1);

        auto pointer = l.begin();

        for(int i=0; i<1; i++){
            pointer++;
        }

        // program akan menunjukkan elemen kedua dari list
        std::cout << *pointer << std::endl;

        return 0;
    }
    ```

- ### popBack

    Untuk melakukan operasi **popBack**, dapat dilakukan dengan:
        - Melakukan penelusuran dengan bantuan dua node, yakni **`nextNode`** (node selanjutnya) dan **`currNode`** (node sekarang).
        - Jika `next` dari **`currNode`** kosong, maka artinya jumlah data hanya satu. Hapus langsung node tersebut.
        - Lakukan penelusuran hingga akhir.
        - Saat sampai akhir, hilangkan referensi dari node sekarang (`currNode`).
        - Hapus node selanjutnya (`nextNode`).

    ```c
    void slist_popBack(SinglyList *list)
    {
        if (!slist_isEmpty(list)) {
            SListNode *nextNode = list->_head->next;
            SListNode *currNode = list->_head;

            if (currNode->next == NULL) {
                free(currNode);
                list->_head = NULL;
                return;
            }

            while (nextNode->next != NULL) {
                currNode = nextNode;
                nextNode = nextNode->next;
            }
            currNode->next = NULL;
            free(nextNode);
            list->_size--;
        }
    }
    ```

    ```c++
    #include <iostream>
    #include <list>

    int main(){
        std::list<int> l;

        l.push_back(5);
        l.push_back(10);
        l.push_front(1);

        l.pop_back();

        while(!l.empty()){
            std::cout << l.front() << std::endl;
            l.pop_front();
        }

        return 0;
    }
    ```

- ### popFront

    Operasi **popFront** dapat dilakukan dengan :
        - Tampung `head` pada variabel `temp` (temporary).
        - Mengganti **`head`** dengan referensi/next dari `head`.
        - Menghapus node `temp`.

    ```c
    void slist_popFront(SinglyList *list)
    {
        if (!slist_isEmpty(list)) {
            SListNode *temp = list->_head;
            list->_head = list->_head->next;
            free(temp);
            list->_size--;
        }
    }
    ```

    ```c++
    #include <iostream>
    #include <list>

    int main(){
        std::list<int> l;

        l.push_back(5);
        l.push_back(10);
        l.push_front(1);

        l.pop_front();

        while(!l.empty()){
            std::cout << l.front() << std::endl;
            l.pop_front();
        }

        return 0;
    }
    ```

- ### remove(x)

    Untuk operasi **remove(x)**, yakni menghapus data x yang pertama kali ditemukan, dapat dilakukan dengan cara berikut.

    **Kasus 1: data yang dihapus dijumpai di depan**
        - Cukup melakukan **popFront** dan selesai.

    **Kasus 2: data yang dihapus dijumpai tidak di depan**
        - Lakukan penelusuran dengan memeriksa apakah data pada node penelusuran sama dengan data yang hendak dihapus. Pada saat penelusuran, catat node sebelumnya (**`prev`**) dan node sekarang (**`temp`**).
        - Ketika menemukan datanya, berhenti.
        - Sambungkan node **`prev`** dengan `next` dari node sekarang.
        - Hapus node sekarang (`temp`).

    **Kasus 3: data tidak dijumpai**
        - Pada saat berhenti melakukan penelusuran, periksa apakah node bernilai **`NULL`**. Jika bernilai `NULL`, maka dapat dipastikan data tidak ditemukan.

    ```c
    void slist_remove(SinglyList *list, int value)
    {
        if (!slist_isEmpty(list)) {
            SListNode *temp, *prev;
            temp = list->_head;

            if (temp->data == value) {
                slist_popFront(list);
                return;
            }
            while (temp != NULL && temp->data != value) {
                prev = temp;
                temp = temp->next;
            }

            if (temp == NULL) return;
            prev->next = temp->next;
            free(temp);
            list->_size--;
        }
    }
    ```

    Pada **`std::list`**, penulis sekali lagi akan memanfaatkan **`iterator`** dari **`std::list`**.

    ```c++
    #include <iostream>
    #include <list>

    int main(){
        std::list<int> l;

        l.push_back(5);
        l.push_back(10);
        l.push_front(1);

        auto pointer = l.begin();

        while(1){

            if(*pointer == 5){
                l.erase(pointer);
                break;
            }

            else{
                pointer++;
            }

        }

        while(!l.empty()){
            std::cout << l.front() << std::endl;
            l.pop_front();
        }

        return 0;
    }
    ```

Selengkapnya mengenai **`std::list`** dapat dibaca [di sini](https://www.geeksforgeeks.org/list-cpp-stl/) atau pada dokumentasi bahasa C++ [di sini](https://cplusplus.com/reference/list/list/).
