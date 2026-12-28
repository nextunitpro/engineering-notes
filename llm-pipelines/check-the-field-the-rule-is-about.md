# Check the field the rule is about, not the proof the model attached

**Broke:** a model wrote the hook text for a video cover, using words from the video. The rule was
"what the cover promises is said in the first 5 seconds". The output had two fields: the hook, and
a quote that proves the rule. All 18 results passed the check. In 4 of them, all for one video, the
hook came from seconds 35–47.

**Why:** the code checked the time of the proof quote. The model followed the rule to the letter:
it took the proof from seconds 0–5 and the hook from wherever it liked. Nothing tied the two
fields together.

**Fix:** validate the thing that goes out, not a quote attached for another rule. Tie the check to
the words behind the hook and compute their time in code. The sketch assumes a verbatim hook; if
the model may rephrase, time every meaningful word.

```python
WORDS = [(0.4, "today"), (1.1, "we"), (1.5, "fix"), (2.0, "a"), (2.3, "leak"),
         (36.0, "nobody"), (36.6, "checks"), (37.1, "this"), (37.5, "valve")]

def start_of(phrase):
    want = phrase.lower().split()       # normalise punctuation in real use
    texts = [w for _, w in WORDS]
    for i in range(len(texts) - len(want) + 1):
        if want and texts[i:i + len(want)] == want:
            return WORDS[i][0]
    return None                         # empty, or not in the transcript

out = {"hook": "nobody checks this valve",      # what goes out
       "proof": "today we fix a leak"}          # what the model offers

def within_5s(phrase):
    t = start_of(phrase)
    return t is not None and t <= 5

assert within_5s(out["proof"])          # old check: green
assert not within_5s(out["hook"])       # new check: the hook starts at 36 s
assert not within_5s("")                # an empty hook is not a pass
```

Before you trust a new check, run it over old outputs that passed. Our first fix timed the quote
the model gave for the hook: it caught the 4, but could not see a hook word spoken at 44 seconds.
We then timed every meaningful word.

**When not to use:** when the proof is the result — one field, nothing to swap. When the rule is
about meaning ("the hook is honest"), no field lookup will do; that needs a second reader. And
know the limits: this checks where the phrase starts, not where it ends, and it takes the first
match.
