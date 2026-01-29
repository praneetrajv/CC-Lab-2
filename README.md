# Cloud Computing Lab – 2  
**Monolithic Architecture Performance Optimization**  

**Name:** Praneet Raj V  
**SRN:** PES2UG23CS433  
**Section:** G  
**GitHub:** https://github.com/praneetrajv/CC-Lab-2  

---

## Overview
This project demonstrates performance optimization in a **monolithic FastAPI application** used for a college fest system (registration, events, my-events, checkout).

The focus of **Part 6** is optimizing the `/checkout` route to improve performance under load.

---

## Part 6 – Checkout Optimization

### Bottleneck
The checkout logic used a **while loop that incremented the total one unit at a time**, making execution time proportional to the fee amount (O(n)), causing high CPU usage.

### Change Made
The inefficient while-loop was replaced with a **direct summation of event fees** using a single loop.

### Why Performance Improved
The new logic avoids thousands of unnecessary iterations and computes the total in one pass, reducing CPU load and improving response time.

---

## Load Testing Result (Locust)

| Metric | Before | After |
|--------|--------|-------|
| Avg Response Time | ~113 ms | ~107 ms |
| Requests/sec | ~0.7 | ~0.7 |

The API became faster while handling the same load.

---

## Conclusion
Optimizing inefficient logic in a monolithic application significantly improves performance and stability, showing why careful backend design is critical for scalable systems.
