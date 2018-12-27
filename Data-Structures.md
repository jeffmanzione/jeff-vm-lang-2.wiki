# Data Structures
## Hash Map
### Definition
`class Map`
* `new(sz)`: Creates a new Map with a hashtable of size `sz`.
* `m[k] = v`: Associates the given value `v` with the given key `k` for the give `Map`, `m`.
* `m[k]`: Returns the value associated with the key `k` for the give `Map`, `m`.
* `k in m`: Returns `True` if `k` is in the given `Map`, `m`, `False` otherwise.
* `iter()`: Returns an iterator of (key, value) pairs in the `Map`.
### Example
#### Program
    map = struct.Map(31)
    
    map['cat'] = 123
    map['in'] = 234
    map['the'] = 345
    map['hat'] = 456
    
    for k,v in map {
      io.println(k,v)
    }
#### Output
    (cat,123)
    (in,234)
    (the,345)
    (hat,456)
### Implementation
    class Map {
      def new(sz) {
        self.sz = sz
        self.table = []
        self.table[self.sz] = None ; Only perform resize once.
        self.keys = []
      }
      def __set__(const k, const v) {
        hval = hash(k)
        if hval < 0 hval = -hval
        pos = hval % self.sz
        if ~self.table[pos] {
          self.table[pos] = [(k,v)]
          self.keys.append(k)
          return None
        }
        entries = self.table[pos]
        for i=0, i<entries.len, i=i+1 {
          if k == entries[i][0] {
            old_v = entries[i][1]
            entries[i] = (k,v)
            return old_v
          }
        }
        entries.append((k,v))
        self.keys.append(k)
        return None
      }
      def __index__(const k) {
        hval = hash(k)
        pos = hval % self.sz
        if ~self.table[pos] {
          return None
        }
        entries = self.table[pos]
        for i=0, i<entries.len, i=i+1 {
          if eq(k, entries[i][0]) {
            return entries[i][1]
          }
        }
        return None
      }
      def __in__(const k) {
        self.__index__(k) != None
      }
      
      def iter() const {
        KVIterator(self.keys.iter(), self)
      }
    }