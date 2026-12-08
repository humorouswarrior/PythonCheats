# PythonCheats

Short, runnable notes on the Python standard library pieces that make problem solving (competitive programming,
interview questions, scripting) faster and cleaner. Each file covers one tool with small examples and comments.

| Topic | Files |
|---|---|
| Input, output, basics | [`1_typecastInput.py`](1_typecastInput.py) · [`2_minmaxsum.py`](2_minmaxsum.py) · [`3_sortingInbuilt.py`](3_sortingInbuilt.py) · [`4_Enumerate.py`](4_Enumerate.py) |
| `collections` | [`deque`](5_Deque_Collections_mod.py) · [`Counter`](6_counter_collections_mod.py) · [`defaultdict`](7_defaultdict_collections_mod.py) · [`OrderedDict`](8_ordereddict_collections_mod.py) · [`namedtuple`](9_namedtuples_collections_mod.py) |
| Algorithms helpers | [`heapq`: priority queues](10_heapq_priority_queue.py) · [`bisect`: binary search](11_bisect_binary_search.py) · [`itertools`](12_itertools.py) |
| Modules | [`math`](13_math_module.py) · [`random`](14_random_module.py) |
| Built-in methods | [lists](15_list_methods.py) · [dicts](16_dict_methods.py) · [sets](17_set_methods.py) · [strings](18_string_methods.py) |

## Running the examples

Each script reads from `input.txt` and writes to `output.txt` (a common competitive-programming setup, so you can
edit the input and re-run without typing it each time):

```bash
python3 10_heapq_priority_queue.py && cat output.txt
```

Standard library only; any Python 3.8+ works.
