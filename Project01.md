**이름 : 김주형**

**학과 : 컴퓨터소프트웨어학부**

**학번 : 2021093518**

# 1. How to compile and execution

`B-tree_Assignment_김주형/Source/bptree.cpp` 경로에 C++ source file이 존재합니다.

아래의 커맨드를 통해 해당 파일을 컴파일하여, 파일명이 `bptree` 인 실행 파일을 생성할 수 있습니다.

```bash
g++ -o bptree bptree.cpp
```

컴파일한 실행 파일에서, 아래의 **command-line interface**를 사용하여 과제에서 구현해야 하는 **Data File Creation, Insertion, Deletion, Single Key Search, Ranged Search**를 실행할 수 있습니다.

참고로, 디버깅용으로 `-tr` 옵션을 사용할 시 tree traversal 하는 함수를 구현해두었는데, 이는 무시해주셔도 됩니다.

```bash
	
./bptree -c index.dat 10         # Data File Creation (degree : 10)
./bptree -i index.dat input.csv  # Insertion
./bptree -d index.dat delete.csv # Deletion
./bptree -s index.dat 5          # Single Key Search (search key : 5)
./bptree -r index.dat 5 10       # Ranged Search (start_key : 5, end_key : 10)

./bptree -tr index.dat           # 디버깅용 tree traverse 함수
```

# 2. Brief Description of B+ Tree

구현한 Source code에 대해 설명하기 전, 간단하게 **B+ Tree 자료 구조의 알고리즘**에 대해서 설명해보도록 하겠습니다.

B+ tree는 데이터베이스에서 검색의 효율을 높이기 위해 DB Indexing을 위한 **Index**를 저장하는 자료 구조입니다.

DB에 너무 많은 Index가 존재하게 되면, 이를 메모리에 전부 저장할 수 없기 때문에 Second Storage인 Disk에 저장해야합니다.

Disk에서 Index를 효율적으로 저장하기 위해서는 Index를 정렬해야 하고, Index가 저장된 Node를 최대한 Chunk size에 맞게 저장하여 원하는 Index를 찾을 때 Chunk 간의 이동을 최소화해야 합니다.

이를 위해서는 Leaf Node까지의 거리를 최소화하는 tree를 만들어야하는데 이를 만족할 수 있는 자료 구조가 바로 B-tree 입니다.

B-tree는 Binary Tree와 달리 자식 노드인 **Degree**의 값이 2를 넘을 수 있고, Tree가 Balanced 하게 유지되기 때문에 Leaf Node까지의 거리가 최소화되게 됩니다.

따라서, 한 노드 내에 Chunk Size에 맞게 여러 Key를 저장하면서, 정렬된 상태에서 Chunk간의 이동을 최소하하면서 원하는 Key를 Search할 수 있게 됩니다.

B+ tree가 B-tree와 다른 점은 모든 Key가 Leaf Node에 존재하도록 하고, Leaf 노드는 포인터로 전부 연결하도록 하여 **Ranged Search** 기능을 수행할 수 있다는 점입니다.

아래에서 Source code를 통해 더욱 자세한 구현을 확인할 수 있지만, 그 전에 B+tree에서 Insertion, Single Key Search, Ranged Search, Deletion을 어떻게 수행할 수 있는지 간단하게 설명하도록 하겠습니다.

### Single Key Search

하나의 Key를 Search하기 위해서는 Root Node에서 시작해서 Key의 범위가 속하는 Leaf Node까지 이동한 후, 해당 Leaf Node 내에서 Key가 존재하는지 확인하면 됩니다.

### Ranged Search

Start key부터 End key 까지의 범위에 속하는 모든 Key를 Search하기 위해서는 먼저 Start Key가 존재하는 Leaf Node까지 Single Key Search와 같은 알고리즘으로 탐색합니다.

B+ tree는 B-tree와 달리 Leaf Node들이 연결되어있고, tree의 특성에 따라 각 노드는 전부 오름차순으로 정렬되어 있기 때문에, 탐색한 Leaf Node에서 오른쪽으로 계속 출발하여 해당 노드에 존재하는 Key가 End Key보다 커지기 전까지 전부 Key를 찾아주면 됩니다.

### Insertion

먼저 삽입하려고 하는 Key가 존재하는 Leaf Node를 Single Key Search를 통해 탐색해줍니다.

모든 Node는 오름차순으로 정렬되어 있기 때문에, 이에 따라  해당 Leaf Node에서 Key를 삽입할 위치를 찾아서 Key를 삽입해줍니다.

그런데 B+ tree에서 각 노드가 가질 수 있는 최대 Key의 수가 존재하기 때문에, 해당 값보다 Node에 존재하는 Key의 개수가 커지게 되는 순간 Key가 삽입된 Leaf Node를 2개로 분할하며 기존 Leaf Node의 Parent Node에 분할된 기준이 되는 중간 Key를 다시 삽입해줘야합니다.

여기서 Parent Node에 중간 Key를 삽입한 이후, 다시 Parent Node에서도 최대 Key의 수를 넘어서게 되면,

재귀적으로 Parent Node도 분할하여 다시 해당 Parent Node의 Parent Node에 키를 삽입해야합니다.

여기서는 Leaf Node가 분할할 때와 달리 중간 Key는 Node에 쓰지 않고 바로 Parent Node에 넣어줍니다.

재귀적으로 Parent Node에서 최대 Key의 수를 만족하거나 새로운 Root 노드를 생성하기 전까지 계속 Key를 삽입하면 됩니다.

이 과정은 Source Code의 주석과 아래의 설명에서 더욱 더 자세히 확인하실 수 있습니다.

### Deletion

먼저 Insertion과 동일하게 삭제하려고 하는 Key가 존재하는 Leaf Node를 Single Key Search를 통해 탐색해줍니다.

모든 Node는 오름차순으로 정렬되어 있기 때문에, 이에 따라  해당 Leaf Node에서 Key를 삭제할 위치를 찾아서 Key를 삭제해줍니다.

그런데 B+ tree에서 각 노드가 가져야 하는 최소 Key의 수가 존재하기 때문에, 해당 값보다 Node에 존재하는 Key의 수가 작아지는 순간 아래의 두 방법을 통해 최소 Key의 수를 유지해야합니다.

첫 번째 방법은 Leaf Node의 양쪽 Sibling Node에서 Key를 빌려올 수 있는 경우, 해당 Sibling Node에서 Key를 빌려온 후 Parent Node의 Key를 업데이트해주는 방법입니다.

그런데 만약 Sibling Node에서 Key를 빌려오면 Sibling Node에서도 최소 Key의 개수를 유지하지 못하게 되어, 첫 번째 방법을 사용할 수 없는 경우, Leaf Node와 Sibling Node를 병합하여 Parent Node의 Key를 삭제해줘야 합니다.

여기서 Parent Node의 Key를 삭제하는 과정에서도 Parent Node가 최소 Key의 개수를 만족하지 못하는 경우가 생길 수 있기 때문에 재귀적으로 다시 병합을 하며 문제를 해결해야합니다.

