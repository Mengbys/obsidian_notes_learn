# STD Library `unordered_set`

集合。无需存储，元素独一无二不重复。可以看作是key等于value的哈希表。

## 常用API

### 1. constructor

```cpp
unordered_set<string> first; // empty
unordered_set<string> second( {"red", "green", "blue"} ); // init list
unordered_set<string> third(second); // copy
unordered_set<string> fourth(third.begin(), third.end()); // range
unordered_set<string> fifth = {"red", "green", "blue"};
```

### 2. travese

```cpp
unordered_set<string> oc( {"red", "green", "blue"} );
for(auto &it: oc)
	cout<<it<<endl;
```

### 3. `find`

```cpp
unordered_set<string> myset = { "red","green","blue" };
unordered_set<string>::const_iterator it = myset.find ("red"); // return a iterator. If not found return myset.end()
```

### 4. `count`

```cpp
unordered_set<string> myset = { "red","green","blue" };
int cnt = myset.count("red"); // return 1 or 0
// 1 means found, 0 means not found

// usage
if(!myset.count("purple")) // 如果集合里没有purple，则
	...
```
