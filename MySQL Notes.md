# Notes on MySQL

# Memory utilization

Show memory used by each MySQL process:

```
ps aux | grep 'mysql' | awk '{print $6/1024 " MB";}'
```

Results:

```
0 MB
14.4219 MB
0.9375 MB
```



Copyright 2004-2016 Philip Lembo