이 과정 또한 Source Code의 주석과 아래의 설명에서 더욱 더 자세히 확인하실 수 있습니다.

# 3. Descrption of source code

---

**아래는 Data File Creation 기능을 구현하기 위해 index_file을 생성하고, index_file의 meta-data를 정의한 부분입니다.**

```cpp
if (strcmp(argv[1], "-c") == 0)
{
		long root_offset = 0; // index 파일에 저장할 root node의 offset (metadata) : 처음에는 empty tree이므로 0으로 초기화
		
		index_file_name = argv[2];
		int max_num_of_child_nodes = atoi(argv[3]);
		
		ofstream index_file(index_file_name, ios::binary);
		if (!index_file)
		{
		    cout << "<Error>" << '\n'
		         << "create index file failed" << '\n';
		    exit(1);
		}
		
		index_file.write(reinterpret_cast<char *>(&max_num_of_child_nodes), sizeof(int));
		index_file.write(reinterpret_cast<char *>(&root_offset), sizeof(long));
		index_file.flush();
}
```

먼저 `index_file`을 생성한 이후, 입력 받은 최대 자식 개수를 `max_num_of_child_nodes` 변수에 저장합니다.

`index_file`의 **File Offset** 0번지에는 `max_num_of_child_nodes` 변수를 저장하고, 4bytes 뒤의 4번지에는 `root_offset`을 저장합니다.

처음에는 아무 노드가 존재하지 않기 때문에 `root_offset`은 `0`으로 초기화해줍니다.

해당 `index_file`에는 Insertion, Deletion 기능을 통해 노드들이 업데이트 될 때, 트리의 노드들이 저장되게 됩니다.

---

**아래는 `index_file`에 들어갈 `Node` class와,** 

**`index_file`에서 meta-data와 `Node`를 읽어오고, 다루기 위해 구현한 `BPTree` class 입니다.**

## `class Node`

```cpp
class Node
{
public:
    int num_of_keys;            // 현재 노드에 있는 Key의 개수
    vector<int> keys;           // 노드에 있는 Key를 저장하는 벡터
    vector<long> left_children; // internal node : key에 해당하는 left child Node에 대한 파일 오프셋을 저장하는 벡터
    vector<int> values;         // leaf node     : Key에 대응되는 value를 저장하는 벡터
    long right_node;            // internal node : rightmost child node / leaf node : right sibling node
    long file_offset;           // 파일 내에서 해당 노드의 위치(offset)
    long parent_node;           // 부모 노드의 파일 오프셋
    bool is_leaf;               // leaf node인지 여부
```

트리의 노드에 들어가는 정보를 저장하는 class입니다. 주석으로 각 멤버에 대한 설명을 추가하였습니다.

`parent_node` 는 Insertion에서 recursion을 통해 key를 Insertion하기 위해 추가한 멤버입니다.

### `Node(int max_num_of_child_nodes, long file_offset, bool is_leaf)`

```cpp
Node(int max_num_of_child_nodes, long file_offset, bool is_leaf)
{
    this->num_of_keys = 0;
    keys.resize(max_num_of_child_nodes);
    left_children.resize(max_num_of_child_nodes + 1);
    values.resize(max_num_of_child_nodes);
    this->right_node = 0;
    this->file_offset = file_offset;
    this->parent_node = 0;
    this->is_leaf = is_leaf;
}
```

각 노드를 생성하는 생성자입니다.

### `int find_key_index(int key)`

```cpp
int find_key_index(int key) // 한 노드 내에서 key가 들어갈 수 있는 idx를 리턴
{
    int idx = 0;
    while (idx < num_of_keys && key >= keys[idx])
        idx++;

    return idx;
}
```

노드 내에서 인자로 전달받은 `key` 가 들어갈 인덱스를 찾는 메서드입니다.

해당 함수는 `key`가 삽입될 인덱스를 찾는 것이기 때문에, `key` 와 동일한 인덱스의 위치와 1만큼 차이나는 것을 유의해야 합니다.

실제 구현에서 이 부분에서 혼란이 생겨서, Insertion이나 Single Key Search에서 key가 삽입될 인덱스 또는 children의 위치를 찾을 때만 해당 함수를 사용하였고, Deletion에서는 `key == keys[idx]`로 직접 구현하였습니다.

### `void print_all_keys()`

```cpp
void print_all_keys() // 한 노드 내에 있는 모든 key를 출력
{
    for (int idx = 0; idx < num_of_keys - 1; idx++)
        cout << keys[idx] << ", ";
    cout << keys[num_of_keys - 1] << '\n';
}
```

Single key Range에서 한 노드 내의 모든 Key를 출력하는 함수입니다.

## `class BPTree`

```cpp
class BPTree
{
public:
    fstream index_file;
    int max_num_of_child_nodes;
    int min_num_of_keys;
    long root_offset;
    Node *root;
```

B+ tree에서 index_file에 저장되있는 노드들을 읽어오거나 쓰는 기능을 하는 메서드를 구현한 class입니다.

멤버 변수들은 Insertion에 필요한 `max_num_of_child_nodes`, Deletion에 필요한 `min_num_of_keys` 변수가 존재하고, `root` 에 대한 정보를 저장하는 변수가 존재합니다.

### `BPTree()`

```cpp
BPTree() // BPTree의 metadata(최대 자식 노드의 개수, root node의 offset)를 읽어와서 저장
{
    index_file.open(index_file_name, ios::in | ios::out | ios::binary);

    if (!index_file)
    {
        cout << "<Error>" << '\n'
             << "index file open failed" << '\n';
        exit(1);
    }

    index_file.seekg(0, ios::beg);
    index_file.read(reinterpret_cast<char *>(&max_num_of_child_nodes), sizeof(int));
    index_file.read(reinterpret_cast<char *>(&root_offset), sizeof(long));

    min_num_of_keys = int(ceil(double(max_num_of_child_nodes) / 2)) - 1;

    if (root_offset == 0)
        root = nullptr;
    else
        root = read_node_from_index_file(root_offset);
}
```

생성자에서는 `index_file`에서 노드를 읽어오거나 쓰기 위해 `open`을 먼저 해줍니다.

그리고 0번지에서 `max_num_of_child_nodes` 값을 읽어오고, 4번지에서 `root_offset` 을 가져와서 저장해줍니다.

이후, `min_num_of_keys` 변수를 계산해주고 `root` 포인터를 `index_file` 에서 읽어와서 저장해줍니다.

`read_node_from_index_file` 함수는 아래에서 설명하도록 하겠습니다.

### `Node *read_node_from_index_file(long file_offset)`

```cpp
Node *read_node_from_index_file(long file_offset)
{
    index_file.seekg(file_offset, ios::beg);
    Node *node = new Node(max_num_of_child_nodes, file_offset, false);

    index_file.read(reinterpret_cast<char *>(&node->num_of_keys), sizeof(int));
    index_file.read(reinterpret_cast<char *>(node->keys.data()), sizeof(int) * (max_num_of_child_nodes));
    index_file.read(reinterpret_cast<char *>(node->left_children.data()), sizeof(long) * (max_num_of_child_nodes + 1));
    index_file.read(reinterpret_cast<char *>(node->values.data()), sizeof(int) * (max_num_of_child_nodes));
    index_file.read(reinterpret_cast<char *>(&node->right_node), sizeof(long));
    index_file.read(reinterpret_cast<char *>(&node->file_offset), sizeof(long));
    index_file.read(reinterpret_cast<char *>(&node->parent_node), sizeof(long));
    index_file.read(reinterpret_cast<char *>(&node->is_leaf), sizeof(bool));

    return node;
}
```

