# Never let an empty model answer count as a verdict

**Broke:** a background worker sent finished conversations to a local model, five at a time, to
pull out facts about the user. In a live test, a test user said they had moved to another city.
The model answered the batch with `[]`. The code read that as "nothing worth keeping" and
marked all five processed. The queue skips processed ones: the move was never read again.

**Why:** an empty list meant both "I looked and found nothing" and "I did not really look". The
conversation alone gave the right fact 5 times out of 5. In the batch of five: `[]` 5 times out
of 5. In a batch cut to three: right 4 times, empty once.

The first fix pinned temperature and seed, re-asked one conversation at a time and took a second
empty answer as final. In its first live run it closed conversations with zero facts, five of them
within two seconds. A later check showed those five held none. Luck: with pinned sampling the
retry was the same roll shown twice, not a second opinion.

**Fix:** an empty answer never closes an item. In a batch, only items with a fact that passed
validation are closed; the rest are checked alone. Alone, an empty answer is an attempt; at the
cap the item is shelved. The cap only stops the loop: a pinned repeat adds no evidence. So a
shelved item returns to the queue only when the model or the prompt changes.

```python
MAX_ATTEMPTS = 3

def step(item, facts, batch_size=1):
    # facts: validated facts for THIS item
    if facts:
        item.update(done=True, facts=facts)
        return "done"
    if batch_size > 1:
        return "recheck alone"
    item["attempts"] += 1               # never a close
    return "shelved" if item["attempts"] >= MAX_ATTEMPTS else "retry"
# queue: not done, under cap (new model: reset)

item = {"attempts": 0}
assert step(item, [], batch_size=5) == "recheck alone" and item["attempts"] == 0
assert step(item, ["moved to another city"]) == "done"

item = {"attempts": 0}
assert [step(item, []) for _ in range(3)] == ["retry", "retry", "shelved"]
```

The price: a conversation with no facts uses every attempt and stays shelved. A shelf can be
counted; a wrongly closed item cannot be found.

**When not to use:** when the source is kept and a full re-scan is cheap: a wrong close is then
a rerun, not a loss.
