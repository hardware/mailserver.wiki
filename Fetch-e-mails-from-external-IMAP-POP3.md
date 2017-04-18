To enable fetchmail feature, set `ENABLE_FETCHMAIL` to `true` in your docker-compose.yml :

```
environment:
  - ENABLE_FETCHMAIL=true
```

Then add retrieval settings in postfixadmin like this :

![](https://i.imgur.com/I1j91jq.png)

You can change the fetchmail polling interval with `FETCHMAIL_INTERVAL` (in minutes) :

```
environment:
  - ENABLE_FETCHMAIL=true
  - FETCHMAIL_INTERVAL=5
```



