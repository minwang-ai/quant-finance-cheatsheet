
# Iterables
Anything you can **loop over** with a for loop is an iterable.

- **ordered sequences (string, list, tuple,`range()`)**: support indexing and slicing. 
- **unordered collections (dictionary, set)**: support key lookup but not slicing. 
- **streams (iterators, generators, open files**): do not support indexing or slicing; **exhaust after one pass** (generates each value on the fly and discards it once delivered).
```text
┌────────────────────────────────────────────────────────┐
│                      Iterables                         │
│  (Anything you can loop over with `for item in x:`)    │
│                                                        │
│   ┌──────────────────┐    ┌────────────────────────┐   │
│   │    Containers    │    │       Iterators        │   │
│   │ (list, str,      │    │ (Stateful stream:      │   │
│   │  tuple, dict,    │    │  has `__next__()`)     │   │
│   │  set, range)     │    │   ┌────────────────┐   │   │
│   │                  │    │   │   Generators   │   │   │
│   │                  │    │   │ (Created with  │   │   │
│   │                  │    │   │  `yield` or    │   │   │
│   │                  │    │   │  `(x for x..)` │   │   │
│   │                  │    │   └────────────────┘   │   │
│   └──────────────────┘    └────────────────────────┘   │
└────────────────────────────────────────────────────────┘
```

## Slicing for Ordered Sequences
a universal technique in Python used to extract parts of **ordered sequences (string, list, tuple)**. 

| Syntax | Meaning | Note | 
| :--- | :--- | :--- |
| `data[start: stop: step]` | - `:` separate start, stop, and step <br> - Inclusive Start, Exclusive Stop, i.e., [start, stop) |  - optional: Omitting start means "from beginning" <br> - optional: Omitting stop means "to end" |
| **Negative indices** means **count from the end** |  **-1** means the **last** element <br>  -2 means the last 2nd element |
| `step` | determine selection intervals | **Negative step reverses order** |

### Slicing cheat sheet

| Operation | Syntax | Meaning | Example (`"Python"`) | Output | Complexities |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Basic Slicing** | `data[start:stop]` | Extract elements from `start` to `stop-1`. | `"Python"[1:4]` | `"yth"` |  $O(k)$ |
| **Omitting start** | `data[:stop]` | start from the beginning up to `stop-1`. | `"Python"[:4]` | `"Pyth"` |  $O(k)$ |
| **Omitting stop** | `data[start:]` | From `start` to the end. | `"Python"[2:]` | `"thon"` |  $O(k)$ |
| **Using step** | `data[start:stop:step]` | Extract with step intervals. | `Python"[::2]` | `"Pto"` |  $O(k)$ |
| **Full Slice** | `data[:]` | Return the entire sequence. | `"Python"[:]` | `"Python"` |  $O(n)$ |
| **Negative Indexing** | `data[-start:-stop]` | Count from the end (-1 is the last element). | `"Python"[-5:-2]` | `"yth"` |  $O(k)$ |
| **Reverse a Sequence** | `data[::-1]` | Reverse the sequence. | `Python"[::-1]` | `"nohtyP"` |  $O(n)$ |
| **Skipping Elements** | `data[::k]` | Select every k-th element. | `"Python"[::3]` | `"Ph"` |  $O(n/k)$ |
| **Negative Step** | `data[start:stop: -step]` | Pick elements in reverse order. | `"Python"[4:1:-1]` | **`"oht"`** |  $O(k)$ |

**Complexity** Note: 
- Time & Space: Both are $\color{blue}O(k)$, where $k$ is the length of the resulting slice. 


## Packing and Unpacking
|  | Definition | Syntax | When to Use |
|---|---|---|---|    
| Tuple **Packing**| assign **multiple values** to **a single tuple** variable.  <br><br> - The values are **automatically** packed into a tuple, **even without** explicit parentheses `()`, we can **either keep or omit** the parentheses | `tuple_var = element_1, ... ,  element_n` | In function defination, return multiple values <br>`return elem_1, ... ,elem_n`|
| **Iterable Unpacking**| assigns the elements of **any iterable** to **multiple** individual variables.<br><br> - The **number of variables** on the left-hand side **must match** the number of elements in the tuple (**unless** using the `*` operator)  | `var_1, ... , var_n = iter_var`| - Unpack function return value: <br> `var_1, ..., var_n = fn()`<br><br> - Loop over a **list of tuples/list**: <br>  <pre><code>students = [("Alice", 95), ("Bob", 87), ("Charlie", 91)]<br>for name, score in students: <br>    xs...</code></pre>  <br><br>- Open Files: a file object is an iterable of lines <br> <pre><code>with open("data.csv") as f:<br>    header, first_row, *remaining_rows = f</code></pre> |