`index_file` 에서 노드를 읽어와서 `node` 에 저장한 후 리턴합니다.

노드가 업데이트될 때마다 `index_file` 에 노드를 써주는 과정이 필요하기 때문에, 당연히 다시 `index_file` 에 써진 노드를 읽어오기 위한 함수가 필요하여 구현하게 되었습니다.

### `void write_node_to_index_file(Node *node)`

```cpp
void write_node_to_index_file(Node *node)
{
    index_file.seekp(node->file_offset, ios::beg);

    index_file.write(reinterpret_cast<char *>(&node->num_of_keys), sizeof(int));
    index_file.write(reinterpret_cast<char *>(node->keys.data()), sizeof(int) * (max_num_of_child_nodes));
    index_file.write(reinterpret_cast<char *>(node->left_children.data()), sizeof(long) * (max_num_of_child_nodes + 1));
    index_file.write(reinterpret_cast<char *>(node->values.data()), sizeof(int) * (max_num_of_child_nodes));
    index_file.write(reinterpret_cast<char *>(&node->right_node), sizeof(long));
    index_file.write(reinterpret_cast<char *>(&node->file_offset), sizeof(long));
    index_file.write(reinterpret_cast<char *>(&node->parent_node), sizeof(long));
    index_file.write(reinterpret_cast<char *>(&node->is_leaf), sizeof(bool));

    index_file.flush();
}
```

노드가 업데이트될 때마다 `index_file` 에 노드를 써주는 과정이 필요하기 때문에, 인자로 전달 받은 `node` 를 `index_file` 에 저장하는 함수를 구현하였습니다.

아래부터 나오는 모든 메서드들은 B+tree를 업데이트하는 함수들이기 때문에, `BPTree` class 내에 메서드로 구현되어있습니다.

---

**아래는 Single Key Search 기능을 구현한 함수입니다.**

```cpp
Node *single_key_search(int key, bool print_mode)
{
    Node *current_node = read_node_from_index_file(root_offset);

    if (current_node == nullptr) // tree가 비어있는 경우
    {
        if (print_mode)
            cout << "NOT FOUND" << '\n';
        return current_node; // empty tree
    }

    int idx;

    while (!current_node->is_leaf) // leaf node까지 탐색
    {
        if (print_mode)
            current_node->print_all_keys();

        idx = current_node->find_key_index(key);
        if (idx == current_node->num_of_keys)
            current_node = read_node_from_index_file(current_node->right_node);
        else
            current_node = read_node_from_index_file(current_node->left_children[idx]);
    }

    for (idx = 0; idx < current_node->num_of_keys; idx++)
    {
        if (current_node->keys[idx] == key)
        {
            if (print_mode)
                cout << current_node->values[idx] << '\n';
            return current_node;
        }
    }

    if (print_mode)
        cout << "NOT FOUND" << '\n';

    return current_node;
}
```

`root` 노드를 가져온 후, 위에서 구현한 `find_key_index` 함수를 통해 `key`가 존재하는 범위에 해당하는 **Leaf Node** 까지 노드를 탐색합니다.

여기서 `print_mode` 변수를 통해, Single Key Search를 하는 `-s` 옵션이 들어올 때만 방문하는 모든 노드의 키를 출력하도록 해주었습니다.

왜냐하면, Insertion이나 Deletion에서도 해당 함수를 통해 `leaf_node`를 탐색하기 때문입니다. 

이후 리프 노드에 도착했을 때, `keys`벡터에서 `key` 에 해당하는 원소가 존재하는 경우 `value` 를 print 해줍니다.

참고로 Insertion이나 Deletion에서도 해당 함수를 사용할 것이기 때문에, `key` 가 속하는 범위의 리프 노드를 리턴하도록 하였습니다.

---

**아래는 Ranged Search 기능을 구현한 함수입니다.**

```cpp
void ranged_search(int start_key, int end_key)
{
    Node *current_node = single_key_search(start_key, false);

    if (current_node == nullptr) // tree가 비어있는 경우
    {
        cout << "NOT FOUND" << '\n';
        return;
    }

    if (current_node->keys[0] > end_key)
    {
        cout << "NOT FOUND" << '\n';
        return;
    }

    while (true)
    {
        for (int i = 0; i < current_node->num_of_keys; i++)
        {
            if (current_node->keys[i] >= start_key && current_node->keys[i] <= end_key)
                cout << current_node->keys[i] << ", " << current_node->values[i] << '\n';
            else if (current_node->keys[i] > end_key)
                    return;
        }
        if (current_node->right_node == 0)
            break;
        current_node = read_node_from_index_file(current_node->right_node);
    }
}
```

앞에서 구현한 함수를 활용하여, 인자로 전달 받은 `start_key` 가 위치할 수 있는 리프 노드를 리턴받아서 `current_node`에 저장해줍니다.

이후, 리프 노드인 `current_node` 의 `keys`를 탐색하며 `start_key` 와 `end_key` 범위 내에 존재하면 **key, value** 를 출력해줍니다.

리프 노드는 `right_node` 를 통해 연결되어 있기 때문에, `end_key` 보다 큰 경우에는 종료하고 아닌 경우에는 리프 노드를 끝까지 계속 탐색하며 범위 내에 속하는 `key` 를 탐색해서 프린트해줍니다.

---

**아래는 Insertion 기능을 구현한 함수들입니다.** 

## `void insert(int key, int value)`

```cpp
void insert(int key, int value)
{
    if (root_offset == 0) // root node가 없는 경우 : 입력 받은 key, value를 가지는 root node 생성
    {
        root = new Node(max_num_of_child_nodes, sizeof(int) + sizeof(long), true);
        root->parent_node = 0;
        root->keys[0] = key;
        root->values[0] = value;
        root->num_of_keys++;
        root_offset = root->file_offset;

        index_file.seekp(sizeof(int), ios::beg);
        index_file.write(reinterpret_cast<char *>(&root->file_offset), sizeof(long));

        write_node_to_index_file(root);
    }

    else // root node가 있는 경우 : 입력 받은 key, value를 가지는 leaf node 생성
    {
        Node *leaf_node = single_key_search(key, false); // 입력 받은 key에 해당하는 leaf node 찾기
        int idx = leaf_node->find_key_index(key);        // 입력 받은 key의 인덱스 찾기

        leaf_node->keys.insert(leaf_node->keys.begin() + idx, key);       // 입력 받은 key를 벡터에 삽입
        leaf_node->values.insert(leaf_node->values.begin() + idx, value); // 입력 받은 value를 벡터에 삽입
        leaf_node->num_of_keys++;

        if (leaf_node->num_of_keys <= max_num_of_child_nodes - 1) // leaf node에 공간이 있는 경우
            write_node_to_index_file(leaf_node);

        else // 노드에 공간이 없는 경우
        {
            Node *new_leaf_node = split_leaf_node(leaf_node);

            // leaf node가 split될 때는, 항상 parent node에 leaf노드에 insert한 key를 삽입해야함 (new_leaf_node->keys[0])
            insert_to_parent_node(leaf_node, new_leaf_node, new_leaf_node->keys[0]);
        }
    }
}
```

