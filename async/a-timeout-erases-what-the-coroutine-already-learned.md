# A timeout erases what the coroutine already learned

**Broke:** in review, we found that one coroutine read several values under one deadline and
returned the result. When a slow read hit the deadline, the values that had already been read were
lost with it. The answer fell back to a default.

**Why:** `asyncio.wait_for` cancels the coroutine. Unless it catches the cancellation, everything
in its local variables is lost and the caller gets only `TimeoutError`. Tuning the time limit
did not fix it, and the first fallback value we added covered one of the three places where a
known value was kept.

**Fix:** split reading from answering. Reads only fill a dict that lives outside the deadline. The
answer is a plain function over that dict, with no `await` in it. Run the reads concurrently, or a
slow first read still blocks the fast ones.

```python
import asyncio

async def read(state, name, delay, value):
    await asyncio.sleep(delay)
    state[name] = value

async def all_or_nothing():
    async def work():
        got = {}
        await read(got, "zone", 0.01, "north")
        await read(got, "length", 1, 90)         # the slow read
        return got
    try:
        return await asyncio.wait_for(work(), 0.1)
    except asyncio.TimeoutError:
        return {}

async def keep_partial():
    state = {}
    reads = asyncio.gather(read(state, "length", 1, 90),
                           read(state, "zone", 0.01, "north"))
    try:
        await asyncio.wait_for(reads, 0.1)
    except asyncio.TimeoutError:
        pass
    return state
def answer(state):                               # no await: uses what arrived
    return f"{state.get('zone', 'unknown')}, {state.get('length', 60)} min"
assert asyncio.run(all_or_nothing()) == {}
assert answer(asyncio.run(keep_partial())) == "north, 60 min"
```

In the test, make the slow read slow on purpose, as above. If the bug needs a stalled event loop,
stall it yourself with `time.sleep`. A test that depends on real load passes one day and fails
the next.

**When not to use:** when a partial result is worse than none — fields that only make sense
together, or anything that must be saved as one transaction. This code covers the deadline only:
handle errors inside each read. And `wait_for` cannot interrupt blocking code.
