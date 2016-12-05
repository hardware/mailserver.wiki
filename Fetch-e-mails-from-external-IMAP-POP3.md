To enable fetchmail feature, set `ENABLE_FETCHMAIL` to `true` in your docker-compose.yml :

```
environment:
  - ENABLE_FETCHMAIL=true
```

Then add retrieval settings in postfixadmin like this :

![](https://i.imgur.com/I1j91jq.png)

Due to implementation of fetchmail mechanism in this docker image, polling interval has been set to **10 minutes**, you can't change it.