먼저, 인덱스 파일을 만든 직후에는 `root` 노드가 존재하지 않기 때문에 `root_offset` 이 0인 경우에는 바로 `root` 노드에 `key` 를 저장해주면 되기 됩니다.

이 경우에는 `root` 노드를 새로 생성해준 후, 바로 `root` 노드와 `root_offset`을 `index_file` 에 써준 후 함수를 종료해줍니다.

이미 루트 노드가 존재하는 경우에는 Insertion할 `key` 는 리프 노드에 들어가야 하기 때문에, `single_key_search` 함수를 통해 `leaf_node` 에 리프 노드를 저장해줍니다.

그리고 `leaf_node` 에서 입력 받은 `key` 를 저장할 인덱스를 찾아준 후, `leaf_node` 에 `key` 와 `value` 를 저장해줍니다.

리프 노드에 키를 저장한 이후, B+ Tree에서 각 노드에 들어갈 수 있는 최대 키의 수인 `max_num_of_child_nodes - 1` 와 같거나 작다면 바로 `leaf_node` 를 인덱스 파일에 업데이트 해준 후 종료하면 됩니다.

만약 최대 키의 수보다 커지게 된다면, 키가 삽입된 리프 노드를 2개로 분할하여 부모 노드로 중간 키를 올려줘야 하기 때문에, `split_leaf_node` 함수와 `insert_to_parent_node` 를 호출해줘야 합니다.

두 함수는 아래에서 바로 설명하도록 하겠습니다.

## `Node *split_leaf_node(Node *node)`

```cpp
Node *split_leaf_node(Node *node)
{
    // 노드가 겹치지 않도록 파일 끝에 새로운 노드를 생성
    index_file.seekp(0, ios::end);
    long new_file_offset = index_file.tellp();

    Node *new_right_leaf_node = new Node(max_num_of_child_nodes, new_file_offset, true);

    new_right_leaf_node->right_node = node->right_node;  // 새로운 노드의 오른쪽 포인터를 현재 노드의 오른쪽 포인터로 설정
    node->right_node = new_right_leaf_node->file_offset; // 현재 노드의 오른쪽 포인터를 새로운 노드의 파일 오프셋으로 설정

    new_right_leaf_node->parent_node = node->parent_node;

    int mid_idx = max_num_of_child_nodes / 2;
    node->num_of_keys = mid_idx;
    new_right_leaf_node->num_of_keys = max_num_of_child_nodes - mid_idx;

    for (int idx = 0; idx < new_right_leaf_node->num_of_keys; idx++)
    {
        new_right_leaf_node->keys[idx] = node->keys[idx + mid_idx];
        new_right_leaf_node->values[idx] = node->values[idx + mid_idx];
    }

    write_node_to_index_file(node);
    write_node_to_index_file(new_right_leaf_node);

    return new_right_leaf_node;
}
```

리프 노드에 키를 삽입한 이후, 노드가 가질 수 있는 최대 키 수를 넘어서는 경우 리프 노드를 2개로 분할한 후,  새로 만들어진 리프 노드를 리턴하는 함수입니다.

새로 만든 리프 노드는, `index_file` 에서 다른 리프 노드와 **File Offset이 절대 겹치면 안되기 때문에,** `index_file` 의 제일 끝으로 이동해서, 해당 File Offset의 위치를 `new_file_offset` 변수에 저장해줍니다.

이후 `new_right_leaf_node` 변수에 해당 오프셋을 가지는 새로운 노드를 생성해준 후, 기존 리프 노드를 반으로 나누어 분할해줍니다.

`mid_idx` 를 기준으로 오른쪽 키값은 전부 `new_leaf_node` 에 저장해주면 됩니다.

참고로, 기존 리프 노드의 키 개수가 짝수인 경우에는 동일한 개수로 분할되고, 키 개수가 홀수인 경우에는 `new_leaf_node` 에 하나 더 많은 키가 들어가게 됩니다.

이후 업데이트 한 기존 `node` 와 분할하여 생성한 `new_right_leaf_node` 를 `index_file` 에 써서 업데이트해준 후 리턴해줍니다.

## `void insert_to_parent_node(Node *left_child_node, Node *new_right_child_node, int insert_key)`

```cpp
void insert_to_parent_node(Node *left_child_node, Node *new_right_child_node, int insert_key)
{
    if (left_child_node->parent_node == 0) // child node가 root인 경우
    {

        index_file.seekp(0, ios::end);
        long new_file_offset = index_file.tellp();

        root = new Node(max_num_of_child_nodes, new_file_offset, false); // 새로운 root node 생성
        root->parent_node = 0;
        root->keys[0] = insert_key;
        root->left_children[0] = left_child_node->file_offset;
        root->right_node = new_right_child_node->file_offset;
        root->num_of_keys++;
        root_offset = root->file_offset;

        left_child_node->parent_node = root->file_offset;
        new_right_child_node->parent_node = root->file_offset;

        // index file에 root_offset 업데이트
        index_file.seekp(sizeof(int), ios::beg);
        index_file.write(reinterpret_cast<char *>(&root->file_offset), sizeof(long));

        write_node_to_index_file(root);
        write_node_to_index_file(left_child_node);
        write_node_to_index_file(new_right_child_node);
    }

    else // child node가 root가 아닌 경우
    {
        Node *parent_node = read_node_from_index_file(left_child_node->parent_node);

        new_right_child_node->parent_node = parent_node->file_offset; // 중요 : split_internal_node를 한번 더 호출하지 않을 수 있기 때문에 해줘아함

        int insert_idx = parent_node->find_key_index(insert_key);                     // 부모 노드에 삽입할 키의 인덱스를 찾음
        parent_node->keys.insert(parent_node->keys.begin() + insert_idx, insert_key); // 부모 노드에 Key 삽입
        parent_node->num_of_keys++;

        if (parent_node->right_node == left_child_node->file_offset)
        {
            parent_node->left_children.insert(parent_node->left_children.begin() + insert_idx, left_child_node->file_offset);
            parent_node->right_node = new_right_child_node->file_offset;
        }

        else
            parent_node->left_children.insert(parent_node->left_children.begin() + insert_idx + 1, new_right_child_node->file_offset);

        write_node_to_index_file(parent_node);
        write_node_to_index_file(left_child_node);
        write_node_to_index_file(new_right_child_node);

        if (parent_node->num_of_keys <= max_num_of_child_nodes - 1) // parent node에 공간이 있는 경우
            return;

        else // parent node에 공간이 없는 경우
        {
            Node *new_internal_node = split_internal_node(parent_node);
            insert_to_parent_node(parent_node, new_internal_node, parent_node->keys[parent_node->num_of_keys]);
        }
    }
}
```

