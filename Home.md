## LeetCode Note
- [Problems](https://leetcode.com/problemset/algorithms/)
- [C/C++ Tricks](http://www.dylanleigh.net/notes/c-cpp-tricks.html)

---

### 1 Two Sum

- Map/HashTable can lead to O(n) in time by O(n) in memory

``` cpp
vector<int> twoSum(vector<int>& nums, int target) {
  map<int,int> m;
  vector<int> vec;
  for( int i=0;i<nums.size();i++){
    if ( m.find(target-nums[i])!=m.end()) { 
      int other = m[target-nums[i]];
      if ( other > i ) {
        vec.push_back(i+1);
        vec.push_back(other+1);
      } else { 
        vec.push_back(other+1);
        vec.push_back(i+1);
      }
      return vec;
    }
    m.insert(make_pair(nums[i],i));
  }
  return vec;
}
```

---

### 4 Median of Sorted Array

- Revisited Needed. Also check qsort and find_median.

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

### 5 Longest Palindromic Substring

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

### 6 ZigZag Conversion

``` cpp
// P   A   H   N
// A P L S I I G   ==> Two idxs
// Y   I   R
// 16ms
string convert(string s, int numRows) {
  if(s.length()<2 || numRows==1) return s;

  string result = "";
  int j, k, n = s.length(), inv = 2*numRows - 2;
  for(int i=0;i<numRows;i++){
    if(i==0||i==numRows-1){ 
      j = i;
      while(j<n){
        result.push_back(s[j]);
        j += inv;
      }
    } else {  
      j = i;
      k = inv - j;
      while(j<n){
        result.push_back(s[j]);
        if ( k < n ) result.push_back(s[k]);
        j += inv;
        k += inv;
      }
    }
  }
  return result;
}
```

---

### 7 Reverse Integer

``` cpp

// https://leetcode.com/discuss/18523/shortest-code-possible-in-c 
int reverse(int x) {
  long long res = 0;
  while(x) {
    res = res*10 + x%10;
    x /= 10;
  }
  return (res<INT_MIN || res>INT_MAX) ? 0 : res;
}
```

---

### 8 atoi

- The function first discards as many whitespace characters as necessary until the first non-whitespace character is found. Then, starting from this character, takes an optional initial plus or minus sign followed by as many numerical digits as possible, and interprets them as a numerical value.
- The string can contain additional characters after those that form the integral number, which are ignored and have no effect on the behavior of this function.
- If the first sequence of non-whitespace characters in str is not a valid integral number, or if no such sequence exists because either str is empty or it contains only whitespace characters, no conversion is performed.
- If no valid conversion could be performed, a zero value is returned. If the correct value is out of the range of representable values, `INT_MAX (2147483647)` or `INT_MIN (-2147483648)` is returned.

``` cpp
int myAtoi(string str) {
  if(str.length()==0) return 0;
  if(str.length()==1 && str[0]>'0' && str[0]<'9') return (str[0]-'0');
  long ans = 0;
  bool neg = false, pos = false, hasNum = false; 
  for(int i=0;i<str.length();i++){
    if(str[i]==' ') { if ( !hasNum ) continue; else break; }
    if(str[i]=='-' || str[i]=='+' ) {
      if ( pos || neg ) break;
      if ( str[i]=='-' ) neg = true;
      if ( str[i]=='+' ) pos = true;
      hasNum = true;
      continue; 
    } 
    if(str[i]>'9' || str[i]<'0') break;
    hasNum = true;
    ans = ans*10 + (str[i]-'0');
        if ( ans > INT_MAX ) break;

  }
  if ( !neg ) { 
    ans = min(ans, (long)INT_MAX);
  } else { 
    ans = min(ans, (long)INT_MAX+1);
  }
  return neg ? -ans : ans;
}
```

---

### 15 3Sum

- Two pointer 
- Very hard time limitation...

``` cpp
vector<vector<int>> threeSum(vector<int>& nums) {
  vector<vector<int>> ans;
  if ( nums.size()<2 ) return ans;
  sort(nums.begin(),nums.end()); // Guess only this utility can use ...

  int i, j, k, sum;
  for(i=0;i<nums.size()-2;i++){
    if ( nums[i]>0 ) break;
    j = i+1, k = nums.size()-1;
    while(j<k) {
      sum =  nums[i]+nums[j]+nums[k];
      if ( sum == 0) { 
        vector<int> solution{ nums[i], nums[j], nums[k] };
        ans.push_back(solution);
        j++;k--;
        while( j<k && nums[k]==nums[k+1] ) k--; // Get rid of useless trying
        while( j<k && nums[j]==nums[j-1] ) j++; // Get rid of useless trying
      } else if ( sum < 0 ) {
        j++; 
        while( j<k && nums[j]==nums[j-1] ) j++; // Get rid of useless trying
      } else {
        k--;
        while( j<k && nums[k]==nums[k+1] ) k--; // Get rid of useless trying
      }
    }
    while ( i+1 < nums.size() && nums[i+1]==nums[i]) i++; // Get rid of useless trying
  }
  return ans;
}
```

---

### 21 Merge Two Sorted List

``` cpp
ListNode* mergeTwoLists(ListNode* l1, ListNode* l2) {
  if ( l1==NULL && l2==NULL ) return NULL;
  if ( l1==NULL ) return l2;
  if ( l2==NULL ) return l1;
  ListNode dummy(INT_MIN);
  ListNode *ptr = &dummy;
  while(l1&&l2){
    if(l1->val < l2->val){
      ptr->next = l1;
      l1 = l1->next;
    } else { 
      ptr->next = l2;
      l2 = l2->next;
    } 
    ptr = ptr->next; 
  }
  ptr->next = l1 ? l1 : l2;
  return dummy.next;
}

// Recursive Version
// Not Tail-call. http://www.wikiwand.com/en/Tail_call
ListNode *mergeTwoLists(ListNode *l1, ListNode *l2) {
    if(l1 == NULL) return l2;
    if(l2 == NULL) return l1;

    if(l1->val < l2->val) {
        l1->next = mergeTwoLists(l1->next, l2);
        return l1;
    } else {
        l2->next = mergeTwoLists(l2->next, l1);
        return l2;
    }
}
```

---

### 27 Remove Elements

- Don't always think about two pointers. Try one pointer first. 
  
  ``` cpp
  // https://leetcode.com/discuss/42563/very-simple-and-optimal-c-solution
  int removeElement(vector<int>& nums, int val) {
    int cnt = 0;
    for(int i = 0 ; i < nums.size() ; ++i) {
      if(nums[i] == val)
        cnt++;
      else
        nums[i-cnt] = nums[i];
    }
    return nums.size()-cnt;
  }
  ```

---

### 28 strStr()

``` cpp
    int strStr(string h, string n) {
    int j;
    if(n.size()==0)
        return 0;
    for(int i=0;i<=(int)(h.length()-n.length());i++)
    {
        for(j=0;j<n.length();j++)
        {
            if(h[i+j]!=n[j])
               break;
        }
        if(j==n.length())
           return i;
    }
    return -1;
   }
```

---

### 29 Divide Two Integer

``` cpp

int divide(int dividend, int divisor) {
  if (!divisor || (dividend == INT_MIN && divisor == -1))
    return INT_MAX; // Overflow checking 
  if ( divisor==0 ) return 0;

  long long di = dividend;
  long long ds = divisor;

  bool minus1 = ds < 0 ? true : false;
  if ( minus1 ) ds = -ds;

  bool minus2 = di < 0 ? true : false;
  if ( minus2 ) di = -di;

  long long ans = 0;
  if ( di < ds ) { 
    return 0;
  } else if ( di==ds ) { 
    ans = 1; 
  } else if ( ds== 1 ) { 
    ans = di; 
  } else { 
    while ( ds < di ) {
      long long tmpa = 1, tmp = ds, last;
      while(tmp <= di && tmp > 0 ) {
        last = tmp;
        tmp  <<= 1;
        tmpa <<= 1;
      }
      di -= last; 
      ans += (tmpa >> 1 );
    }
  }
  if ( minus1 ) ans = -ans;
  if ( minus2 ) ans = -ans;
  return ans;
}
```

---

### 35 Search Insert Position

``` cpp
int searchInsert(vector<int>& nums, int target) {
  if ( nums.size()==0 ) return 0;
  if ( nums.size()==1 ) {
    if ( target > nums[0] ) return 1;
    else return 0;
  }
  int i = 0, j = nums.size()-1, pos;
  while(i<j){
    pos = i + (j-i)/2;
    if ( nums[pos]==target ) { 
      return pos;
    } else if ( nums[pos] > target ) {
      j = pos;
    } else {
      i = pos+1;
    }
  }
  if (nums[i]<target) i++;
  return i;
}
```

---

### 38 Count and Say

``` cpp
// 1, 11, 21, 1211, 111221, ...
string countAndSay(int n) {
  if (n==0) return "";
  static unordered_map<int, string> cache;
  cache[1] = "1";
  if (cache.count(n)) return cache[n];

  int i, j = 1, cnt;
  string num = "1";
  while(j<n){
    i = 0;
    stringstream ss;
    while(num[i]!='\0'){
      cnt = 1;
      while(num[i+1]==num[i]) { i++; cnt++;}
      ss << cnt << num[i]; 
      i++;
    }
    num = ss.str(); 
    cache[j] = num;
    j++;
  }
  cache[n] = num;
  return num;
}
```

---

### 42 Trapping Rain Water

- Two pointer

``` cpp
// https://leetcode.com/discuss/45812/7-lines-c-c
// 
// Keep track of the already safe level and the total water so far. In each step, process and discard the lower one of the leftmost or rightmost elevation.
int trap(vector<int>& height) {
    int l = 0, r = height.size()-1, level = 0, water = 0;
    while (l < r) {
        int lower = height[height[l] < height[r] ? l++ : r--];
        level = max(level, lower);
        water += level - lower;
    }
    return water;
}
```

---

### 43 Find First Missing Postive Integer

- Swap

``` cpp
// https://leetcode.com/discuss/24013/my-short-c-solution-o-1-space-and-o-n-time
// When we find 5, then swap it with A[4].
// At last, the first place where its number is not right, return the place + 1.
int firstMissingPositive(vector<int>& nums) {
  if(nums.size()==0) return 1;
  int n = nums.size();
  for(int i=0;i<n;i++){
    while(nums[i]>0 && nums[i]<=n && nums[i]!=nums[nums[i]-1])
      swap(nums[i], nums[nums[i]-1]);
  }

  for(int i=0;i<nums.size();i++){
    if (nums[i]!=i+1)
      return i+1;
  }
  return 1;
}
```

---

### 46/47 Permutation

``` cpp
void backtrack(vector<vector<int>>& ans, vector<int> path, list<int> res){
  if (res.size()==0){
    ans.push_back(path);
    return;
  } else {
    for(int i=0;i<res.size();i++){
      vector<int> pp(path);
      int val = res.front(); 
      res.pop_front();
      pp.push_back(val);
      backtrack(ans, pp, res);
      res.push_back(val);
    }
  }
}

// Problem.46
vector<vector<int>> permute(vector<int>& nums) {
  vector<int> path;
  list<int> res(nums.begin(),nums.end());
  vector<vector<int>> ans;
  backtrack(ans, path, res);
  return ans;
}
```

---

### 48 Rotate Image

``` cpp
void rotate(vector<vector<int>>& matrix) {
  if ( matrix.size()==0 || matrix[0].size()!=matrix.size() ) return;

  int n = matrix.size(); 
  int start = 0, end = n-1;
  while(start<end){
    for(int j=end, i=start; j>start; j--,i++){ 
      swap(matrix[j][end],   matrix[start][j]); 
      swap(matrix[start][j], matrix[i][start]); 
      swap(matrix[i][start], matrix[end][i]); 
      //printf("(%d, %d) (%d, %d)\n", j,   end, start, j);
      //printf("(%d, %d) (%d, %d)\n", start, j, end-j, start);
      //printf("(%d, %d) (%d, %d)\n\n", end-j, start,   end, end-j);
    }
    //for(int i=0;i<matrix.size();i++){
    //  for(int j=0;j<matrix[i].size();j++){
    //    cout << matrix[i][j] << " ";
    //  }
    //  cout << endl;
    //}
    //cout << endl;
    start++, end--;
  }

  return;
}
```

---

### 49 Group Anagram

``` cpp


// General sort takes O(nlogn) time. 
// In this problem, since the string only contains lower-case alphabets, 
// we can write a sorting function using counting sort (O(n) time) to speed up the sorting process.
string strSort(string& s) {
    int count[26] = {0}, n = s.length();
    for (int i = 0; i < n; i++)
        count[s[i] - 'a']++;
    int p = 0;
    string t(n, 'a');
    for (int j = 0; j < 26; j++)
        for (int i = 0; i < count[j]; i++)
            t[p++] += j;
    return t;
} 

// 76 ms
// The idea is to use an unordered_map to store those strings that are anagrams. 
// We use the sorted string as the key and the string itself as the value. 
// The strings are stored in a multiset since there may be duplicates. 
// Moreover, multiset will sort them by default as we desire.
// https://leetcode.com/discuss/51129/10-lines-76ms-easy-c-solution-updated-function-signature
vector<vector<string>> groupAnagrams(vector<string>& strs) {
    unordered_map<string, multiset<string>> mp;
    for (string s : strs) {
        string t = strSort(s);
        mp[t].insert(s);
    }
    vector<vector<string>> anagrams;
    for (auto m : mp) { 
        vector<string> anagram(m.second.begin(), m.second.end());
        anagrams.push_back(anagram);
    }
    return anagrams;
}
```



---

### 60 Permutation Sequence

``` cpp
string getPermutation(int n, int k) {
  k--;
  vector<int> ref; 
  for(int i=0;i<n;i++) ref.push_back(i+1);

  stringstream ss;
  for(int v=1, i=n;i>0;i--){
    v=1;
    for(int j=1;j<i;j++) {
      v*=j;
    }
    //cout << " " << k/v << "*" << v << endl;
    ss << ref[k/v];
    ref.erase(ref.begin()+k/v);
    k -= k/v * v; 
  }
  return ss.str();
}
```

---

### 61 Rotate List

``` cpp
// [1,2,3,4,5], 2  => [4,5,1,2,3]
ListNode* rotateRight(ListNode* head, int k) {
  if(head==NULL || k<1) return head;

  int n = 0;
  ListNode *ptr = head, *aux;

  while(ptr!=NULL) {
    n++; ptr = ptr->next;
  }

  k %= n; // mod 
  if ( n==1 || k==0 ) return head; // Same

  aux = ptr = head; 
  while(k--) aux = aux->next; // aux advance k nodeS 
  while(aux->next!=NULL) { 
    aux = aux->next;
    ptr = ptr->next;
  }

  ListNode *ans = ptr->next; // new head
  aux->next = head;
  ptr->next = NULL;
  return ans;
}
```

---

### 62/63 Unique Path

``` cpp
int uniquePaths(int m, int n) {
  if(m==0 || n==0) return 1;
  int array[m][n];
  memset(array, 0, sizeof(array));
  for(int i=0;i<m;i++){
    for(int j=0;j<n;j++){
      if (i==0 || j==0) array[i][j] = 1;
      else array[i][j] = array[i-1][j] + array[i][j-1];
    }
  }
  return array[m-1][n-1];
}

int uniquePathsWithObstacles(vector<vector<int>>& obstacleGrid) {
  if(obstacleGrid.size()==0 || obstacleGrid[0].size()==0) return 0;
  if(obstacleGrid[0][0]==1 ) return 0;
  if(obstacleGrid.size()==1 && obstacleGrid[0].size()==1) return 1;

  int m = obstacleGrid.size();
  int n = obstacleGrid[0].size();

  int array[m][n];
  memset(array, 0, sizeof(array));

  array[0][0] = 1;
  for(int i=0;i<m;i++){
    for(int j=0;j<n;j++){
      if (obstacleGrid[i][j]==1) continue;
      if (i==0 && j==0 ) continue;
      if (i==0 && j!=0 ) array[i][j] = array[i][j-1];
      else if (i!=0 && j==0 ) array[i][j] = array[i-1][j];
      else array[i][j] = array[i-1][j] + array[i][j-1];
    }
  }
  return ( (m==0) ? array[0][n-1] : ((n==0) ? array[m-1][0] : array[m-1][n-1]));
}

// https://leetcode.com/discuss/13965/my-c-dp-solution-very-simple
int uniquePathsWithObstacles(vector<vector<int> > &obstacleGrid) {
    int m = obstacleGrid.size() , n = obstacleGrid[0].size();
    vector<vector<int>> dp(m+1,vector<int>(n+1,0));
    dp[0][1] = 1;
    for(int i = 1 ; i <= m ; ++i)
        for(int j = 1 ; j <= n ; ++j)
            if(!obstacleGrid[i-1][j-1])
                dp[i][j] = dp[i-1][j]+dp[i][j-1];
    return dp[m][n];
}
```

---

### 67 Add Binary

``` cpp
// https://leetcode.com/discuss/25593/short-code-by-c
string addBinary(string a, string b)
{
  string s = "";

  int c = 0, i = a.size() - 1, j = b.size() - 1;
  while(i >= 0 || j >= 0 || c == 1)
  {
    c += i >= 0 ? a[i --] - '0' : 0;
    c += j >= 0 ? b[j --] - '0' : 0;
    s = char(c % 2 + '0') + s;
    c /= 2;
  }

  return s;
}
```

---

### 69 [Sqrt(x)](https://leetcode.com/problems/sqrtx/)

- Implement `int mySqrt(int x)`
- Corner case: `2147483647`

``` cpp
int mySqrt(int x) {
  if ( x<2 ) return x;

  unsigned long t; 
  if ( x < 10 ) {
    t = 2;
  } else { 
    for ( unsigned long  i = 2; i<x; i<<=1) {
      if ( (i*i) > x ) {
        t = i>>1;
        break;
      }
    }
    for ( ; t < x ; t*=2 ){
      if ( ( t*t ) > x ) {
        t = t/2;
        break;
      }
    }
  } 
  for ( ; t < 2*t; t++) {
    if ( t*t > x) 
      return (t-1);
  }
}

// Or Newton's method
// http://en.wikipedia.org/wiki/Newton%27s_method
int sqrt_nt(int x) {
    if (x == 0) return 0;
    double last = 0;
    double res = 1;
    while (res != last)
    {
        last = res;
        res = (res + x / res) / 2;
    }
    return int(res);
}
```

---

### 70 Climbing Stairs

``` cpp
int climbStairs(int n) {
  static unordered_map<int, int> cache; 
  if ( cache.size() == 0 ) cache[0] = cache[1] = 1;
  if ( cache.count(n) ) return cache[n]; 
  vector<int> v(n+1,0);
  v[0] = v[1] = 1;
  for(int i=2;i<=n;i++){
    v[i] = v[i-1] + v[i-2];
  }
  cache[n] = v[n];
  return v[n];
}
```

---

### 75 Sort Colors

- Sort 0,1,2.

``` cpp
// https://leetcode.com/discuss/17000/share-my-one-pass-constant-space-10-line-solution
void sortColors(vector<int>& nums) {
  int second=nums.size()-1, zero=0;
  for (int i=0; i<=second; i++) {
    while (numsA[i]==2 && i<second) swap(nums[i], nums[second--]);
    while (numsA[i]==0 && i>zero)   swap(nums[i], nums[zero++]);
  }
}
```

---

### 82 Remove Duplicated in Sorted Linked List II

``` cpp
ListNode* deleteDuplicates(ListNode* head) {
  if(head==NULL||head->next==NULL) return head;

  ListNode dummy(-1);
  ListNode *pre = &dummy, *cur = head, *aux;

  while(cur){
    aux = cur;
    while(aux->next && aux->val==aux->next->val) 
      aux = aux->next;
    if(aux==cur) {
      // Connect this node
      pre->next = cur; 
      pre = pre->next;
    }
    cur = aux->next; 
    pre->next = NULL;
  }
  return dummy.next;
}
```

---

### 83 Remove Duplicated in List

``` 
// https://leetcode.com/discuss/7188/concise-solution-and-memory-freeing
ListNode *deleteDuplicates(ListNode *head) {
    ListNode* cur = head;
    while (cur) {
        while (cur->next && cur->val == cur->next->val)
            cur->next = cur->next->next;
        cur = cur->next;
    }
    return head;
}
```

---

### 84 [Largest Rectangle in Histogram](https://leetcode.com/problems/largest-rectangle-in-histogram/)

``` cpp
// https://leetcode.com/discuss/61956/16ms-c-10-line-code-with-stack
int largestRectangleArea(vector<int>& height) {
  height.push_back(0); 
  int len = height.size(),res = 0, cur=1;
  vector<int> s(len+1,0);
  s[0]=-1;
  for(int i=1;i<len;i++){
    while(cur && height[i]<height[s[cur]])
      res = max(res, height[s[cur]] * (i-s[--cur]-1));
    s[++cur]=i;
  }
  return res;
}
```

---

### 85 Maximal Rectangle

``` cpp
int maximalRectangle(vector<vector<char>>& matrix) {
  if(matrix.size()==0) return 0;

  int ans = 0, m = matrix.size(), n = matrix[0].size();
  vector<int> height(n,0); // height

  for(int i=0;i<m;i++){  
    for(int j=0;j<n;j++){
      if(matrix[i][j]=='0') { 
        height[j] = 0;
        continue;
      }
      height[j]++;
      for(int cur = j-1, pre = height[j]; cur>=0; cur--){
        if ( height[cur] == 0 ) break;
        pre = min(pre,height[cur]);
        ans = max(ans, (j-cur+1)*pre);
      }
      ans = max(ans, height[j]);
    }
  }
  return ans;
}
```

---

### 90 Subsets II

``` cpp
vector<vector<int> > subsetsWithDup(vector<int> &S) {
  sort(S.begin(), S.end());
  vector<vector<int>> ret = {{}};
  int size = 0, startIndex = 0;
  for (int i = 0; i < S.size(); i++) {
    startIndex = i >= 1 && S[i] == S[i - 1] ? size : 0;
    size = ret.size();
    for (int j = startIndex; j < size; j++) {
      vector<int> temp = ret[j];
      temp.push_back(S[i]);
      ret.push_back(temp);
    }
  }
  return ret;
}
```

---

### 89 Gray Code

``` cpp
vector<int> grayCode2(int n) {
  vector<int> ans, tmp; 
  ans.push_back(0);
  if ( n==0 ) return ans; 
  ans.push_back(1);

  int j = 1;
  while(j!=n){
    for(int i=ans.size()-1;i>=0;i--){
      ans.push_back( ans[i] | (1 << j));
    }
    j++;
  }
  return ans;
}
```

---

### 91 Decode Ways

- **Revisited needed**
- DP

``` cpp
int numDecodings(string s) {
    if (!s.size() || s.front() == '0') return 0;
    // r2: decode ways of s[i-2] , r1: decode ways of s[i-1] 
    int r1 = 1, r2 = 1;

    for (int i = 1; i < s.size(); i++) {
        // zero voids ways of the last because zero cannot be used separately
        if (s[i] == '0') r1 = 0;

        // possible two-digit letter, so new r1 is sum of both while new r2 is the old r1
        if (s[i - 1] == '1' || s[i - 1] == '2' && s[i] <= '6') {
            r1 = r2 + r1;
            r2 = r1 - r2;
        } else {
            // one-digit letter, no new way added
            r2 = r1;
        }
    }

    return r1;
}
```

---

### 94 Binary Tree Inorder Traversal

- Revisited needed. Morris algorithm.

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

### 98 Validate Binary Search Tree

``` cpp
bool helper(TreeNode* stn, long minv, long maxv){
  if(!stn) return true;
  if(stn->val <= minv || stn->val >= maxv ) return false; 
  return ( helper(stn->left, minv, min((long)stn->val,maxv)) && 
           helper(stn->right,max((long)stn->val,minv), maxv) ); 
}

bool isValidBST(TreeNode* root) {
  if(!root) return true;
  return ( helper(root->left, LONG_MIN, root->val) && 
           helper(root->right,root->val, LONG_MAX) ); 
}
```

---

### 101 Symmetric Tree

- Try it. Or regret. 
- Think clear.

``` cpp
bool isSymmetric(TreeNode *root) {
  if (!root) return true;
  return helper(root->left, root->right);
}

bool helper(TreeNode* p, TreeNode* q) {
  if (!p && !q) {
    return true;
  } else if (!p || !q) {
    return false;
  }

  if (p->val != q->val) {
    return false;
  }

  return helper(p->left,q->right) && helper(p->right, q->left); 
}
```

---

### 102 Level order Traversal

``` cpp
vector<vector<int>> levelOrder(TreeNode* root) {
  vector<vector<int>> ans;
  if ( root==NULL ) return ans;

  TreeNode* ptr;
  vector<int> vc;
  list<TreeNode*> level, child;

  level.push_back(root);

  while(level.size()!=0){
    ptr = level.front(); level.pop_front();
    vc.push_back(ptr->val);
    if(ptr->left)  child.push_back(ptr->left);
    if(ptr->right) child.push_back(ptr->right);

    if(level.size()==0){
      ans.push_back(vc);
      vc.clear();
      swap(level, child);
    }
  }

  return ans; 
}
```

---

### 108 [Convert Sorted Array to Binary Search Tree](https://leetcode.com/problems/convert-sorted-array-to-binary-search-tree/)

- Select the root first and then past left sibling and right sibling candidates to helper.

``` cpp
void helper(vector<int>& nums, int lo, int hi, TreeNode* pre){
  if ( lo>hi ) return;
  int idx = lo + (hi-lo)/2;
  TreeNode *ptr = new TreeNode(nums[idx]); 
  if ( pre->val > ptr->val ) { 
    pre->left = ptr;
    //cout << idx << ":" << nums[idx] << " | left node." << endl;
  } else { 
    pre->right = ptr;
    //cout << idx << ":" << nums[idx] << " | right node." << endl;
  }
  helper(nums,lo,idx-1,ptr);
  helper(nums,idx+1,hi,ptr);
}

TreeNode* sortedArrayToBST(vector<int>& nums) {
  if(nums.size()<1) return NULL; 
  int idx = nums.size()/2 + 0.5;
  TreeNode *head = new TreeNode(nums[idx]); 
  //cout << idx << ":" << nums[idx] << endl;
  helper(nums,0,idx-1,head);
  helper(nums,idx+1,nums.size()-1,head);
  return head;
}
```

---

### 110 Balanced Binary Tree

- **Revisited Needed.**

``` cpp
// https://leetcode.com/discuss/22898/the-bottom-up-o-n-solution-would-be-better
// Top-down 
// 16ms | Not good.
int depth (TreeNode *root) {
  if (root == NULL) return 0;
  return max (depth(root -> left), depth (root -> right)) + 1;
}

bool isBalanced (TreeNode *root) {
  if (root == NULL) return true;

  int left=depth(root->left);
  int right=depth(root->right);

  return abs(left - right) <= 1 && isBalanced(root->left) && isBalanced(root->right);
}

// Bottom Up
// 12ms | Good.
int dfsHeight (TreeNode *root) {
  if (root == NULL) return 0;

  int leftHeight = dfsHeight (root -> left);
  if (leftHeight == -1) return -1;
  int rightHeight = dfsHeight (root -> right);
  if (rightHeight == -1) return -1;

  if (abs(leftHeight - rightHeight) > 1)  return -1;
  return max (leftHeight, rightHeight) + 1;
}
bool isBalanced(TreeNode *root) {
  return dfsHeight (root) != -1;
}
```

---

### 123 Best Time to Buy and Sell Stock III

``` cpp
// Dynamic Programming
//
//     Considering prices[n], and we have a position "i", we could have
//       1) the maxProfit1 for prices[0..i]  
//       2) the maxProfit2 for prices[i..n]
//
//    So, 
//      for 1) we can go through the prices[n] forwardly.
//          forward[i] = max( forward[i-1], price[i] - lowestPrice[0..i] ) 
//      for 2) we can go through the prices[n] backwardly.
//          backward[i] = max( backward[i+1], highestPrice[i..n] - price[i]) 
// 
int maxProfit(vector<int> &prices) {
  if (prices.size()<=1) return 0;

  int n = prices.size();

  vector<int> forward(n);
  forward[0] = 0;
  int lowestBuyInPrice = prices[0];
  for(int i=1; i<n; i++){
    forward[i] = max(forward[i-1], prices[i] - lowestBuyInPrice);
    lowestBuyInPrice = min(lowestBuyInPrice, prices[i]);
  }

  vector<int> backward(n);
  backward[n-1] = 0;
  int highestSellOutPrice = prices[n-1];
  for(int i=n-2; i>=0; i--){
    backward[i] = max(backward[i+1], highestSellOutPrice - prices[i]);
    highestSellOutPrice = max(highestSellOutPrice, prices[i]);
  }

  int max_profit = 0;
  for(int i=0; i<n; i++){
    max_profit = max(max_profit, forward[i]+backward[i]);
  }

  return max_profit;
}
```

---

### 134 Gas Stations

``` cpp
// 8ms, DP
int canCompleteCircuit(vector<int>& gas, vector<int>& cost) {
  if(gas.size()==0||cost.size()==0) return -1;

  int n = gas.size();

  int i = 0, j, cur;
  while(i<n){ 
    cur = gas[i]-cost[i]; 
    if(cur>=0){
      for(j=(i+1)%n;j!=i;j=(j+1)%n){
        cur += gas[j]-cost[j];
        if(cur<0) break;
      }
      if(cur>=0 && i==j) return i;
      else if ( j < n && j+1!=i ) i = j + 1;
      else return -1;
    } else {
      i++;
    }
  }
  return -1;
}
```

---

### 135 Candy

- Greedy

``` cpp

int candy(vector<int>& ratings) {
  if ( ratings.size()<2 ) return ratings.size();

  // Hint from haoel
  // https://github.com/haoel/leetcode/blob/master/algorithms/cpp/candy/candy.cpp

  /* 1) Go through the ratings from left to right.
  *
  *    Find the each increasing sub-array, giving the minimal candy     
  *
  *    ratings[] = { 5, 6, 7,   4,   1, 2, 3,   2,   1, 7 } 
  *                  ------>    ->   ------>    ->   --->
  *      candy[] = { 1, 2, 3,   1,   1, 2, 3,   1,   1, 2 }
  */
  vector<int> ans(ratings.size(), 1);
  for( int i=1; i<ratings.size(); i++ ){
    if ( ratings[i] > ratings[i-1] ) ans[i] = ans[i-1]+1;
  }

  /* 2) Go through the raings from right to left.
  *
  *          ratings[] = { 5,   6,   7, 4, 1,   2,   3, 2, 1,   7 } 
  *                        <-   <-   <------    <-   <------    <-
  *       prev_candy[] = { 1,   2,   3, 1, 1,   2,   3, 1, 1,   2 }
  *                                     +1              +1
  *            candy[] = { 1,   2,   3, 2, 1,   2,   3, 2, 1,   2 }
  */
  for( int i=ratings.size()-2; i>-1; i-- ){
    if ( ratings[i] > ratings[i+1] && ans[i] <= ans[i+1] ) ans[i] = ans[i+1]+1;
  }

  int sum = 0;
  for( int i=0; i<ans.size(); i++ ){
    sum+=ans[i];
  }
  return sum;
}
```

---

### 137 Single Number II

- Revisited Needed. Bit manipulation.

``` cpp
// https://leetcode.com/discuss/6632/challenge-me-thx
// 00 -> 01 -> 10 -> 00 
// ones -> XOR and if second bit is true, then false
// twos -> XOR and if first bit is true, then false
// Do ones before twos
int singleNumber(vector<int>& nums) {
  int ones = 0, twos = 0;
  for(int i = 0; i < nums.size(); i++){
    ones = (ones ^ nums[i]) & ~twos;
    twos = (twos ^ nums[i]) & ~ones;
  }
  return ones;
}
```

---

### 140 Word Break II

- Beautiful code. 
- Revisited needed.

``` cpp
// @ samoshka
// https://leetcode.com/discuss/33884/11ms-c-solution-concise 
vector<string> combine(string word, vector<string> prev){
  for(int i=0;i<prev.size();++i){
    prev[i]+=" "+word;
  }
  return prev;
}

vector<string> wordBreak(string s, unordered_set<string>& dict) {
  static unordered_map<string, vector<string>> m;
  if(m.count(s)) return m[s]; //take from memory
  vector<string> result;
  if(dict.count(s)){ //a whole string is a word
    result.push_back(s);
  }
  for(int i=1;i<s.size();++i){
    string word=s.substr(i);
    if(dict.count(word)){
      string rem=s.substr(0,i);
      vector<string> prev=combine(word,wordBreak(rem,dict));
      result.insert(result.end(),prev.begin(), prev.end());
    }
  }
  m[s]=result; //memorize
  return result;
}
```

---

### 143 Reorder List

``` cpp
// Vector is a little faster.
void reorderList(ListNode* head) {
  if(head==NULL||head->next==NULL) return ;

  vector<ListNode*> q;
  ListNode *cur = head, *nextn, *aux;
  while(cur){ q.push_back(cur); cur = cur->next; }
  int idx = q.size()-2;

  cur = head;
  while(cur && cur->next){
    if(q.empty() || q[idx]==cur) break;
    nextn = q[idx--];

    if ( nextn->next ) { 
      aux  = cur->next;
      cur->next = nextn->next;
      cur->next->next = aux;
      nextn->next = NULL;
      cur = aux;
    } 
  }
}
```

---

### 146 LRU Cache

- Revisited needed.
- When storing the `iterator`, use `list.begin()` is better than `list.end()`. 
- So `push_front()` when `touch` and `pop_back()` when delete is prefered than oppose.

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

### 153/154 Find Minimum in Rotated Sorted Array

``` cpp
/********************************************************************************** 
* 
* Follow up for "Find Minimum in Rotated Sorted Array":
* What if duplicates are allowed?
* Would this affect the run-time complexity? How and why?
* 
* Suppose a sorted array is rotated at some pivot unknown to you beforehand.
* (i.e., 0 1 2 4 5 6 7 might become 4 5 6 7 0 1 2).
* 
* Find the minimum element.
* The array may contain duplicates.
*               
**********************************************************************************/

int findMinHelper(vector<int>& nums, int lo, int hi){ 
  if( lo+1 == hi ) return min(nums[lo],nums[hi]); 

  int lov = nums[lo];
  int hiv = nums[hi];
  int piv = nums[(lo+hi)/2];
  if ( piv==hiv && piv==lov) {
    int v1 = findMinHelper(nums, lo, (lo+hi)/2);
    int v2 = findMinHelper(nums, (lo+hi)/2, hi);
    return min(v1,v2);
  } else if ( (piv >= lov && piv > hiv) ) {
    return findMinHelper(nums, (lo+hi)/2, hi);
  }  else if ( piv <= lov && piv <= hiv ) {
    return findMinHelper(nums, lo, (lo+hi)/2);
  } else {
    return min(nums[lo],nums[hi]);
  }
}

int findMin(vector<int>& nums) {
  if(nums.size()==0) return 0;
  if(nums.size()==1) return nums[0];
  if(nums.size()==2) return min(nums[0],nums[1]);
  return findMinHelper(nums, 0, nums.size()-1);
}
```

---

### 155 MinStack

``` cpp
class MinStack {
  int minv; 
  list<int> *db;
  public:
    MinStack():minv(INT_MAX), db(new list<int>() ) { 
    } 
    void push(int x) {
      minv = min(x, minv); 
      db->push_back(x);
    }

    void pop() {
      int v = db->back();
      db->pop_back();
      if ( v==minv ) {
        minv = INT_MAX;
        for(auto v:*db){
          if ( minv > v ) 
            minv = v;
        }
      }
    }

    int top() {
      return db->back();
    }

    int getMin() {
      return minv; 
    }
};
```

---

### 164 Maximum Gap

- Pigeon Principle 
- Check the idx calculation and avoid overflow

``` cpp
int maximumGap(vector<int>& nums) {
  if(nums.size()<2) return 0;
  if(nums.size()==2) return abs(nums[0]-nums[1]);

  int maxv = *max_element(nums.begin(),nums.end());
  int minv = *min_element(nums.begin(),nums.end());
  int idx = 0, len = maxv - minv;
  if ( len <= 1 ) return len;

  pair<int, int>* p;
  vector<pair<int,int>> l(nums.size(),{0,INT_MAX});

  for(auto& v:nums){
    // note the divide and multiply order and the double cast
    // it's used to avoid the overflow and underflow during calculation 
    // https://leetcode.com/discuss/36502/my-concise-and-short-c-code-with-comment-explanation
    idx = double(v-minv)/ len * (nums.size()-1);
    p = &l[idx];
    p->first  = max(p->first, v);
    p->second = min(p->second, v);
  }

  int ans = 0, last = l[0].first;
  for(int i=1;i<nums.size();i++){
    if ( l[i].first==0 ) continue;
    ans = max(ans,l[i].second-last);
    last = l[i].first;
  }
  return ans;
}
```

---

### 168 Excel Sheet Column Title

- Revisited Needed

``` cpp
// https://leetcode.com/discuss/42441/short-0ms-c-solution
string convertToTitle(int n) {
  string result;
  while (n) {
    result.push_back('A' + (n - 1) % 26), n = (n - 1) / 26;    
  }
  reverse(result.begin(), result.end());
  return result;
}
```

---

### 169 Majority Element

- Revisited needed. Many approaches.

``` cpp
//Boyer-Moore Majority Vote Algorithm
//http://www.cs.utexas.edu/~moore/best-ideas/mjrty/
int majorityElement(vector<int>& nums) {
  int major, counts = 0, n = nums.size();
  for (int i = 0; i < n; i++) {
    if (!counts) {
      major = nums[i];
      counts = 1;
    }
    else counts += (nums[i] == major) ? 1 : -1;
  }
  return major;
}
```



---

### 186 Reverse Words in String II

``` cpp
void reverseWords(string &s) {
  if(s.length()<2) return; 
  int i = 0, j = s.length()-1;
  while(i<j) swap(s[i++],s[j--]);
  int last = 0;
  for(int n=1;n<s.length();n++){
    if(s[n]==' '){
      i=last, j=n-1;
      while(i<j) swap(s[i++],s[j--]);
      last = n+1;
    }
  }
  // Last word
  i=last, j=s.length()-1;
  while(i<j) swap(s[i++],s[j--]);
  return;
}
```

---

### 189 Rotate Array

- Revisited Needed. Swap only version.

``` cpp
// https://leetcode.com/discuss/26501/3-lines-of-c-in-one-pass-using-swap
// O(n) with O(1) space using swap : 28ms 
void rotate(vector<int>& nums, int k) {
  int start = 0, n = nums.size();
  for (; k %= n; n -= k, start += k){
    cout << "### start:"<< start << ", n:" << n << " : ";
    for (int i = 0; i < k; i++)
      // first k item swap with last k items 
      swap(nums[start + i], nums[start + n - k + i]);
    for(auto v:nums) cout << v << " "; cout << endl;
  }
}

// O(n) with O(n) space : 24ms
void rotate2(vector<int>& nums, int k) {
  if(nums.size()<2) return;
  k = k%nums.size();
  vector<int> t(nums.size(),0);
  int idx = 0;
  for(int i=nums.size()-k;i<nums.size();i++) t[idx++] = nums[i];
  for(int i=0;i<nums.size()-k;i++) t[idx++] = nums[i];
  swap(nums,t); t.clear();
  return ;
}
```

---

### 198 House Robber

- DP. Revisited Needed.
  
  ``` cpp
  // https://leetcode.com/discuss/30079/c-1ms-o-1-space-very-simple-solution 
  // Maintain two max value. One for i-1 and another for i-2. 
  int rob(vector<int>& nums) { 
    int n = nums.size(), pre = 0, cur = 0;
    for (int i = 0; i < n; i++) {
      int temp = max(pre + nums[i], cur);
      pre = cur;
      cur = temp;
    }
    return cur;
  }
  ```

--- 

### 199 Binary Right View

``` cpp
// https://leetcode.com/discuss/30455/my-c-solution-modified-preorder-traversal
void recursion(TreeNode *root, int level, vector<int> &res)
{
    if(root==NULL) return ;
    if(res.size()<level) res.push_back(root->val); // Key!!!
    recursion(root->right, level+1, res);
    recursion(root->left, level+1, res);
}

vector<int> rightSideView(TreeNode *root) {
    vector<int> res;
    recursion(root, 1, res);
    return res;
}
```

---

### 200 Number of Islands

- DFS

``` cpp
int numIslands(vector<vector<char>>& grid) {j
    int num = 0;
    for(int i = 0; i<grid.size(); i++)
        for(int j = 0; j<grid[0].size(); j++)
            if(grid[i][j] == '1') { 
                DFS(grid, i, j);
                num++;
            }
    return num;
}

void DFS(vector<vector<char>>& grid, int i, int j){
    if(i == grid.size() || i < 0 || j == grid[0].size() || j < 0 || grid[i][j] != '1') return;
    grid[i][j] = '0' ;
    DFS(grid, i+1, j);
    DFS(grid, i, j+1);
    DFS(grid, i-1, j);
    DFS(grid, i, j-1);
}
```

---

### 203 Remove elements in List

``` cpp
ListNode* removeElements(ListNode* head, int val) {
  if ( head==NULL ) return NULL;
  ListNode *newHead, *nptr; 
  newHead = nptr = NULL;
  while(head!=NULL) {
    if( head->val!=val ) {
      if ( nptr==NULL ) { 
        newHead = nptr = head;
      } else {
        nptr->next = head;
        nptr = nptr->next;
      }
    } 
    if ( head->val == val && head->next == NULL ) {
      if ( nptr!=NULL ) nptr->next = NULL;
    }
    head = head->next;
  }
  return newHead;
}
```

--- 

### 204 Count Primes

``` cpp
int countPrimes(int n) {
  if ( n < 2 ) return 0;

  bool ans[n];
  memset(ans, true, sizeof(ans));

  ans[0]=0; ans[1]=0;
  int limit = sqrt(double(n))+1;
  for(int i=2;i<limit;i++){
    if(ans[i]==0) continue;
    for(int j=i*i;j<n;j+=i){
      ans[j]=0;
    }
  }

  int cnt = 0;
  for(int i=2;i<n;i++){
    if(ans[i]==1)
      cnt++;
  }

  return cnt;
}
```

--- 

### 205 Isomorphic Strings

``` cpp
// 8ms 
// https://leetcode.com/discuss/33854/my-6-lines-solution
bool isIsomorphic(string s, string t) {
  if(s.length()!=t.length()) return false; 
  int m1[256] = {0}, m2[256] = {0}, n = s.size();
  for (int i = 0; i < n; ++i) {
    if (m1[s[i]] != m2[t[i]]) return false; // ex: "ab" to "aa"
    m1[s[i]] = i + 1;
    m2[t[i]] = i + 1;
  }
  return true;
}
```

--- 

### 206 Reverse Linkded List

``` cpp
// Leetcode Course
// https://leetcode.com/course/chapters/leetcode-101/reverse-linked-list/
ListNode* reverseList(ListNode* head) {
  ListNode *cur = head, *aux, *pre = NULL;
  while(cur!=NULL) {
    aux = cur->next;
    cur->next = pre; 
    pre = cur;
    cur = aux;
  }
  return pre;
}
```

---

### 214 Shortest Palindorme

- **Revisited needed.**

``` cpp
// KMP-based solution 
// https://leetcode.com/discuss/36807/c-8-ms-kmp-based-o-n-time-%26-o-n-memory-solution
string shortestPalindrome(string s) {
  string rev_s = s;
  reverse(rev_s.begin(), rev_s.end());
  string l = s + "#" + rev_s;

  vector<int> p(l.size(), 0);
  for (int i = 1; i < l.size(); i++) {
    int j = p[i - 1];
    while (j > 0 && l[i] != l[j])
      j = p[j - 1];
    p[i] = (j += l[i] == l[j]);
  }

  return rev_s.substr(0, s.size() - p[l.size() - 1]) + s;
}
```

---

### 216 Combination Summ III

- Find all possible combinations of k numbers that add up to a number n, given that only numbers from 1 to 9 can be used and each combination should be a unique set of numbers.
- Ensure that numbers within the set are sorted in ascending order.

``` cpp
// Ref: https://leetcode.com/discuss/60343/use-backtrack-c-solution-easy-to-understand
void backtrack(vector<vector<int>>& ans, vector<int>& path, int start, int k, int target){
  if ( target==0 && k==0 ){
    ans.push_back(path);
    return;
  } else {
    for(int i=start;i<=10-k && i<=target;i++){
      path.push_back(i);
      backtrack(ans,path,i+1,k-1,target-i);
      path.pop_back();
    }
  }
}

vector<vector<int>> combinationSum3(int k, int n) {
  vector<int> path;
  vector<vector<int>> ans;
  backtrack(ans,path,1,k,n);
  return ans;
}
```

---

### 218 Skyline Problem

- Revisit needed

``` cpp
// https://leetcode.com/discuss/37484/line-of-code-solution-840ms-nlogn-with-multiset-and-multimap
// The basic idea is: 
//    1. Put the start and end of each rectangle into a multimap, we will scan it later. The second parameter of the pair is its height.(i.e. as for [0,5,3] we will put {0, 3} and {5, -3} into the map) 
//    2. For each element in multimap, if the height is greater than zero, we put it into multiset, else we find and erase it from the set. 
//    3. The multiset means at each x value, the existing rectangle. 
//    4. After processing each x value, the max in the set is what we need, just put it into the vector.
vector<pair<int, int>> getSkyline(vector<vector<int>>& buildings) {
  vector<pair<int, int> > ret;
  multimap<int, int> mii;
  for (int i = 0; i < buildings.size(); ++i){
    vector<int> &vi = buildings[i];
    mii.emplace(make_pair(vi[0],  vi[2])); // Start x
    mii.emplace(make_pair(vi[1], -vi[2])); // End   x 
  }
  multiset<int, greater<int>> msi; // larger height first
  msi.emplace(0);
  while (mii.size()){
    int last_height = *msi.begin();
    int cur = mii.begin()->first;      // Current process x 
    while (mii.begin()->first == cur){ // Deal with same x
      int height = mii.begin()->second;// Handle y 
      if (height > 0){
        msi.emplace(height);           // Store if start x 
      }else{
        msi.erase(msi.find(-height));  // Delete if end x 
      }
      mii.erase(mii.begin());          // Finish this rectangle
    }
    if (*msi.begin() != last_height){  
      // height changed means that we up/down from last height, 
      // so here comes critical  
      ret.push_back(make_pair(cur, *msi.begin())); 
    }
  }
  return ret;
}
```



---

### 222 Count Complete Binary Tree Nodes

``` cpp
int countNodes(TreeNode* root) {
  if ( root==NULL) return 0;
  if ( root->left==NULL && root->right==NULL ) return 1;

  /* get left depth and right depth */
  int dep = 0;
  TreeNode *pL = root, *pR = root;
  while( pL && pR )
  {
    pL = pL->left;
    pR = pR->right;
    dep++;
  }
  if(!pL && !pR) return ((1<<dep) -1); // Perfect Tree

  return countNodes(root->left)+countNodes(root->right)+1;
}
```

---

### 230 Kth Smallest Element in BST

- Revisited needed. Need Simple solution. OJ will check tree structure.

``` cpp
// https://leetcode.com/discuss/43271/c-solution-using-in-order-traversal
void inorder(TreeNode* root, vector<int> &res){
  if(!root) return;
  inorder(root->left, res);
  res.push_back(root->val);
  inorder(root->right,res);

}
int kthSmallest(TreeNode* root, int k) {
  if(!root) return -1;
  vector<int> arr;
  inorder(root, arr);
  return arr[k-1];
}
```

---

### 223 Rectangle Area

- Interesting and Smart to quick calculating overlapping area if existed.

``` cpp
// https://leetcode.com/discuss/43549/just-another-short-way
int computeArea(int A, int B, int C, int D, int E, int F, int G, int H) {
  int left = max(A,E), right = max(min(C,G), left);
  int bottom = max(B,F), top = max(min(D,H), bottom);
  return (C-A)*(D-B) - (right-left)*(top-bottom) + (G-E)*(H-F);
}
```

---

### 232 Implement Queue using Stack

``` cpp
class Queue {
  private: 
    stack<int> q1;
    stack<int> q2;

  public:

    // Push element x to the back of queue.
    void push(int x) {
      q1.push(x);
    }

    // Removes the element from in front of queue.
    void pop(void) {
      if ( q2.size()==0 ) { 
        while(q1.size()!=0){
          q2.push(q1.top());
          q1.pop();
        }
      }
      q2.pop();
    }

    // Get the front element.
    int peek(void) {
      if ( q2.size()==0 ) { 
        while(q1.size()!=0){
          q2.push(q1.top());
          q1.pop();
        }
      }
      return q2.top();
    }

    // Return whether the queue is empty.
    bool empty(void) {
      return q1.size()==0 && q2.size()==0;
    }
};
```

---

### 233 Number of Digit One

- Revisited Needed
  
  > Go through the digit positions by using position multiplier `m` with values 1, 10, 100, 1000, etc.
  > 
  > For each position, split the decimal representation into two parts, for example split n=3141592 into a=31415 and b=92 when we're at m=100 for analyzing the hundreds-digit. And then we know that the hundreds-digit of n is 1 for prefixes "" to "3141", i.e., 3142 times. Each of those times is a streak, though. Because it's the hundreds-digit, each streak is 100 long. So `(a / 10 + 1) * 100` times, the hundreds-digit is 1.
  > 
  > Consider the thousands-digit, i.e., when m=1000. Then a=3141 and b=592. The thousands-digit is 1 for prefixes "" to "314", so 315 times. And each time is a streak of 1000 numbers. However, since the thousands-digit is a 1, the very last streak isn't 1000 numbers but only 593 numbers, for the suffixes "000" to "592". So `(a / 10 * 1000) + (b + 1)` times, the thousands-digit is 1.
  > 
  > The case distincton between the current digit/position being 0, 1 and >=2 can easily be done in one expression. With `(a + 8) / 10` you get the number of full streaks, and `a % 10 == 1` tells you whether to add a partial streak.
  > 
  > @ [AaronZhao](https://leetcode.com/discuss/user/AaronZhao) If last digit of a >= 2, a+8 will increase tens digit by 1, same as (a/10+1) as stefan explained. If a is 3140/3141 (last digit is 0/1), you only consider the case "" to "313", which is 314, same as 3148/10 or 3149/10, since the remaining part is not a full coverage and add b+1 if last digit is 1.
  > 
  > @ [StefanPochmann](https://leetcode.com/discuss/user/StefanPochmann) Yes, that's it, thanks Aaron :-) That expression shall tell me the number of full streaks, so I have to add 1 to a/10 if and only if the current digit is 2 or higher, and adding 8 does that. Similar to adding 0.5 to a float before converting to int when you want to round to the nearest integer.

``` cpp
// @ StefanPochmann
// https://leetcode.com/discuss/44281/4-lines-o-log-n-c-java-python?show=44357#c44357 
int countDigitOne(int n) {
  int ones = 0;
  for (long long m = 1; m <= n; m *= 10) {
    int a = n/m, b = n%m;
    ones += (a + 8) / 10 * m + (a % 10 == 1) * (b + 1);
  }
  return ones;
}
```

---

### 234 Palindorme LinkList

``` cpp
// O(n) space 
bool isPalindrome_iterate(ListNode* head) {
  if(head==NULL||head->next==NULL) return true;

  vector<int> vals; 

  ListNode *ptr = head;
  while(ptr!=NULL){
    vals.push_back(ptr->val);
    ptr = ptr->next;
  }

  int i = 0, j = vals.size()-1;
  while(i<=j)
    if(vals[i++]!=vals[j--]) 
      return false;
  return true;
}
```

---

### 235 Lowest Common Ancestor in Binary Search Tree

``` cpp
TreeNode* lowestCommonAncestor(TreeNode* root, TreeNode* p, TreeNode* q) {
  if( root==NULL ) return NULL;
  if( p   ==NULL ) return    q;
  if( q   ==NULL ) return    p;
  if( p->val > q->val ) return lowestCommonAncestor(root, q, p);
  if( p->val <= root->val && q->val >= root->val ) return root;
  if( q->val <  root->val ) { 
    // p < q < root 
    root = root->left;
  } else {
    // root < p < q
    root = root->right;
  }
  return lowestCommonAncestor(root, p, q);
}
```

---

### 236 Lower Common Ancestor in Binary Tree

- Revisited needed.

``` cpp
// If the current (sub)tree contains both p and q, then the function result is their LCA. If only one of them is in that subtree, then the result is that one of them. If neither are in that subtree, the result is null/None/nil.
// https://leetcode.com/discuss/45386/4-lines-c-java-python-ruby
TreeNode* lowestCommonAncestor(TreeNode* root, TreeNode* p, TreeNode* q) {
    if (!root || root == p || root == q) return root;
    TreeNode* left = lowestCommonAncestor(root->left, p, q);
    TreeNode* right = lowestCommonAncestor(root->right, p, q);
    return !left ? right : !right ? left : root;
}
```

--- 

### 237 Delete node in LinkedList

``` cpp
void deleteNode(ListNode* node) {
  if ( node == NULL ) return;
  if ( node->next == NULL ) return;

  ListNode* ptr = node->next;
  node->next = node->next->next;
  ptr->next = NULL;
  node->val = ptr->val;
  return;
}
```

---

### 249 Group Shifted Strings

``` cpp
string toShifted(const string s){
  if(s.length()==0) return string();
  if(s[0]=='a') return string(s); 
  int scnt = s[0]-'a';
  string a(s);
  for(int i=1;i<s.length();i++){
    a[i] = ((s[i]-scnt)<'a') ? s[i]+26-scnt : s[i]-scnt;
  }
  a[0]='a';
  return a;
}

vector<vector<string>> groupStrings(vector<string>& strings) {
  unordered_map<string, vector<string>> db;

  string key;
  for(auto v:strings){
    key = toShifted(v);
    if(db.count(key)){
      db[key].push_back(v); 
    } else {
      db[key]=vector<string>{v};
    }
  }

  vector<vector<string>> ans; 
  for(auto v:db){
    sort(v.second.begin(),v.second.end());
    ans.push_back(v.second);
  }
  return ans;
}
```

---

### 255 Verify Preorder sequence in BST

- Revisited needed. Stack.

``` cpp
// https://leetcode.com/discuss/52060/72ms-c-solution-using-one-stack-o-n-time-and-space
bool verifyPreorder(vector<int>& preorder){
    // using stack
    int sz = preorder.size();
    if(sz < 2) return true;
    stack<int> s;
    s.push(preorder[0]);
    int curr_p = INT_MIN;
    for(int i=1; i<sz; i++){ 
        if(s.empty() || preorder[i]<s.top()){ // if current node is less than stack top, then go to left subtree
            if(preorder[i]<curr_p) return false; 
            s.push(preorder[i]);
        }
        else{
            while(!s.empty() && s.top()<preorder[i]){ //find curr_p such that current node is right child of curr_p
                curr_p = s.top();
                s.pop();
            }
            s.push(preorder[i]);
        }
    }
    return true;
}
```

--- 

### 258 Add Digits

``` cpp
int addDigits(int num) {
  // Digital root
  // http://www.wikiwand.com/en/Digital_root
  //
  // It helps to see the digital root of a positive integer as the position it holds with respect to the largest multiple of 9 less than it. 
  // For example, the digital root of 11 is 2, which means that 11 is the second number after 9. 
  // Likewise, the digital root of 2035 is 1, which means that 2035 − 1 is a multiple of 9. 
  // If a number produces a digital root of exactly 9, then the number is a multiple of 9.
  return (num-9*((num-1)/9));
}
```

---

### 259 3Sum Smaller

``` cpp
// O(n^2) solution
int threeSumSmaller(vector<int>& nums, int target) {
  if ( nums.size()<2 ) return 0;
  sort(nums.begin(),nums.end());

  int i, j, k, sum, cnt = 0;
  for(i=0;i<nums.size()-2;i++){
    j = i+1, k = nums.size()-1;
    while(j<k) {
      sum = nums[i]+nums[j]+nums[k];
      if ( sum >= target ) { 
        k--;
      } else {
        cnt += k-j; // Calculate counts in this loop 
        j++; 
      }
    }
  }
  return cnt;
}
```

---

### 260 Single Number III

- Revisited Needed.

``` cpp
vector<int> singleNumber(vector<int>& nums) 
{
  // Pass 1 : 
  // Get the XOR of the two numbers we need to find

  // 320ms in 1000-loop
  int diff = 0; for (int num : nums) diff ^= num;
  // 360ms in 1000-loop
  // int diff = accumulate(nums.begin(), nums.end(), 0, bit_xor<int>());

  // Get its last set bit
  diff &= -diff;

  // Pass 2 :
  vector<int> rets = {0, 0}; // this vector stores the two numbers we will return
  for (int num : nums)
  {
    if ((num & diff) == 0) // the bit is not set
    {
      rets[0] ^= num;
    }
    else // the bit is set
    {
      rets[1] ^= num;
    }
  }
  return rets;
}
```

---

### 264 Ugly Number II

- The naive approach is to call isUgly for every number until you reach the nth one. Most numbers are not ugly. Try to focus your effort on generating only the ugly ones.
- An ugly number must be multiplied by either 2, 3, or 5 from a smaller ugly number. 
- The key is how to maintain the order of the ugly numbers. Try a similar approach of merging from three sorted lists: L1, L2, and L3.
- Assume you have Uk, the kth ugly number. Then Uk+1 must be Min(L1 * 2, L2 * 3, L3 * 5).

``` cpp
int nthUglyNumber(int n) {
  if ( n==1 ) return 1;

  static vector<int> cache {1}; 
  list<int> l1 {1}, l2 {1}, l3 {1};

  if ( cache.size() > n ) { 
    return cache[n-1];
  }

  int nth = 1, val;
  while(nth!=n) {
    val = min(min(l1.front()*2, l2.front()*3), l3.front()*5);
    if ( l1.front()*2 == val ) l1.pop_front();
    if ( l2.front()*3 == val ) l2.pop_front();
    if ( l3.front()*5 == val ) l3.pop_front();
    l1.push_back(val);l2.push_back(val);l3.push_back(val);
    nth++;
  }
  return val;
}

// Elegant C++ Solution O(N) space time with detailed explanation.
// https://leetcode.com/discuss/58186/elegant-c-solution-o-n-space-time-with-detailed-explanation
int nthUglyNumber(int n) {
    vector <int> results (1,1);
    int i = 0, j = 0, k = 0;
    while (results.size() < n)
    {
        results.push_back(min(results[i] * 2, min(results[j] * 3, results[k] * 5)));
        if (results.back() == results[i] * 2) ++i;
        if (results.back() == results[j] * 3) ++j;
        if (results.back() == results[k] * 5) ++k;
    }
    return results.back();
}
```

---

### 276 Paint Fence

- DP. The number is too big to have recursive or list all the possible.

``` cpp
int numWays(int n, int k) {
  if ( n==0 || k==0 ) return 0; 
  if ( n>2 && k<2  ) return 0;
  vector<int> v(n,0);
  v[0] = k; v[1] = k*k;
  for(int i=2;i<n;i++)
    v[i] = (k-1)*(v[i-1]+v[i-2]); 
  return v[n-1];
}
```

---

### 277 Find Celebrity

- first, if person A knows person B, then B could be the candidate of being a celebrity, A must not be a celebrity. We iterate all the n persons and we will have a candidate that everyone knows this candidate.
- second, we check two things after we get this candidate. 1. If this candidate knows other person in the group, if the candidate knows anyone in the group, then the candidate is not celebrity, return -1; 2. if everyone knows this candidate, if anyone does not know the candidate, return -1;

``` cpp
// https://leetcode.com/discuss/56350/straight-forward-c-solution-with-explaination
int findCelebrity(int n) {
    if(n<=1) return n;

    int candidate = 0;
    for(int i=1; i<n; i++){
        if ( !knows(i,candidate) ){
            candidate = i;
        }
    }

    for(int j=0; j<n; j++){
        if(j== candidate) continue;
        if( !knows(j,candidate) || knows(candidate,j) ){
            //if j does not know candidate, or candidate knows j, return -1;
            return -1;
        }
    }

    return candidate;
}
```



---

### 278 First Bad version

``` cpp
int firstBadVersion(int n) {
  int lower = 1, upper = n, mid;
  while(lower < upper) {
    mid = lower + (upper - lower) / 2;
    if(!isBadVersion(mid)) lower = mid + 1;   /* Only one call to API */
    else upper = mid;
  }
  return lower;   /* Because there will alway be a bad version, return lower here */
}
```

---

### 279 Perfect Square

- Dynamic Programming

``` cpp
/*************************************************************************************** 
 *
 * Given a positive integer n, find the least number of perfect square numbers (for 
 * example, 1, 4, 9, 16, ...) which sum to n.
 * 
 * For example, given n = 12, return 3 because 12 = 4 + 4 + 4; given n = 13, return 2 
 * because 13 = 4 + 9.
 *               
 ***************************************************************************************/
    /*
     * Dynamic Programming
     * ===================
     *   dp[0] = 0 
     *   dp[1] = dp[0]+1 = 1
     *   dp[2] = dp[1]+1 = 2
     *   dp[3] = dp[2]+1 = 3
     *   dp[4] = min{ dp[4-1*1]+1, dp[4-2*2]+1 } 
     *         = min{ dp[3]+1, dp[0]+1 } 
     *         = 1               
     *   dp[5] = min{ dp[5-1*1]+1, dp[5-2*2]+1 } 
     *         = min{ dp[4]+1, dp[1]+1 } 
     *         = 2
     *   dp[6] = min{ dp[6-1*1]+1, dp[6-2*2]+1 } 
     *         = min{ dp[5]+1, dp[2]+1 } 
     *         = 3
     *   dp[7] = min{ dp[7-1*1]+1, dp[7-2*2]+1 } 
     *         = min{ dp[6]+1, dp[3]+1 } 
     *         = 4
     *   dp[8] = min{ dp[8-1*1]+1, dp[8-2*2]+1 } 
     *         = min{ dp[7]+1, dp[4]+1 } 
     *         = 2
     *   dp[9] = min{ dp[9-1*1]+1, dp[9-2*2]+1, dp[9-3*3] } 
     *         = min{ dp[8]+1, dp[5]+1, dp[0]+1 } 
     *         = 1
     *   dp[10] = min{ dp[10-1*1]+1, dp[10-2*2]+1, dp[10-3*3] } 
     *          = min{ dp[9]+1, dp[6]+1, dp[1]+1 } 
     *          = 2
     *                           ....
     *
     *   So, the dynamic programm formula is
     *   
     *      dp[n] = min{ dp[n - i*i] + 1 },  n - i*i >=0 && i >= 1
     *
     */

    //using cache to optimize the dp algorithm
    int numSquares_dp_opt(int n) {
        if ( n <=0 ) return 0;

        static vector<int> dp(1, 0);
        if (dp.size() >= (n+1) ) return dp[n];

        for (int i=dp.size(); i<=n; i++ ) {
            int m = n;
            for (int j=1; i-j*j >= 0; j++) {
                m = min (m, dp[i-j*j] + 1);
            }
            dp.push_back(m);
        }

        return dp[n];
    }
```

---

### 283 Move Zeros

``` cpp
void moveZeroes(vector<int>& nums) {
  if (nums.size()<2) return;
  int i = 0, j = 0;
  // Makes i marks 1st zero position and j marks 1st non-zero position
  while(nums[i]!=0) i++;  
  j = i;
  while(nums[j]==0) j++;
  while(i<nums.size()&&j<nums.size()) {
    while(nums[i]==0&&nums[j]!=0) swap(nums[i++], nums[j]);
    while(nums[i]!=0) i++;
    while(nums[j]==0) j++;
  }
  return;
}
```

---

### 290 World Pattern

``` cpp
bool wordPattern(string pattern, string str) {
  unordered_set<string> s;
  unordered_map<char, string> db; 

  int i=0, j=0, k;
  string tmps; 
  while(i<pattern.length()&&j<str.length()){
    k = 0;
    while(j+k+1<str.length() && str[j+k+1]!=' ') k++;
    tmps = str.substr(j, k+1);
    if(db.count(pattern[i])) { 
      if(db[pattern[i]]!=tmps)
        return false;
    } else {
      if(s.count(tmps)) return false;
      db[pattern[i]] = tmps;
      s.insert(tmps);
      //cout << pattern[i] << " -> " << tmps << endl;
    }
    i++; j += k+2;
    //cout << i << " " << j << endl;
  }
  if(i<pattern.length() || j<str.length()) return false;
  return true;
}
```

---

### 293 & 294 Flip Game

- Revisit `stellari` solution.

``` cpp
vector<string> generatePossibleNextMoves(string s) {
  vector<string> ans;
  if(s.length()<2) return ans;
  for(int i=1;i<s.length();i++){
    if(s[i]=='+' && s[i-1]=='+'){
      string _s(s); 
      _s[i]=_s[i-1]='-';
      ans.push_back(_s);
    }
  }
  return ans;
}

bool existWinMoves(string s){
  auto move = generatePossibleNextMoves(s); // Opponent's turn
  if ( move.size()==0 ) return true;
  for(auto v:move){
    if ( !canWin(v) ) { 
      return false;
    }
  }
  return true;
}

bool canWin(string s) {
  static unordered_map<string,bool> cache; // Memorization: 684ms -> 60ms
  if ( s.length() < 2 ) return false;
  if ( cache.find(s)!=cache.end() ) return cache[s];
  auto move = generatePossibleNextMoves(s);
  if ( move.size()==0 ) return false; 
  for(auto v:move){ 
    if ( existWinMoves(v) ){
      cache[s] = true;
      return true;
    }
  }
  cache[s] = false;
  return false;
}

// @ stellari
// https://leetcode.com/discuss/64344/theory-matters-from-backtracking-128ms-to-dp-0ms  
int len;
string ss;
bool canWin(string s) {
  len = s.size();
  ss = s;
  return canWin();
}

bool canWin() {
  for (int is = 0; is <= len-2; ++is) {
    if (ss[is] == '+' && ss[is+1] == '+') {
      ss[is] = '-'; ss[is+1] = '-';
      bool wins = !canWin(); 
      ss[is] = '+'; ss[is+1] = '+';
      if (wins) return true;
    }
  }
  return false;
}

// @ StefanPochmann
bool canWin(string s) {
    replace(s.begin(), s.end(), '-', ' ');
    istringstream in(s);
    int G = 0;
    vector<int> g;
    for (string t; in >> t; ) {
        int p = t.size();
        while (g.size() <= p) {
            string x = t;
            int i = 0, j = g.size() - 2;
            while (i <= j)
                x[g[i++] ^ g[j--]] = '-';
            g.push_back(x.find('+'));
        }
        G ^= g[p];
    }
    return G;
}
```

---

### 296 Best Meeting Point

``` cpp
int minTotalDistance(vector<int>& grid) {
  int i = 0, j = grid.size() - 1, sum = 0;

  // For each distance pair, 
  // their sum distance to best meeting point should be their distance in between. 
  while(i < j) {
    sum += grid[j--] - grid[i++];
  }
  return sum;
}

int minTotalDistance(vector<vector<int>>& grid) {
  int m = grid.size(), n = grid[0].size();

  vector<int> I, J;
  // Push back each x-coordinate in increasing order
  for(int i = 0; i < m; i++) {
    for(int j = 0; j < n; j++) {
      if(grid[i][j] == 1) {
        I.push_back(i);
      }
    }
  }
  // Push back each y-coordinate in increasing order
  for(int j = 0; j < n; j++) {
    for(int i = 0; i < m; i ++) {
      if(grid[i][j] == 1) {  
        J.push_back(j);
      }
    }
  }
  return minTotalDistance(I) + minTotalDistance(J);
}
```

---

### 299 Bulls and Cows

- Idea to us

``` cpp

// Using counter 
// https://leetcode.com/discuss/69430/4-ms-c-using-counters
// 4ms 
string getHint(string secret, string guess) {
  int countS[10], countG[10];
  fill_n(countS,10,0);
  fill_n(countG,10,0);

  int i, len=guess.size(), ACnt=0, BCnt=0;
  for(i=0; i<len;++i)
  {
    if(guess[i]==secret[i]) ++ACnt;
    else
    {
      ++countG[guess[i] -'0'];
      ++countS[secret[i]-'0'];
    }
  }
  for(i=0;i<10;++i)
    BCnt += min(countS[i], countG[i]);

  return to_string(ACnt) + 'A'+ to_string(BCnt) + 'B';    
}
```

---

--- 

## Easy Section

### Palindorme

``` cpp
bool isPalindrome(string s) {
    int l=0, r=s.size()-1;
    while (l<r) {
        while (l<r && !isalnum(s[l]))
            l++;
        while (l<r && !isalnum(s[r]))
            r--;
        if (tolower(s[l])!=tolower(s[r]))
            return false;
        l++;
        r--;
    }
    return true;
}
```

---

### Shell

- World Count

`cat words.txt | tr -s " " "\n" | sort -r | uniq -c |  sort -r | awk '{print $2" "$1}'`

- Tenth line 
  
  `awk 'NR==10 {print;exit}' file.txt`

---

---

### Bit Manipulation

#### Count 1 bits

``` cpp
// O(m), m: # 1 bits
// Each time of "n &= n - 1", we delete one '1' from n.
// https://leetcode.com/discuss/27609/short-code-by-time-the-count-and-another-several-method-time
int hammingWeight(uint32_t n)
{
  int res = 0;
  while(n)
  {
    n &= n - 1;
    ++ res;
  }
  return res;
}

// This is a naive implementation, shown for comparison, and to help in understanding the better functions. 
// It uses 24 arithmetic operations (shift, add, and).
int hammingWeight(uint32_t n)
{
    n = (n & 0x55555555) + (n >>  1 & 0x55555555); // put count of each  2 bits into those  2 bits 
    n = (n & 0x33333333) + (n >>  2 & 0x33333333); // put count of each  4 bits into those  4 bits 
    n = (n & 0x0F0F0F0F) + (n >>  4 & 0x0F0F0F0F); // put count of each  8 bits into those  8 bits 
    n = (n & 0x00FF00FF) + (n >>  8 & 0x00FF00FF); // put count of each 16 bits into those 16 bits 
    n = (n & 0x0000FFFF) + (n >> 16 & 0x0000FFFF); // put count of each 32 bits into those 32 bits 
    return n;
}
```

---

### Reverse Bits

``` cpp
uint32_t reverseBits(uint32_t n){ 
  uint32_t ans = 0;
  for(int i=0;i<32;i++, n>>=1) {
    ans <<= 1;
    ans |= n&1;
  }
  return ans;
}
```

---

## Note

### qsort & median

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

void qsort(vector<int>&nums, int lo, int hi){
  if (nums.size()<2) return ;
  int piv = partition(nums,lo,hi);
  if ( lo  < piv-1 ) ksort(nums, lo, piv-1);
  if ( piv < hi    ) ksort(nums, piv,   hi);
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

By `KalaKuo`
2015.11.29