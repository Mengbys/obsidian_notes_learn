
# STD Lirary `unordered_map`

简单来说就是哈希表。

## 常用API

### 1. constructor

```cpp
unordered_map<int, int> first // empty
unordered_map<int, int> second( {{1,10},{2,20}} ); // init list
unordered_map<int, int> third(second); // copy
unordered_map<int, int> fourth(second.begin(), second.end()); // range
unordered_map<int, int> fifth = {{1,10},{2,20},{3,30}}; // init list v2
```

给哈希表赋值的方法：

```cpp
unordered_map<string, string> mymap;
mymap["China"] = "Beijing";
mymap["U.S."] = "Washington";
mymap["U.K."] = "London";
mymap["France"] = "Paris";
mymap["Russia"] = "Moscow";
mymap["Germany"] = "Berlin";
mymap["Japan"] = "Tokyo";
```

### 2. `insert`

```cpp
unordered_map<int, int> ht1, ht2 = {{1,10},{2,20},{3,30}};
pair<int, int>p(4,40);
ht1.insert(p); // insert pair
ht1.insert(ht2.begin(), ht2.end()); // range insertion
ht1.insert({{5,50},{6,60}}); // insert a init list
```

### 3. traverse

```cpp
unordered_map<int, int> ht = {{1,10},{2,20},{3,30}};
for(auto &it: ht)
	cout<<it.first<<": "<<it.second<<endl;
```

### 4. `erase`

```cpp
unordered_map<string, string> mymap = {...};
mymap.erase(mymap.begin()); // erase by iterator
mymap.erase("France"); // erase by key
mymap.erase(mymap.find("France"), mymap.end()); // erase by range
```

### 5. `find`

```cpp
unordered_map<string, string> mymap = {...};
mymap.find("France"); // return an iterator
// if not found, return mymap.end()
```

### 6. `count`

```cpp
unordered_map<string, string> mymap = {...};
int cnt = mymap.count("France"); // return 1 or 0
// 1 means found, 0 means not found

// usage
if(!mymap.count("France"))
	...
```

