## Implementation Note

- 2015.12.04 @ `Kala Kuo`

[TOC]

---

### HashTable

``` cpp
const double LOAD_FACTOR = 0.75;

class ListNode{
    public:
        ListNode(int k = 0, int d = 0):key(k), data(d), next(NULL){}

        int key, data;
        ListNode *next;
};

class HashTableNode{
    public:
        HashTableNode():bcount(0), next(NULL){}

        int bcount;
        ListNode *next;
};

class HashTable{
    public:
        HashTable(int size = 192):tsize(size/LOAD_FACTOR), count(0), 
            Table(new HashTableNode*[size]) {
            for(int i=0;i<tsize;++i) Table[i] = new HashTableNode;
        }

        void Rehash(){
            int old_size = tsize;
            HashTableNode **old_table = Table;
            tsize = tsize*2;
            Table = new HashTableNode*[tsize];
            for(int i=0;i<tsize;++i) Table[i] = new HashTableNode;
            cout << "### Rehash to Size = " << tsize << " ###" << endl;
            if(!Table){
                cout << "Allocation failed!" << endl;
                return;
            }
            ListNode *tmp, *tmp2;
            for(int i=0;i<old_size;++i){
                for(tmp = old_table[i]->next; tmp; tmp = tmp->next){
                    int key = Hash(tmp->data);
                    tmp2 = tmp; //tmp = tmp->next;
                    tmp2->next = Table[key]->next;
                    Table[key]->next = tmp2;
                }
            }
            delete [] old_table;
        }

        int Hash(int key){
            return (key%tsize);
        }

        bool Include(int data){
            ListNode *tmp = Table[Hash(data)]->next;
            while(tmp){
                if(tmp->data==data)
                    return true;
                tmp = tmp->next;
            }
            return false;
        }

        int Insert(int data){
            if(Include(data))  return 0;
            int key = Hash(data);
            ListNode *newNode = new ListNode(key, data); 
            if (!newNode) { 
                cout << "Out of Space" << endl;
                return -1;
            }
            newNode->next = Table[key]->next;
            Table[key]->next = newNode;
            Table[key]->bcount++;
            count++;
            if(count/tsize > LOAD_FACTOR) Rehash(); // Rehash
            return 1;
        }

        void Print(){
            cout << "#### Hash Table (" << count << " " << tsize << ") #####" << endl;
            for(int i=0; i<tsize; ++i){
                ListNode *tmp = Table[i]->next;
                bool flag = false;
                while(tmp){
                    cout << tmp->data << "(" << tmp->key <<  ") ";
                    tmp = tmp->next;
                    flag = true;
                }
                if ( flag ) cout << endl;
            }
        }

    private:
        int tsize;
        int count;
        HashTableNode **Table;
};
```

--- 

### Graph

