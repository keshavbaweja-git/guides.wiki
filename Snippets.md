### Print a map
```
Arrays.toString(map.entrySet().toArray());
```

### Print a string repeated number of times
```
    void printLine(String str, int times) {
        String repeated = new String(new char[times]).replace("\0",
                str);
        System.out.println(repeated);
    }
```