리프 노드를 분할한 이후 중간 키를 부모 노드에 넣어주기 위해 구현한 함수입니다.

여기서 주의할 점은 리프 노드에서 중간 키를 부모 노드에 넣어줬을 때, 부모 노드에서도 최대 키 수를 넘어서는 경우가 발생할 수 있습니다.

이 경우에는 부모 노드를 다시 분할하여 계속 올라가야 하기 때문에 재귀적으로 해당 함수를 호출하도록 구현하였습니다.

재귀의 종료 조건은 아래의 두 가지 조건이 있습니다.

첫 번째 조건은 분할한 리프 노드가 이미 루트 노드인 경우 새로운 루트를 생성하여 중간 키를 루트 노드에 넣어준 후 바로 종료하면 되는 조건이고,

두 번째 조건은 부모 노드에 주간 키를 넣어준 후, 부모 노드의 키 개수가 최대 키 개수를 넘어가지 않는 조건입니다.

그럼 분할한 리프 노드가 루트 노드인 경우를 설명해보겠습니다.

루트 노드인지는 `parent_node` 가 0인 조건을 통해 찾을 수 있고,

마찬가지로, 새롭게 생성한 `root`가 `index_file` 의 다른 노드들과 겹치면 안되기 때문에, 파일 오프셋을 제일 뒤로 이동시켜준 후 `root`의 인덱스를 해당 오프셋으로 정해주며 생성합니다.

이후 중간 키를 루트 노드에 넣어준 후, 분할한 자식 노드들의 부모 노드를 해당 루트 노드로 설정해준 후 모든 노드들을 `index_file` 에 업로드해준 후 종료하면 됩니다.

그리고, 분할한 리프 노드가 루트 노드가 아닐 때에는 `parent_node`에서 중간 키를 삽입할 위치를 `find_key_index`함수를 통해 찾아주며 삽입해줍니다.

그리고 새로 생성한 `new_right_child_node` 를 부모 노드에 연결해주고, 업데이트 된 각 노드들을 전부 `index_file` 에 업데이트해줍니다.

이후 `parent_node` 의 키 개수가 최대 키 개수를 넘지 않는 경우에는 재귀의 종료 조건에 따라 해당 함수를 바로 종료하면 되고, 

최대 키 개수를 넘어서는 경우에는 다시 부모 노드인 **internal_node**를 분할하여 재귀적으로 해당 함수를 호출해줍니다.

여기서 주의할 것은 내부 노드를 분할하여 부모 노드에 넣을 때는, 

리프 노드를 분할할 때와 달리 중간 노드를 내부 노드에 써주지 않고 부모 노드로 올려야 하고, `right_node` 의 이미도 다르고, `value` 대신 `children` 벡터를 업데이트 해줘야 하기 때문에 `split_internal_node` 함수를 따로 구현하였습니다.

해당 함수의 내용은 바로 아래에 설명하도록 하겠습니다.

## `Node *split_internal_node(Node *node)`

```cpp
Node *split_internal_node(Node *node)
{
    // 노드가 겹치지 않도록 파일 끝에 새로운 노드를 생성
    index_file.seekp(0, ios::end);
    long new_file_offset = index_file.tellp();

    Node *new_right_internal_node = new Node(max_num_of_child_nodes, new_file_offset, false);

    new_right_internal_node->right_node = node->right_node;
    int mid_idx = max_num_of_child_nodes / 2;
    node->right_node = node->left_children[mid_idx];

    node->num_of_keys = mid_idx;
    new_right_internal_node->num_of_keys = max_num_of_child_nodes - mid_idx - 1;

    for (int i = 0; i < new_right_internal_node->num_of_keys; i++)
    {
        new_right_internal_node->keys[i] = node->keys[i + mid_idx + 1];
        new_right_internal_node->left_children[i] = node->left_children[i + mid_idx + 1];

        // 새로운 자식 노드의 부모 노드를 새로운 internal 노드로 설정
        Node *child_node = read_node_from_index_file(new_right_internal_node->left_children[i]);
        child_node->parent_node = new_right_internal_node->file_offset;

        write_node_to_index_file(child_node);
    }

    // 마지막 자식 노드의 부모 노드를 새로운 internal 노드로 설정
    Node *last_child_node = read_node_from_index_file(new_right_internal_node->right_node);
    last_child_node->parent_node = new_right_internal_node->file_offset;

    write_node_to_index_file(last_child_node);

    write_node_to_index_file(node);
    write_node_to_index_file(new_right_internal_node);

    return new_right_internal_node;
}
```

앞에서 설명했듯이, 리프 노드와 달리 내부 노드를 분할할 때에는 분할할 기준이 되는 중간 키인 `mid_idx` 의 키를 내부 노드에 넣어주지 않고 바로 부모 노드에 써줍니다.

그리고, 리프 노드와 내부 노드는 `right_node` 의 의미도 다르기 때문에 따로 구현하였습니다.

`right_node` 는 `new_right_internal_node` 는 기존 노드의 `right_node` 를 그대로 가져가면 되고, 기존 노드의 `right_node` 는 `mid_idx` 가 가리키는 노드를 가져가면 됩니다.

그리고 `mid_idx` 의 키는 내부 노드에 저장하지 않고 부모 노드에 올리기 때문에, 노드를 분할하여 키와 자식 노드를 옮기는 반복문에서 시작 위치를  `i + mid_idx + 1` 로 설정해주었습니다.

그리고 `mid_idx` 의 키는 부모 노드에 삽입할 때 기존 노드의 `num_of_keys` 가 가리키는 인덱스에 위치하기 때문에 앞의 `insert_to_parent_node` 함수에서 3번째 인자를 `parent_node->keys[parent_node->num_of_keys]` 로 써준 이유가 됩니다.

---

**아래는 Deletion 기능을 구현한 함수들입니다.** 

## `void delete_key(int key)`

```cpp
void delete_key(int key)
{
    if (root_offset == 0) // [Case 1] tree가 비어있는 경우
    {
        cout << "<Error>" << '\n'
             << "Tree is empty" << '\n';
        return;
    }

    Node *leaf_node = single_key_search(key, false);
    int idx;
    for (idx = 0; idx < leaf_node->num_of_keys; idx++) // key가 존재하는지 확인 : find_key_index 함수를 사용하지 않는 이유는, key의 위치 + 1을 반환하기 때문
        if (leaf_node->keys[idx] == key)
            break;

    if (idx == leaf_node->num_of_keys) // [Case 2] tree에 해당 key가 존재하지 않는 경우
    {
        cout << "<Error>" << '\n'
             << "key not found : " << key << '\n';
        return;
    }

    // [Case 3] tree에 해당 key가 존재하는 경우

    leaf_node->keys.erase(leaf_node->keys.begin() + idx);
    leaf_node->values.erase(leaf_node->values.begin() + idx);
    leaf_node->num_of_keys--;

    if (leaf_node->num_of_keys >= min_num_of_keys) // 삭제 후 leaf node가 underflow가 발생하지 않는 경우 (최소 key 개수를 만족하는 경우)
        write_node_to_index_file(leaf_node);

    else // 삭제 후 leaf node가 underflow가 발생하는 경우 (최소 key 개수보다 작아지는 경우)
    {
        Node *sibling_node = find_sibling_node(leaf_node);

        if (sibling_node != nullptr) // key를 빌려올 수 있는 sibling node가 존재하는 경우
            borrow_key_from_sibling_node(leaf_node, sibling_node);
        else // key를 빌려올 수 있는 sibling node가 존재하지 않는 경우
            merge_nodes(leaf_node);
    }
}
```