``` cpp
class ListNode{
    public:
        ListNode(string n):name(n), next(NULL){}

        string name;
        ListNode *next;
};

// Queue by List
class Queue{
    public:
        Queue():front(NULL), rear(NULL) { }
        ~Queue() { DeleteQueue(); }

        bool IsEmptyQueue(){
            return (front == NULL);
        }

        void EnQueue(string name){
            ListNode *newNode = new ListNode(name);
            if(rear) rear->next = newNode;
            rear = newNode;
            if(front==NULL) front = rear;
        }

        string DeQueue(){
            if(IsEmptyQueue()){ 
                cout << "Queue is empty" << endl;
                return 0;
            } else {
                ListNode *tmp = front;
                string name = front->name;
                front = front->next;
                //delete tmp; // Strange warning
                return name;
            }
        }

        void DeleteQueue(){
            ListNode *tmp;
            while(front){
                tmp   = front;
                front = front->next;
                delete tmp;
            }
        }

        int Size(){
            if (IsEmptyQueue()) return 0;
            int size = 1;
            ListNode *tmp = front;
            while(tmp = tmp->next) size++;
            return size;
        }

        void Print(){
            ListNode *tmp = front;
            while(tmp) {
                cout << tmp->name << " ";
                tmp = tmp->next;
            } 
            cout << endl;
            return ;
        }

    private:
        ListNode *front, *rear;
};

class AdjNode{
    public:
        AdjNode():flag(false), Adj(NULL){}

        inline bool Visited(){ 
            return flag;
        }

        inline void Set() {
            flag = true;
        }

        inline void Reset() {
            flag = false;
        }

        inline ListNode* Head() { 
            return Adj;
        }

        void Push(string n){
            ListNode *newNode = new ListNode(n);
            if(Adj) {
                ListNode *tmp = Adj;
                while(tmp->next) tmp = tmp->next;
                tmp->next = newNode; 
            } else { 
                Adj = newNode;
            }
        }

        void Print(){
            ListNode *tmp = Adj;
            while(tmp) {
                cout << tmp->name << " ";
                tmp = tmp->next;
            }
            cout << endl;
        }

    private:
        bool flag;
        ListNode *Adj;
};

class Graph{
    public:
        Graph(){}

        void InsertNode(string name, string adjnode_name){
            if (m.find(name)==m.end()){
                AdjNode* adjnode = new AdjNode();
                adjnode->Push(adjnode_name);
                m[name] = adjnode;
            } else {
                m[name]->Push(adjnode_name);
            }
        }

        void Print(){
            cout << "===== Print Graph =====" << endl;
            for( auto& a: m){
                cout << a.first << ": ";
                a.second->Print();
            }
            cout << "=======================" << endl;
        }

        void ResetFlag(){
            for( auto& a: m)
                a.second->Reset();
        }

        void DFS_Traversal(string name){
            if(!m[name]->Visited()){
                cout << name << " ";
                m[name]->Set();

                // Check child node
                ListNode* tmp = m[name]->Head();
                while(tmp){
                    DFS_Traversal(tmp->name);
                    tmp = tmp->next;
                }
            }
        }

        void BFS_Traversal(string name){
            Queue q;
            q.EnQueue(name);
            while(!q.IsEmptyQueue()){
                string n = q.DeQueue();
                if(m[n]->Visited()) continue;

                cout << n << " ";
                m[n]->Set();

                // Add child node to queue
                ListNode* tmp = m[n]->Head();
                while(tmp){
                    q.EnQueue(tmp->name);
                    tmp = tmp->next;
                }
            }
        }

    private:
        map<string, AdjNode*> m;
};

```

---

### Heap

``` cpp
class Heap{
    public:
        Heap(int size = 10):count(0), capacity(size), array(new int[size]){}
        ~Heap() { DestroyHeap(); }

        int Parent(int i){
            if(i<=0||i>=count)
                return -1;
            return (i-1/2);
        }

        int LeftChild(int i){
            int left = 2 * i + 1;
            if(left>=count)
                return -1;
            return left;
        }

        int RightChild(int i){
            int right = 2 * i + 2;
            if(right>=count)
                return -1;
            return right;
        }

        int GetMaximum(){
            if(count==0) 
                return -1;
            return array[0];
        }

        void PercolateDown(int i){
            int max;
            int l = LeftChild(i);
            int r = RightChild(i);
            if(l!=-1 && array[l] > array[i])
                max = l;
            else 
                max = i;
            if(r!=-1 && array[r] > array[max])
                max = r;
            if(max!=i){
                int tmp = array[i];
                array[i] = array[max];
                array[max] = tmp;
                PercolateDown(max);
            }
        }

        int DeleteMax(){
            if(count==0) 
                return -1;
            int data = array[0];
            array[0] = array[count-1];
            count--;
            PercolateDown(0);
            return data;
        }

        int Insert(int data){
            if(count==capacity) 
                ResizeHeap();
            int i = count;
            count++;
            while(i>0 && data > array[(i-1)/2]){
                array[i] = array[(i-1)/2];
                i = (i-1)/2;
            }
            array[i] = data;
        }

        void ResizeHeap(){
            int *array_old = array;
            array = new int[capacity*2];
            if(array==NULL) {
                cout << "Memory Error" << endl;
                return;
            }
            for(int i=0;i<capacity;++i)
                array[i] = array_old[i];
            capacity *= 2;
            delete array_old;
        }

        void BuildHeap(const vector<int>& A){
            int size = A.size();
            while(size > capacity)
                ResizeHeap();
            for(int i=0; i<size; ++i)
                array[i] = A[i];
            count = size;
            for(int i=(size-1)/2; i>=0; --i)
                PercolateDown(i);
        }

        void DestroyHeap(){
            delete array;
        }

        void Print(){
            for(int i=0;i<count;++i)
                cout << array[i] << " ";
            cout << endl;
        }

    // For HeapSort
    //private:
        int *array;
        int count;
        int capacity;
        int heap_type; // Min or Max
};

```

