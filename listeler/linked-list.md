# C++ Programlama Dilinde Linked List (Bağlı Liste)

## Nerede karşılaştım?

C++ programlama dili ve veri yapıları konularını öğrenirken Linked List (Bağlı Liste) veri yapısıyla karşılaştım. Özellikle dizilerden farklı olarak elemanların bellek üzerinde farklı konumlarda tutulabilmesi ve birbirlerine bağlantılar aracılığıyla erişilmesi dikkatimi çekti.

## Ne öğrendim?

Linked List, verilerin düğümler (Node) halinde saklandığı dinamik bir veri yapısıdır. Her düğüm içerisinde veri ve bir sonraki düğümün adresini tutan bir pointer bulunur.

Dizilerde elemanlar genellikle ardışık bellek alanlarında tutulurken bağlı listelerde düğümler farklı bellek konumlarında bulunabilir. Bu yapı sayesinde listeye yeni eleman eklemek ve eleman silmek belirli durumlarda daha kolay gerçekleştirilebilir.

Bağlı listelerde ilk düğümü gösteren pointer Head olarak adlandırılır. Son düğümün next pointer değeri ise listenin sonunu belirtmek için nullptr olur.

## Örnek

Aşağıdaki C++ kodunda üç düğümden oluşan basit bir bağlı liste oluşturulmuş ve listedeki elemanlar ekrana yazdırılmıştır.

```cpp
#include <iostream>
using namespace std;

struct Node {
    int data;
    Node* next;
};

int main() {
    Node* head = new Node{10, nullptr};
    head->next = new Node{20, nullptr};
    head->next->next = new Node{30, nullptr};

    Node* temp = head;

    while (temp != nullptr) {
        cout << temp->data << " ";
        temp = temp->next;
    }

    return 0;
}
```

**Ekran çıktısı:**

```text
10 20 30
```

Bu örnekte her düğüm bir sonraki düğümü işaret etmektedir. While döngüsü sayesinde Head üzerinden başlayarak listenin sonuna kadar bütün elemanlar ekrana yazdırılmaktadır.

## Kaynak

[GeeksforGeeks - Introduction to Linked List](https://www.geeksforgeeks.org/dsa/linked-list-data-structure/)