### Iterable unpacking
| Features  | Meaning | Syntax |
|---|---|---|  
| **Swap** Variables | an elegant way to **swap** the values of two variables **without** creating a **temporary variable**. |  `a, b = b, a`|
| **Extended** Unpacking|  When we **only need some elements**, use the `*` operator to collect multiple items into a **list**.|  `tuple_var = (elem_1, elem_2, ..., elem_n)`<br><br> `var_1, var_2, *rest = tuple_var` <br> `first, *middle, last = tuple_var`|
| **Ignore** Unwanted Values| When we do not need all elements, use an underscore `_` as a **placeholder**. | `var_1, *_, var_n = tuple_var`|

## Build-in Methods for General Iterables

| Method | Purpose | Scope | Syntax | Parameters | Return Value | Complexities |
| :--- | :--- | :--- | :--- | :--- | :--- |:--- |
| [**`sorted()`**](https://docs.python.org/3/library/functions.html#sorted) | Build a **new sorted list** from **any iterable**. Uses Timsort. | any **iterable** | `sorted(iterable, key=None, reverse=False)` | - **iterable**: **Any** iterable object.<br> - **key** (Optional): Same as `list.sort()`. A **function or callable** taking one argument as **sorting criteria**. Note: just function name **without()**. **Default**: **lexicographical order** for nested lists (i.e., first sort by `x[0]`, if `x[0]` is the same, further sorts by `x[1]`). <br>  •  [*Multi-level of sorting*](https://docs.python.org/3/howto/sorting.html): <br>`from operator import itemgetter, attrgetter`<br>  `key = itemgetter(obj_idx_1, obj_idx_2)` or <br>  `key = attrgetter(obj_attr_1, obj_attr_2) ` <br>  •  [*use partial() to reduce arugments*](https://docs.python.org/3/library/functools.html#functools.partial):  <br> `from functools import partial`<br>  `key=partial(multi_argument_func)` <br> - **reverse** (Optional): Same as `list.sort()`. Boolean flag for order. **Default**: **ascending** (`False`); descending (`True`).  | **New** sorted list | Time:  $O(n \log n)$<br>Space:  $O(n)$ |
| [**`zip()`**](https://docs.python.org/3/library/functions.html#zip) | **Combine multiple iterables** element-wise into **tuples**.<br><br>**Additional Tricks:**<br>• *Unzip*: <br> `var1, var2 = zip(*var)`<br>• *Chunking a list into equal size n*: <br> `zip(*[iter(s)] * n, strict=True)`| any **iterable** | `zip(*iterables, strict=False)` | - ***iterables**: Two or more **any iterable** inputs.<br> - **strict** (Optional): Boolean flag for equal length. <br> If `True`, forces equal length check. **Default** `False` (stops when the shortest iterable is exhausted, ignore the remaining items in the longer iterables). If iterables must to be of equal length, set strict=True | A iterator of tuples, one tuple per index position (a lazy iterator, so no actual tuples are created until you iterate or convert it using `list()`, `set()`, etc.) | Time:  $O(n)$<br>Space:  $O(1)$ (lazy, unless cast) |
|[**`.index()`**](https://docs.python.org/3/library/stdtypes.html#sequence.index) | Return the **index** of the **first occurrence** of value in sequence. | any **sequence** (list, string, tuple)| `sequence.index(value[, start[, stop]])` | - `value`: value to find <br> -`start`/`end`: (optional) search range  (efficient searching of subsections **without copying any data**.)<br> Caution: **Not all** sequence types support passing the `start` and `stop` arguments. | `int` (index of match); raises **`ValueError`** if not found |  $O(n)$ |