---

### Queue

``` cpp
class ListNode{
    public:
        ListNode():data(0), next(NULL){}

        int data;
        ListNode *next;
};

// Queue by List
class Queue{
    public:
        Queue():front(NULL), rear(NULL) { }
        ~Queue() { DeleteQueue(); }

        bool IsEmptyQueue(){
            return (front == NULL);
        }

        void EnQueue(int data){
            ListNode *newNode = new ListNode();
            newNode->data = data;
            newNode->next = NULL;
            if(rear) rear->next = newNode;
            rear = newNode;
            if(front==NULL) front = rear;
        }

        int DeQueue(){
            if(IsEmptyQueue()){ 
                cout << "Queue is empty" << endl;
                return 0;
            } else {
                ListNode *tmp = front;
                int data = front->data;
                front = front->next;
                //delete tmp; // Strange warning
                return data;
            }
        }

        void DeleteQueue(){
            ListNode *tmp;
            while(front){
                tmp   = front;
                front = front->next;
                delete tmp;
            }
        }

        int Size(){
            if (IsEmptyQueue()) return 0;
            int size = 1;
            ListNode *tmp = front;
            while(tmp = tmp->next) size++;
            return size;
        }

        void Print(){
            ListNode *tmp = front;
            while(tmp) {
                cout << tmp->data << " ";
                tmp = tmp->next;
            } 
            cout << endl;
            return ;
        }

    private:
        ListNode *front, *rear;
};

```

---

### Queue by Heap

``` cpp
struct Compare{ 
    bool operator()(const pair<int,int>& lhs, const pair<int,int>& rhs){
        return lhs.first < rhs.first;
    }
};
class Queue {
    public: 
        // Use decreasing Timestamp for FIFO
        void Push(int x) { max_heap_.emplace(timestamp_--, x); } 

        int Pop() {
            int val = max_heap_.top().second;
            max_heap_.pop();
            return val;
        }

        const int& Peak() const { return max_heap_.top().second; } 

    private:
        int timestamp_ = 0;
        priority_queue<pair<int,int>, vector<pair<int,int>>, Compare> max_heap_;
};
```

---

### Queue by Two Stacks

``` cpp
class Queue{
    public:
        Queue():s1(new Stack()), s2(new Stack()){}

        void EnQueue(int data){
            s1->Push(data);
        }

        int DeQueue(){
            if(!s2->IsEmptyStack()) 
                return s2->Pop();
            else {
                while(!s1->IsEmptyStack())
                    s2->Push(s1->Pop());
                return s2->Pop();
            }
        }

    private:
        Stack *s1;
        Stack *s2;
};
```

``` cpp
class Queue{
    public: 
        void Enqueue(int x) { A_.emplace(x); }
        int Dequeue(){
            if (B_.empty()){
                while(!A_.empty()){
                    B_.emplace(A_.top());
                    A_.pop();
                }
            }

            if (B_.empty()) {
                 //throw length_error("empty queue"); 
            }

            int ret = B_.top();
            B_.pop();
            return ret;
        }
    private:
        stack<int> A_, B_;
};
```

---

### Queue by Circular Array

``` cpp
class ArrayQueue{
    public:
        ArrayQueue(int size = 10):front(-1), rear(-1), capacity(size), array(new int[size]){}

        bool IsEmptyQueue(){ 
            return (front == -1);
        }

        bool IsFullQueue(){
            return ((rear + 1) % capacity == front);
        }

        int QueueSize(){
            return (capacity - front + rear + 1) % capacity;
        }

        int EnQueue(int data){
            if(IsFullQueue()) 
                cout << "Queue Overflow" << endl;
            else { 
                rear = (rear + 1) % capacity; 
                array[rear] = data;
                if(front == -1) 
                    front = rear;
            }
        }

        int DeQueue(){
            int data = 0;
            if(IsEmptyQueue()){
                cout << "Queue is Empty" << endl;
                return 0;
            } else {
                data = array[front];
                if(front == rear)
                    front = rear = -1;
                else front = (front+1) % capacity;
            }
            return data; 
        }

        void DeleteQueue(){
            if (array) delete array;
        }

    private:
        int front, rear;
        int capacity;
        int *array;
};
```

---

### Stack