먼저, 트리가 비어있거나 트리 내부에 입력 받은 키가 존재하지 않는 경우 에러를 출력하고 종료하도록 

[Case 1, 2]를 통해 예외처리를 해두었습니다.

`single_key_search` 를 통해 키가 존재하는 `leaf_node`를 찾고, 리프 노드에서 `key` 가 존재하는 위치를 저장하는 `idx` 를 구해줍니다. 

주석에도 설명했듯이 `find_key_index` 함수는 `key` 의 위치가 아닌 `key` 가 삽입될 위치를 찾아주는 함수이기 때문에 헷갈리지 않도록 그냥 따로 `idx`를 구하는 코드를 작성하였습니다.

트리에 입력 받은 키가 존재하는 경우, 해당 키가 존재하는 리프 노드에서 키와 대응되는 value를 삭제해줍니다.

삭제한 이후 `leaf_node` 에 저장된 키 개수가 최소 키 개수보다 작지않다면 해당 `leaf_node` 를 `index_file` 에 저장해준 후 바로 종료하면 됩니다.

그런데, 최소 키 개수보다 작아진다면, **리프 노드의 형제 노드에서 키를 빌려오거나**, **부모 노드에서 키를 빌려와서 형제 노드와 병합해야합니다.**

일단 형제 노드에서 키를 빌려올 수 있는 기능은 구현하였지만, 역량 부족으로 인해 부모 노드에서 키를 빌려와서 형제 노드와 병합하는 기능을 하는 `merge_nodes` 함수는 구현하지 못하였습니다.

그럼 형제 노드에서 키를 빌려올 수 있는지 판단하는 `find_sibling_node` 함수를 통해 키를 빌려줄 수 있는 형제 노드를 찾으면, 형제 노드에서 키를 빌려오는 `borrow_key_from_sibling_node` 함수를 호출해주면 됩니다.

그러나 형제 노드에서 키를 빌려올 수 없는 경우는 `find_sibling_node` 함수가 `nullptr` 을 리턴하는데 이 경우에는 부모 노드에서 키를 빌려와서 형제 노드와 병합해야 하는 `merge_nodes` 함수를 호출해야 합니다.

역량 부족으로 인해 구현하지 못한 `merge_nodes` 함수는 만약 제출 기한 이후에 구현에 성공한다면 Late Submission을 통해서라도 제출하도록 하겠습니다.

그럼 형제 노드에서 키를 빌려오는 기능을 구현한 함수를 아래에서 설명하도록 하겠습니다.

## `Node *find_sibling_node(Node *node)`

```cpp
Node *find_sibling_node(Node *node) // key를 빌려올 수 있는 sibling node가 존재하면 return, 존재하지 않으면 nullptr를 return
{
    Node *parent_node = read_node_from_index_file(node->parent_node);

    if (parent_node->left_children[0] == node->file_offset) // 인자로 받은 node가 parent node의 첫번째 자식인 경우 : 오른쪽 sibling node만 가져올 수 있음
    {
        Node *right_sibling_node;
        if (parent_node->num_of_keys == 1) // parent node의 key가 1개인 경우
        {
            right_sibling_node = read_node_from_index_file(parent_node->right_node);

            if (right_sibling_node->num_of_keys > min_num_of_keys) // right sibling node가 key를 빌려줄 수 있는 경우
                return right_sibling_node;
            else // right sibling node가 key를 빌려줄 수 없는 경우
                return nullptr;
        }
        else // parent node의 key가 2개 이상인 경우
        {
            right_sibling_node = read_node_from_index_file(parent_node->left_children[1]);

            if (right_sibling_node->num_of_keys > min_num_of_keys) // right sibling node가 key를 빌려줄 수 있는 경우
                return right_sibling_node;
            else // right sibling node가 key를 빌려줄 수 없는 경우
                return nullptr;
        }
    }

    else if (parent_node->right_node == node->file_offset) // 인자로 받은 node가 parent node의 마지막 자식인 경우 : 왼쪽 sibling node만 가져올 수 있음
    {
        Node *left_sibling_node = read_node_from_index_file(parent_node->left_children[parent_node->num_of_keys - 1]);

        if (left_sibling_node->num_of_keys > min_num_of_keys) // left sibling node가 key를 빌려줄 수 있는 경우
            return left_sibling_node;
        else // left sibling node가 key를 빌려줄 수 없는 경우
            return nullptr;
    }

    else // 인자로 받은 node가 parent node의 중간 자식인 경우 : 양쪽 sibling node 모두 가져올 수 있음
    {
        int idx = 0; // parent_node에서 node의 index를 저장
        while (idx < parent_node->num_of_keys && parent_node->left_children[idx] != node->file_offset)
            idx++;

        Node *left_sibling_node = read_node_from_index_file(parent_node->left_children[idx - 1]);
        if (left_sibling_node->num_of_keys > min_num_of_keys) // left sibling node가 key를 빌려줄 수 있는 경우
            return left_sibling_node;
        else // left sibling node가 key를 빌려줄 수 없는 경우
        {
            if (idx == parent_node->num_of_keys - 1) // right sibling node가 맨 오른쪽에 있는 경우
            {
                Node *right_sibling_node = read_node_from_index_file(parent_node->right_node);
                if (right_sibling_node->num_of_keys > min_num_of_keys) // right sibling node가 key를 빌려줄 수 있는 경우
                    return right_sibling_node;
                else // right sibling node가 key를 빌려줄 수 없는 경우
                    return nullptr;
            }
            else // right sibling node가 중간에 있는 경우
            {
                Node *right_sibling_node = read_node_from_index_file(parent_node->left_children[idx + 1]);
                if (right_sibling_node->num_of_keys > min_num_of_keys) // right sibling node가 key를 빌려줄 수 있는 경우
                    return right_sibling_node;
                else // right sibling node가 key를 빌려줄 수 없는 경우
                    return nullptr;
            }
        }
    }
}
```

해당 함수는 키를 빌려올 수 있는 형제 노드를 찾는 함수입니다. 

인자로 전달 받은 `node`의 좌우 형제 노드를 탐색하며, 좌우 형제 노드 중 키를 빌려줘도 노드의 최소 키 수인 `min_num_of_keys`보다 크거나 같은 경우 키를 빌려줄 수 있습니다.

좌우 형제 노드 중 키를 빌려줄 수 있는 노드가 존재하면 해당 형제 노드를 리턴해주고, 좌우 형제 노드 전부 키를 빌려줄 수 없다면 `nullptr`을 리턴하여 노드를 병합할 수 있도록 하였습니다.

