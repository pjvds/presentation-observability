autoscale: true

# Observability 👀

---

## What?

> Observability is a measure of how well internal state of a system can be inferred from knowledge of its external outputs.

-- wikipedia.org/Observability

---

## Monitoring vs. observability

* Monitoring: something we do
* Observability: property of a system

---

## Is this observable?

[.column]

![inline](https://media0.giphy.com/media/v1.Y2lkPTc5MGI3NjExaDB3dWN5dmpiczNnYWt4dXFvc3lyeGt4ajQ2M3Brc2QwMThwbzd2eCZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/yjZedIjQFzXHaSVmax/giphy.gif)

[.column]

``` typescript
api.get('/posts', (c) => {
  const { limit, offset } = c.req.query()

  const posts = getPosts({ limit, offset })
  return c.json({ posts })
})
```

---

## Observability is determined by the amount of externalization

* logs
* metrics
* events

---

## Logging

``` typescript
api.get('/posts', (c) => {
  const { limit, offset } = c.req.query()

  // add user context to logs
  const log = c.log.child({ user: c.env.username })

  // capture intent with stable log message
  log.info("Fetching posts", { limit, offset })

  try {
    const posts = getPosts({ limit, offset })
    c.log.info("Fetched posts", { count: posts.length })

    return c.json({ posts })
  } catch (err) {
    c.log.error("Failed to fetch posts", { err })
    throw err
  }
})
```

---

> logs are crucial for observing and troubleshooting system behavior, they shouldn't be used for monitoring. Since they only capture **predefined events and errors**, they aren't suitable for trend analysis or anomaly detection.

-- [Logging Best Practices, #12](https://betterstack.com/community/guides/logging/logging-best-practices/)

---

## Stable log messages

---

## Bad

``` typescript
// BAD
catch(err){
    log.error(`Failed to fetch posts for user ${userId}: ${err.message}`)
    throw err;
}
```

---

## Good

``` typescript
// GOOD
catch(err){
    log.error("Failed to fetch user posts", { userId, err })
    throw err;
}
```

---

## Better

``` typescript
// BETTER
const log = c.log.child({ userId, project, c.ctx.requestId })

try{
    // ...
}
catch(err){
    log.error("Failed to fetch user posts", { errorMessage: err.message })
    throw err;
}
```

---

## Log filter

![inline](log-filter-1.png)

---

## Log filter

![inline](log-filter-2.png)

---

## Log filter

![inline](log-filter-3.png)

---

## Log aggregation

![inline](xray-users-top-list.png)

---

## Log aggregation

![inline](xray-users-tree-map.png)

---


<!--
## 

![inline](200-ok.jpg)

---
-->

## 200 OK

![inline](200-ok-alt.jpg)

---

## Health Checks

---

## Three types

* **Liveness**: Is the app alive?
* **Readiness**: Can it accept traffic?
* **Startup**: Has it finished starting?

---

## Health endpoint

``` typescript
api.get('/health', async (c) => {
  const db = await checkDatabase()
  const cache = await checkCache()
  
  if (!db.healthy || !cache.healthy) {
    return c.json({ status: 'unhealthy' }, 503)
  }
  
  return c.json({ status: 'healthy' })
})
```

---

## Best practices

* Keep checks fast (< 1s)
* Check critical dependencies only
* Don't include business logic
* Return proper HTTP status codes

---

## Quick tip:

https://jsonapi.org/

![inline](json-api.png)

---

## Wanna learn more? 🧠

![inline](book.jpg)

**Book is free!**

---


## Thank you! 🙏

---