``` cpp
class ListNode{
    public:
        ListNode():data(0), next(NULL){}

        int data;
        ListNode *next;
};

// Stack by List
class Stack {

    public:
        Stack():top(NULL){}
        ~Stack(){ DeleteStack(); }

        void Push(int data){
            ListNode *tmp = new ListNode;
            if (!tmp) return;
            tmp->data = data;
            tmp->next = top;
            top = tmp;
        }

        bool IsEmptyStack(){
            return top == NULL;
        }

        int Pop(){
            int data;
            ListNode *tmp;
            if(IsEmptyStack()) return INT_MIN;
            tmp  = top;
            top  = top->next;
            data = tmp->data;
            delete tmp;
            return data;
        }

        int Top(){
            if(IsEmptyStack()) return INT_MIN;
            return top->data;
        }

        void DeleteStack(){
            ListNode *tmp, *p = top;
            while(p->next){
                tmp = p->next;
                p->next = tmp->next;
                delete tmp;
            }
            delete p;
        }

    private:
        ListNode *top; 
};
```

---

<a name="stack-by-two-queues"></a>

### Stack by Two Queues

``` cpp
class Stack{
    public: 
        Stack():q1(new Queue()), q2(new Queue()) {}

        void Push(int data){
            if (q1->IsEmptyQueue()) 
                q2->EnQueue(data);
            else 
                q1->EnQueue(data);
        }

        int Pop(){
            int i,size;
            if(q2->IsEmptyQueue()){
                size = q1->Size();
                i = 0;
                while ( i<size-1 ){
                    q2->EnQueue(q1->DeQueue());
                    i++;
                } 
                return q1->DeQueue();
            } else { 
                size = q2->Size();
                i = 0;
                while ( i<size-1 ){
                    q1->EnQueue(q2->DeQueue());
                    i++;
                } 
                return q2->DeQueue();
            }
        }

        void Print(){
            if(q2->IsEmptyQueue()){
                q1->Print();
            } else {
                q2->Print();
            }
        }

    private:
        Queue *q1;
        Queue *q2;
};
```

---

### Stack by Heap

``` cpp
struct Compare{ 
    bool operator()(const pair<int,int>& lhs, const pair<int,int>& rhs){
        return lhs.first < rhs.first;
    }
};
class Stack {
    public: 
        // Use increasing Timestamp for LIFO
        void Push(int x) { max_heap_.emplace(timestamp_++, x); }

        int Pop() {
            int val = max_heap_.top().second;
            max_heap_.pop();
            return val;
        }

        const int& Peak() const { return max_heap_.top().second; } 

    private:
        int timestamp_ = 0;
        priority_queue<pair<int,int>, vector<pair<int,int>>, Compare> max_heap_;
};
```

---



---

## Sort

### Quick Sort

``` cpp
// Quick sort (From Practical Programming)
int partition( vector<int>& vec, int lo, int hi) { 
   int pivot = vec[(lo+hi)/2]; 

   // 
   // lo==hi will make one time self-swap
   // and will make lo=lo+1, which end this recursive loop
   //
   while ( lo<=hi )
   {
      // 
      // lo/hi approach pivot, and at the end, 
      // one of it will become index of pivot 
      // and will change pivot to correct position
      //
      while ( vec[lo] < pivot ) lo++;  
      while ( pivot < vec[hi] ) hi--; 

      if ( lo<=hi ) {
         swap(vec[lo++], vec[hi--]);
      }
   }
   return lo;
}
void qSort1(vector<int>& vec, int lo, int hi) { 

   int index = partition(vec, lo, hi);

   // index -1 to comply with index is return by lo+1
   if ( lo < index-1 )
      qSort1( vec, lo, index-1 );

   if ( index < hi ) 
      qSort1( vec, index, hi);
}
```

``` cpp
//  Programming Pearls 11-3
void qSort2(vector<int>& vec, int lo, int hi){
    if ( lo>=hi ) return;
    swap(vec[lo], vec[(lo+hi)/2]);
    int t = vec[lo];
    int i = lo;
    int j = hi+1;
    int temp;
    for(;;) {
        do i++; while ( i<=hi && vec[i] < t );
        do j--; while ( vec[j] > t );
        if ( i > j ) break;
        temp = vec[i]; vec[i] = vec[j]; vec[j] = temp;
    }
    swap(vec[lo],vec[j]);
    qSort2(vec, lo, j-1);
    qSort2(vec, j+1, hi);
}
```