먼저 인자로 전달 받은 노드가 어느 위치에 존재하는지를 기준으로 나누었습니다.

노드가 부모 노드에서 제일 왼쪽에 존재하는 자식 노드인 경우, 오른쪽 형제 노드(`right_sibling_node`)만 탐색하면 되고

노드가 부모 노드에서 제일 오른쪽에 존재하는 자식 노드인 경우, 왼쪽 형제 노드(`left_sibling_node`)만 탐색하면 됩니다.

이외에는 노드가 부모 노드를 기준으로 중간 노드에 위치하는 경우이므로, 왼쪽 형제 노드부터 키를 빌려올 수 있는지 탐색하고, 빌려줄 수 없다면 오른쪽 형제 노드를 탐색하면됩니다.

여기서 오른쪽 형제 노드가 `right_node`인지도 잘 파악해야 하기 때문에 세부하게 경우를 나누었습니다.

결론적으로, 양쪽 형제 노드 중 왼쪽 형제 노드를 먼저 탐색하면서 양쪽 형제 노드 중 키를 빌려줄 수 있는 형제 노드가 존재한다면 해당 형제 노드를 리턴해서, 

`delete_key` 함수에서, 리턴된 형제 노드에서 키를 빌려오는 아래의 `borrow_key_from_sibling_node`를 호출하고, 

빌려줄 수 없는 경우 `nullptr`을 리턴해서 `delete_key` 함수에서 노드를 병합하는 `merge_nodes` 함수를 호출하도록 하였습니다.

## `void borrow_key_from_sibling_node(Node *node, Node *sibling_node)`

```cpp
void borrow_key_from_sibling_node(Node *node, Node *sibling_node) // sibling node로부터 key를 빌려오는 함수
{
    Node *parent_node = read_node_from_index_file(node->parent_node);

    int idx = 0; // parent node에서 node의 index를 저장
    while (idx < parent_node->num_of_keys && parent_node->left_children[idx] != node->file_offset)
        idx++;

    if (idx == parent_node->num_of_keys) // [Case 1] node가 parent node의 마지막 자식인 경우
    {
        // parent_node의 마지막 key를 sibling_node의 마지막 key로 바꿈
        parent_node->keys[parent_node->num_of_keys - 1] = sibling_node->keys[sibling_node->num_of_keys - 1];

        // node의 첫번째 key를 parent_node의 마지막 key로 바꿈
        node->keys.insert(node->keys.begin(), sibling_node->keys[sibling_node->num_of_keys - 1]);
        node->values.insert(node->values.begin(), sibling_node->values[sibling_node->num_of_keys - 1]);
        node->num_of_keys++;

        // sibling_node의 마지막 key 제거
        sibling_node->keys.pop_back();
        sibling_node->values.pop_back();
        sibling_node->num_of_keys--;

        write_node_to_index_file(parent_node);
        write_node_to_index_file(node);
        write_node_to_index_file(sibling_node);
    }
    else if (idx == 0) // [Case 2] node가 parent node의 첫번째 자식인 경우
    {
        // parent_node의 첫번째 key를 sibling_node의 두 번째 key로 바꿈 : [Case 1]과 다르게 sibling_node의 두 번째 key를 옮겨야함
        parent_node->keys[0] = sibling_node->keys[1];

        // sibling_node의 첫번째 key를 node의 마지막 key로 바꿈
        node->keys[node->num_of_keys] = sibling_node->keys[0];
        node->values[node->num_of_keys] = sibling_node->values[0];

        // keys와 values의 크기를 미리 초기화해줬기 때문에, push_back을 사용하면 node의 마지막이 아닌 vector의 마지막에 삽입되서 안됨
        // node->keys.push_back(sibling_node->keys[0]);
        // node->values.push_back(sibling_node->values[0]);
        node->num_of_keys++;

        // sibling_node의 첫번째 key 제거
        sibling_node->keys.erase(sibling_node->keys.begin());
        sibling_node->values.erase(sibling_node->values.begin());
        sibling_node->num_of_keys--;

        write_node_to_index_file(parent_node);
        write_node_to_index_file(node);
        write_node_to_index_file(sibling_node);
    }
    else // [Case 3] node가 parent node의 중간 자식인 경우
    {
        int sibling_idx = 0; // parent node에서 sibling node의 index를 저장
        while (sibling_idx < parent_node->num_of_keys && parent_node->left_children[sibling_idx] != sibling_node->file_offset)
            sibling_idx++;

        if (sibling_idx < idx) // sibling node가 node의 왼쪽에 있는 경우
        {
            // parent_node의 (idx-1) key를 sibling_node의 마지막 key로 바꿈
            parent_node->keys[idx - 1] = sibling_node->keys[sibling_node->num_of_keys - 1];

            // node의 첫번째 key를 parent_node의 sibling_node의 마지막 key로 바꿈
            node->keys.insert(node->keys.begin(), sibling_node->keys[sibling_node->num_of_keys - 1]);
            node->values.insert(node->values.begin(), sibling_node->values[sibling_node->num_of_keys - 1]);
            node->num_of_keys++;

            // sibling_node의 마지막 key 제거
            sibling_node->keys.pop_back();
            sibling_node->values.pop_back();
            sibling_node->num_of_keys--;

            write_node_to_index_file(parent_node);
            write_node_to_index_file(node);
            write_node_to_index_file(sibling_node);
        }
        else // sibling node가 node의 오른쪽에 있는 경우
        {
            if (sibling_idx == parent_node->num_of_keys) // sibling node가 parent node의 마지막 자식인 경우
            {
                // parent_node의 idx key를 sibling_node의 두 번째 key로 바꿈
                parent_node->keys[idx] = sibling_node->keys[1];

                node->keys[node->num_of_keys] = sibling_node->keys[0];
                node->values[node->num_of_keys] = sibling_node->values[0];

                // keys와 values의 크기를 미리 초기화해줬기 때문에, push_back을 사용하면 node의 마지막이 아닌 vector의 마지막에 삽입되서 안됨
                // node->keys.push_back(sibling_node->keys[0]);
                // node->values.push_back(sibling_node->values[0]);
                node->num_of_keys++;

                sibling_node->keys.erase(sibling_node->keys.begin());
                sibling_node->values.erase(sibling_node->values.begin());
                sibling_node->num_of_keys--;

                write_node_to_index_file(parent_node);
                write_node_to_index_file(node);
                write_node_to_index_file(sibling_node);
            }
            else // sibling node가 parent node의 중간 자식인 경우
            {
                // parent_node의 idx key를 sibling_node의 두 번째 key로 바꿈
                parent_node->keys[idx] = sibling_node->keys[1];

                node->keys[node->num_of_keys] = sibling_node->keys[0];
                node->values[node->num_of_keys] = sibling_node->values[0];

                // keys와 values의 크기를 미리 초기화해줬기 때문에, push_back을 사용하면 node의 마지막이 아닌 vector의 마지막에 삽입되서 안됨
                // node->keys.push_back(sibling_node->keys[0]);
                // node->values.push_back(sibling_node->values[0]);
                node->num_of_keys++;

                sibling_node->keys.erase(sibling_node->keys.begin());
                sibling_node->values.erase(sibling_node->values.begin());
                sibling_node->num_of_keys--;

                write_node_to_index_file(parent_node);
                write_node_to_index_file(node);
                write_node_to_index_file(sibling_node);
            }
        }
    }
}
```

