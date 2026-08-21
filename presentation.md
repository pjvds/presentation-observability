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

## 200 OK

![inline](200-ok-alt.jpg)

---

## Quick tip:

https://jsonapi.org/

![inline](json-api.png)

---

## Observability is determined by the amount of externalization

* logs
* metrics
* events
* health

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

## Metrics

---

## Types of metrics

* **Counter**: Things that go up (requests, errors)
* **Gauge**: Point-in-time values (memory, connections)
* **Histogram**: Distribution of values (response times)

---

## Good

``` typescript
// GOOD
api.get('/posts', async (c) => {
  metrics.increment('api.requests')
  
  const start = Date.now()
  const posts = getPosts()
  const duration = Date.now() - start
  
  metrics.timing('api.posts.duration', duration)
  
  return c.json({ posts })
})
```

---

## Better

``` typescript
// BETTER
api.get('/posts', async (c) => {
  const timer = metrics.startTimer()
  
  try {
    const posts = getPosts()
    metrics.increment('api.requests', { status: 'success' })
    timer.end('api.posts.duration')
    return c.json({ posts })
  } catch (err) {
    metrics.increment('api.requests', { status: 'error' })
    timer.end('api.posts.duration')
    throw err
  }
})
```

---

## Best

``` typescript
// BEST - Metrics middleware
api.use(metricsMiddleware())

api.get('/posts', async (c) => {
  const posts = getPosts()
  
  // Custom business metrics
  metrics.gauge('posts.active', posts.length)
  
  return c.json({ posts })
})

// Middleware automatically tracks:
// - Request count (by route, method, status)
// - Response time (p50, p95, p99)
// - Error rate
```

---

## What to measure

* **Latency**: How long requests take
* **Traffic**: Requests per second
* **Errors**: Error rate/count
* **Saturation**: Resource usage (CPU, memory)

---

## Events

---

## Logs vs Metrics vs Events

* **Logs**: Diagnostic breadcrumbs
* **Metrics**: Aggregated numbers over time
* **Events**: Structured moments that matter

---

## Good

``` typescript
// GOOD
api.post('/orders', async (c) => {
  const order = await createOrder(c.req.json())
  
  c.log.info('Order created', { 
    orderId: order.id, 
    amount: order.total 
  })
  
  return c.json({ order })
})
```

---

## Better

``` typescript
// BETTER
import { datadogRum } from '@datadog/browser-rum'

api.post('/orders', async (c) => {
  const order = await createOrder(c.req.json())
  
  datadogRum.addAction('order_created', {
    orderId: order.id,
    userId: c.user.id,
    amount: order.total,
    items: order.items.length
  })
  
  return c.json({ order })
})
```

---

## When to use events

* Business moments (signup, purchase, cancellation)
* Audit trail / compliance
* Cross-system coordination
* Real-time analytics & dashboards

---

## Health Checks

---

## Three types

* **Liveness**: Is the app alive?
* **Readiness**: Can it accept traffic?
* **Startup**: Has it finished starting?

---

## Bad

``` typescript
// BAD
api.get('/health', (c) => {
  return c.json({ status: 'ok' })
})
```

---

## Good

``` typescript
// GOOD
api.get('/health', async (c) => {
  const db = await db.query('SELECT 1')
  const cache = await cache.ping()
  
  return c.json({ status: 'healthy' })
})
```

---

## Better

``` typescript
// BETTER
api.get('/health', async (c) => {
  const checks = await Promise.allSettled([
    checkDatabase(),    // with timeout
    checkCache()        // with timeout
  ])
  
  const healthy = checks.every(r => r.status === 'fulfilled')
  
  return c.json(
    { status: healthy ? 'healthy' : 'unhealthy' },
    healthy ? 200 : 503
  )
})
```

---

## Even Better

``` typescript
// Liveness: just check if app is running
api.get('/health/live', (c) => c.json({ status: 'ok' }))

// Readiness: check dependencies
api.get('/health/ready', async (c) => {
  const ready = await checkDependencies()
  return c.json(
    { status: ready ? 'ready' : 'not ready' }, 
    ready ? 200 : 503
  )
})
```

---

## Anti-patterns

* No timeouts (hung checks = restart loops)
* Checking non-critical dependencies
* Too slow (> 1-2s blocks orchestrator)
* Calling external services (cascading failures)
* Requiring authentication

---

## Wanna learn more? 🧠

![inline](book.jpg)

**Book is free!**

---


## Thank you! 🙏