---

### Selection Sort

``` cpp
void select_sort(vector<int>& vec){
    int temp;
    for ( int i=0; i<vec.size()-1; ++i ){
        for ( int j=i; j<vec.size(); ++j ){
            if ( vec[j] < vec[i] ){
                temp = vec[i]; vec[i] = vec[j]; vec[j] = temp;
            }
        }
    }
}
```

---

### Shell Sort

``` cpp
void shell_sort(vector<int>& vec){
    int h, temp;
    for ( h=1; h<vec.size(); h=3*h+1 ) ;
    for (;;){
        h/=3;
        if ( h < 1 ) break;
        for (int i=h; i<vec.size(); ++i) {
            for (int j=i; j>=h; j-=h) {
                if (vec[j-h] < vec[j])
                    break;
                temp = vec[j-h]; vec[j-h] = vec[j]; vec[j] = temp;
            }
        }
    }
}
```

---

### Merge Sort

``` cpp
void merge( vector<int>& vec, int lo, int mid, int hi) { 
   vector<int> help(vec.size(),0); 
   for ( int i=lo; i<=hi; i++ )  
      help[i]=vec[i];

   int helplo = lo; 
   int helphi = mid+1;
   int cur    = lo;

   while( helplo<=mid && helphi<=hi ){
      if ( help[helplo] <= help[helphi] ){
         vec[cur++]=help[helplo++];
      }
      else{
         vec[cur++]=help[helphi++];
      }
   }


   int res = mid - helplo;

   // 
   // Re-Put Left side remain into Vector
   // Note: i<=res , equal is NEED!!
   for (int i=0;i<=res;i++) {
      vec[cur+i]=help[helplo+i];   
   }
}

void mergeSort(vi& vec, int lo, int hi) { 
   if ( lo < hi ){
      int mid = (lo+hi)/2; 
      mergeSort(vec,  lo,  mid);
      mergeSort(vec, mid+1, hi); // +1 at Right Side
      merge(vec, lo, mid, hi);
   }
}
```

---

### Heap Sort

``` cpp
void HeapSort(const vector<int>& vec){
    vector<int> result;
    Heap h;
    h.BuildHeap(vec);
    int i, tmp;
    for(int i=vec.size()-1; i>0; --i){
        tmp = h.array[0];
        h.array[0] = h.array[h.count-1];
        h.array[h.count-1] = tmp;
        result.push_back(tmp);
        h.count--;
        h.PercolateDown(0);
    }

    result.push_back(h.array[0]);
    reverse(result.begin(), result.end());
    for(const int i:result)
        cout << i << " ";
    cout << endl;
}
```

---

## Special

### Trie