해당 노드는 `find_sibling_node` 에서 키를 빌려줄 수 있는 `sibling_node` 를 찾은 경우, 해당 형제 노드에서 키를 빌려오는 함수입니다.

키를 빌려올 때는 단순히 아무 키나 빌려오는 것이 아니라, 빌려올 형제 노드가 `right_sibling_node` 인지 `left_sibling_node` 인지에 따라 형제 노드의 첫 번째 키를 빌려올지 마지막 키를 빌려올지 달라지며, 부모 노드의 키도 어떤 값으로 업데이트해야할지 달라지기 때문에 Case를 나누어서 구현해줘야합니다.

크게 [Case 1, 2, 3]로 키를 받는 노드가 `parent_node` 의 제일 왼쪽 노드인지, 중간 노드인지, 제일 오른쪽 노드인지를 구분하고,

각 케이스 내부에서도 `sibling_node` 가 키를 받는 `node`의 왼쪽 노드인지, 오른쪽 노드인지에 따라 몇 번째 키를 받고, 부모의 몇 번째 키 인덱스를 업데이트해야 하는지 다르기 때문에 상세히 나눈 후 주석으로 전부 설명을 덧붙여뒀습니다.

해당 함수가 수행되면, `sibling_node` 에서 `node` 에 적절한 키를 빌려주고 `parent_node` 에도 적절한 키를 업데이트해준 후, 인덱스 파일에 업데이트된 `parent_node`, `node`, `sibling_node` 를 써주며 업데이트해주면 함수의 수행 목적이 끝나게 됩니다.

## `void merge_nodes(Node *node)`

부모 노드에서 키를 빌려와서 형제 노드와 병합하는 기능은 역량 부족으로 구현하지 못하였습니다.

만약 Late Submission 기한 내에 구현하게 되면 업데이트 하여 제출하도록 하겠습니다.

# 4. Testing

먼저, 과제 명세와 함께 제공된 `data` 디렉토리에 존재하는 `input.csv` 파일에 대하여,

최대 자식 노드의 개수인 `max_num_of_child_nodes` 값을 3으로 설정해주어서 Creation을 하고 Insertion 한 이후, 각 Key들에 대해 Single Search Key 기능을 수행한 결과는 아래와 같습니다.

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/c1a4bb62-165b-4455-a08f-b5c1b44f1d03/image.png)

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/fa1d1c6a-1ebc-4959-8303-b290f5b36086/image.png)

Insertion 해주지 않은 Key인 100을 제외하고는 전부 노드를 잘 순회하여 `value` 를 출력해주는 것을 확인해볼 수 있었습니다.

Ranged Search 기능을 통해 `start_key`와 `end_key`의 범위를 **0~50**, **50~100**, **100~200**까지 테스트해봤을 때도 아래와 같이 결과가 잘 나오는 것을 확인할 수 있었습니다.

**100~200**의 경우 키가 존재하지 않기 때문에 아무 키도 출력하지 않습니다.

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/467c55d0-2b40-4740-a946-699f19fcc00e/image.png)

그리고, 추가적으로 테스트해보기 위해 10만개의 <Key, Value> pairs를 생성하여 Insertion, Single Search Key, Ranged Search 기능을 테스트해보았습니다.

먼저 아래와 같이 `max_num_of_child_nodes` 값을 10으로 정하여 Creation 해준 후 Insertion 해주면 정상적으로 Insertion이 완료되었고,

Single Key Search와 Ranged Search를 해봤을 때도 아래와 같이 `key`에 해당하는 `value`가 잘 출력되는 것을 확인할 수 있었습니다.

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/72c802dc-33b9-4924-b59e-429c4832d03b/image.png)

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/f44ffd3c-ab39-471a-b9a4-645da3388831/image.png)

그리고 Deletion 기능은 완벽히 구현하지는 못하였지만, 구현한 기능에 대해서만 적용할 수 있는 테스트 케이스를 설명드리도록 하겠습니다.

앞에서 최대 자식 노드의 개수인 `max_num_of_child_nodes` 값을 3으로 설정해주어서 Creation을 하고 `input.csv` 파일을 Insertion 한 이후의 아래 상태에서 Deletion 기능을 수행해보겠습니다.

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/09c925da-8519-475b-b62c-f139e1c012d9/image.png)

먼저, `delete_test.csv` 파일에서 Key 26과 10을 차례대로 Deletion 하는 경우를 생각해보면,

해당 키가 존재하는 리프 노드에서 키의 삭제가 발생해도 `min_num_of_keys` 인 1보다 크거나 같기 때문에 형제 노드에서 키를 빌려오거나 병합하지 않아도 되서 구현한 Deletion기능 내에서 잘 동작하여, 아래와 같은 트리 구조를 잘 따라가는 것을 확인할 수 있습니다.

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/7170da71-d95c-4e69-93ff-d5a29bb2684d/image.png)

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/d89b7b9e-83e8-44c1-954d-45fbe322e357/image.png)

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/21ab4406-7471-498e-9807-784053a054b6/image.png)

참고로, Key 9와 20의 부모 노드가 그림과 달리 10으로 다르지만, 해당 부분은 트리의 구현에 상관이 없는 부분으로 생각하여 업데이트해주지 않았습니다.

이제 여기서 Key 37을 Deletion하는 경우, 37이 존재하는 리프 노드에서 키를 삭제하면 최소 키의 개수보다 작아지게 됩니다.

따라서, 오른쪽의 노드에서 키를 빌려와서 병합해야 하고 이 기능은 `find_sibling_node` 함수와 `borrow_key_from_sibling_node` 함수에서 구현하였기 때문에 아래와 같이 잘 동작하는 것을 확인할 수 있습니다.

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/b3716095-e3cc-480b-890d-df8de6f48cf3/image.png)

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/4a5c15d7-44bd-46ee-80bc-f05b36c49eec/image.png)

그런데, 여기서 Key 68을 Deletion하게 되면, 오른쪽 형제 노드에서 키를 빌려올 수 없는 상황이기 때문에 `merge_nodes` 함수를 통해 형제 노드와 병합해야합니다. 

하지만, 이 부분을 역량 부족으로 구현하지 못하여 68이 아래와 같이 삭제는 되지만, 트리의 구조가 틀려지는 결과가 발생합니다.

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/52935b3a-8a6b-4957-b469-d9f424da83af/image.png)

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/7cb286bb-5bc6-4e68-9f35-dce2b28c30cd/a6fa4033-4930-48a5-a4b7-5a22c8eb0b6e/image.png)

이 부분은 추후 구현할 수 있다면, 구현을 완료하여 Late Submission이 가능한 경우 제출하도록 하겠습니다.

그럼 여기까지 Document를 마치겠습니다. 읽어주셔서 감사합니다.