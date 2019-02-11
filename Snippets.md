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

### Pretty print a Duration
```
import static org.apache.commons.lang3.time.DurationFormatUtils.formatDurationHMS;
  public String stringifyDuration(long millis) {
        return formatDurationHMS(millis);
    }
```