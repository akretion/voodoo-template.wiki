Do that kind of change in the ak command to expose the container Postgresql server on port 5532 for instance:
```
-    PORTS="-p $PORT:8069 -p $POLLING_PORT:8072"
+    PORTS="-p $PORT:8069 -p $POLLING_PORT:8072 -p 5532:5432"
```

Open question: do we need an option for that?