- [Leetcode](https://leetcode.com/problems/implement-trie-prefix-tree/)

``` cpp
class TrieNode {
public:
    // Initialize your data structure here.
    TrieNode(): isWord(false), size(0){
      memset(ary, 0, 26*sizeof(TrieNode*));
    }
  
    int size;
    bool isWord;
    TrieNode* ary[26];                    // 56ms
    //vector<TrieNode*> *vec;             // 84ms
    //unordered_map<char,TrieNode*> db;   // 156ms
};

class Trie {
public:
    Trie() {
        root = new TrieNode();
    }

    // Inserts a word into the trie.
    void insert(string word) {
      aux = root;
      for(auto v:word) {
        if(aux->ary[v-'a']==0) {
          aux->ary[v-'a'] = new TrieNode();
        }
        aux = aux->ary[v-'a'];
      }
      aux->isWord = true;
    }

    // Returns if the word is in the trie.
    bool search(string word) {
      aux = root;
      for(auto v:word) { 
        if(aux->ary[v-'a']==0) return false; 
        aux = aux->ary[v-'a'];
      }
      return aux->isWord;
    }

    // Returns if there is any word in the trie
    // that starts with the given prefix.
    bool startsWith(string prefix) {
      aux = root;
      for(auto v:prefix) { 
        if(aux->ary[v-'a']==0) return false; 
        aux = aux->ary[v-'a'];
      }
      return true;
    }

private:
    TrieNode *root, *aux;
};
```

---

### Rabin Karp

``` cpp
// 7.14 Find the first occurrence of a substring
const int kBase = 26, kMod = 997;
int RabinKarp(const string& t, const string& s){
    if (s.size() > t.size()) return -1;

    int t_hash = 0, s_hash = 0;
    int power_s = 1;
    for(int i=0;i<s.size();i++){
        power_s = i ? power_s * kBase % kMod : 1;
        t_hash  = (t_hash * kBase + t[i]) % kMod; 
        s_hash  = (s_hash * kBase + s[i]) % kMod; 
    }

    for(int i = s.size(); i < t.size(); ++i) { 
        if ( t_hash == s_hash && !t.compare(i-s.size(), s.size(), s)){
            return i - s.size();
        }
        t_hash -= (t[i-s.size()] * power_s) % kMod;
        if(t_hash < 0) t_hash += kMod; 
        t_hash = (t_hash * kBase + t[i]) % kMod;
    }

    if ( t_hash == s_hash && t.compare(t.size() - s.size(), s.size(), s) == 0 ) {
        return t.size() - s.size();
    }
    return -1;
}
```

---

### Binary Indexed Tree

- Problem:  [Range Sum Query - Mutable](https://leetcode.com/problems/range-sum-query-mutable/)

``` cpp
// Binary Indexed Tree
// https://leetcode.com/discuss/70191/share-my-c-solution-1700ms-using-tree-array
// Ref: http://www.csie.ntnu.edu.tw/~u91029/Sequence.html
// Slide: http://www.slideshare.net/DanielChou/ss-7792670
class NumArray {
  public:
    NumArray(vector<int> &nums) {
      sz = nums.size();
      num = vector<int>(sz+1, 0);
      sum = vector<int>(sz+1, 0);
      for(int i=0; i<sz; i++) {
        update(i, nums[i]);
      }
    }

    void update(int idx, int val) {
      int oldv = num[idx+1];
      for(int i = idx+1; i<=sz; i+= (i&-i)) {
        sum[i] = sum[i] - oldv + val;
      }
      num[idx+1] = val;
    }

    int sumRange(int i, int j) {
      return getSum(j+1) - getSum(i);
    }

    int getSum(int idx) {
      int ret = 0;
      for(int i=idx; i>0; i-=(i&-i)) {
        ret += sum[i];
      }
      return ret;
    }
  private :
    int sz;
    vector<int> num;
    vector<int> sum;
}
```

---

### Normal Median

``` cpp
int partition(vector<int>& nums, int lo, int hi) {
  int piv = nums[lo+(hi-lo)/2];
  while(lo<=hi){
    while(nums[lo]<piv) lo++;
    while(piv<nums[hi]) hi--;
    if ( lo <= hi ) swap(nums[lo++],nums[hi--]);
  }
  return lo;
}

int findMedian(vector<int>& nums){
  if(nums.size()==0) return -1;
  if(nums.size()==1) return nums[0];
  int n = nums.size()/2, lo = 0, hi = nums.size()-1;
  int piv = partition(nums,0,hi);
  while(piv!=n){
    if(piv>n) {
      hi = piv-1;
    } else {
      lo = piv;
    }
    piv = partition(nums,lo,hi);
  }
  return nums[piv];
}
```

---

### Median of Two Sorted Array

``` cpp
// https://leetcode.com/discuss/41621/very-concise-iterative-solution-with-detailed-explanation
double findMedianSortedArrays(vector<int>& nums1, vector<int>& nums2) {
  int N1 = nums1.size();
  int N2 = nums2.size();

  // Make sure A2 is the shorter one.
  if (N1 < N2) return findMedianSortedArrays(nums2, nums1);

  // If A2 is empty
  if (N2 == 0) return ((double)nums1[(N1-1)/2] + (double)nums1[N1/2])/2; 

  int lo = 0, hi = N2 * 2;
  while (lo <= hi) {
    int mid2 = (lo + hi) / 2;   // Try Cut 2 
    int mid1 = N1 + N2 - mid2;  // Calculate Cut 1 accordingly

    // Get L1, R1, L2, R2 respectively
    double L1 = (mid1 == 0) ? INT_MIN : nums1[(mid1-1)/2]; 
    double L2 = (mid2 == 0) ? INT_MIN : nums2[(mid2-1)/2];
    double R1 = (mid1 == N1 * 2) ? INT_MAX : nums1[(mid1)/2];
    double R2 = (mid2 == N2 * 2) ? INT_MAX : nums2[(mid2)/2];

    // A1's lower half is too big; need to move C1 left (C2 right)
    if (L1 > R2) lo = mid2 + 1;    
    // A2's lower half too big; need to move C2 left.
    else if (L2 > R1) hi = mid2 - 1;   
    // Otherwise, that's the right cut.
    else return (max(L1,L2) + min(R1, R2)) / 2; 
  }
  return -1;
}
```

---

### LRU Cache

``` cpp
// @ afernandez90
// https://leetcode.com/discuss/20619/c-11-code-74ms-hash-table-list
// Using the new C++11 unordered_map and a list. The good thing about lists is that iterators are never invalidated by modifiers (unless erasing the element itself). This way, we can store the iterator to the corresponding LRU queue in the values of the hash map. Since using erase on a list with an iterator takes constant time, all operations of the LRU cache run in constant time.
class LRUCache{  
  typedef list<int> LI;
  typedef pair<int, LI::iterator > LII;
  typedef unordered_map<int, LII> HLII;

  int cap;
  LI _q;
  HLII _db;

  public:
    LRUCache(int capacity) {
      cap = capacity;
      _q.clear();
      _db.reserve(capacity);
    }

    void touch(HLII::iterator itr){
      int key = itr->first;
      _q.erase(itr->second.second);
      _q.push_front(key);
      itr->second.second = _q.begin();
    }

    int get(int key) {
      auto itr = _db.find(key);
      if ( itr==_db.end() ) return -1;
      touch(itr);
      return itr->second.first;
    }

    void set(int key, int value) {
      auto itr = _db.find(key);
      if ( itr!=_db.end() ) touch(itr);
      else { 
        if ( _db.size()==cap ) {
          _db.erase(_q.back());
          _q.pop_back();
        }
        _q.push_front(key);
      }
      _db[key] = {value,_q.begin()}; 
    }
};
```

---

## Algorithm

### Morris Algorithm - Inorder Traversal

``` cpp
// Morris algorithm 
// O(n) time, O(1) space
// https://leetcode.com/discuss/36713/solutions-iterative-recursive-traversal-different-solutions
// Ref: http://www.cnblogs.com/AnnieKim/archive/2013/06/15/morristraversal.html
vector<int> inorderTraversal(TreeNode* root) {
  vector<int> ans;
  if(!root) return ans;

  TreeNode *ptr = root, *pre;
  while(ptr){
    if(ptr->left){
      pre = ptr->left;

      // Find the right-most node;
      while( pre->right && pre->right!=ptr )
        pre = pre->right; 

      if(!(pre->right)) {
        // 1. If this node have no right node, create back-link 
        pre->right = ptr; 
        ptr = ptr->left;
      } else {
        // 3. Recover the back-link
        pre->right = NULL;
        ans.push_back(ptr->val);
        ptr = ptr->right; 
      }
    } else {
      // 2. Use the back-link 
      ans.push_back(ptr->val);
      ptr = ptr->right; 
    }
  }
  return ans;
}
```

---

### Longest Palindromic Substring

- Manacher algorithm 
- [Ref1](http://articles.leetcode.com/2011/11/longest-palindromic-substring-part-ii.html), [Ref2](http://www.felix021.com/blog/read.php?2040)

``` cpp
// 12212321 to $#1#2#2#1#2#3#2#1#
string newStr(string s){
  char out[s.length()*2+3];
  out[0] = '$'; out[1] = '#'; 
  for(int i=0;i<s.length();i++){
    out[i*2+2] = s[i];
    out[i*2+3] = '#';
  }
  out[s.length()*2+2] = '\0';
  return out;
}

// manacher algorithm
// O(n) time, O(n) space
string longestPalindrome(string s) {
  if ( s.length() < 2 ) return s;

  // New string to handle even and odd palindorme
  string ns = newStr(s); 
  vector<int> p(ns.length(),0); 

  int id = 0, mx = 0;
  for(int i=1;i<ns.length();i++){
    // Default: 0  
    p[i] = mx > i ? min(p[2*id-i], mx-i) : 0;

    while( ns[i+1+p[i]]==ns[i-1-p[i]]) p[i]++;
    if ( i + p[i] > mx ) {
      mx = i + p[i];
      id = i; 
    }
  }

  int max = 0, pos = 0; 
  for(int i=1;i<p.size();i++) { 
    if ( p[i] > max ) { 
      max = p[i]; 
      pos = i;
    }
  }
  return s.substr((pos-1-max)/2, max);
}
```

---