# 1. ser 1000
```
./run ser --apis databind --libs fastjson,quickbuf_json --size 1000
```

## 1.1 aws.c5

### 2.0.55
```
Benchmark                         Mode  Cnt     Score    Error  Units
Serialization.fastjson           thrpt   20  1711.102 ?  6.755  ops/s
Serialization.fastjson_features  thrpt   20  1725.999 ? 45.770  ops/s
Serialization.quickbuf_json      thrpt   20  1727.630 ?  9.793  ops/s
```

# 2. deser users 1000
* command
```
./run deser --apis databind --libs fastjson,wast --size 1000 --datatype users
```

## 2.1 aws.c5

### 2.0.55
```
Benchmark                           Mode  Cnt     Score    Error  Units
Deserialization.fastjson           thrpt   20  1571.885 ? 15.332  ops/s
Deserialization.fastjson_features  thrpt   20  1660.497 ?  3.215  ops/s
Deserialization.wast               thrpt   20  1334.896 ?  4.489  ops/s
```

### 2.0.54
```
Benchmark                           Mode  Cnt     Score     Error  Units
Deserialization.fastjson           thrpt   20  1133.275 ? 351.928  ops/s
Deserialization.fastjson_features  thrpt   20  1667.942 ?   2.286  ops/s
Deserialization.wast               thrpt   20  1336.766 ?   4.825  ops/s
```

### 2.0.48
```
Benchmark                  Mode  Cnt     Score     Error  Units
Deserialization.fastjson  thrpt   20   997.373 ? 248.012  ops/s
Deserialization.wast      thrpt   20  1535.119 ?   2.847  ops/s
```