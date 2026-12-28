# Strip only known tags before text-to-speech

**Broke:** a cleanup step removed markup from a business owner's free text before it went to
speech. In review we fed it an ordinary cancellation rule:
`Cancel <3 days ahead: a fee applies; >3 days ahead: free.` What came out was
"Cancel 3 days ahead: free." The fee was gone. It was caught before release; a caller would have
heard "free".

**Why:** the cleanup was `re.sub(r"<[^>]*>", "", text)`. To that pattern, everything between a
"less than" sign and the next "greater than" sign is a tag. It took three attempts at the pattern.
A version that wants a letter after `<` still eats `<one day ... >one day`, and short tag names
such as `a`, `s` and `b` match ordinary words: `<a day before ... >`.

**Fix:** unescape first, remove only tags from a closed list of names, and only when their
attributes look like `name="value"`. Treat any `<` or `>` that survives as text and say it as a
word. Use the words of the call's language.

```python
import html, re

naive = lambda s: re.sub(r"<[^>]*>", "", s)

NAMES = "speak|break|prosody|emphasis|p|s|a|b|i|br"
TAG = re.compile(rf'''</?(?:{NAMES})(?:\s+[\w:-]+=(?:"[^"]*"|'[^']*'))*\s*/?>''', re.I)

def for_speech(s: str) -> str:
    s = TAG.sub(" ", html.unescape(s))
    s = s.replace("<=", " at most ").replace(">=", " at least ")
    s = s.replace("<", " under ").replace(">", " over ")
    return " ".join(s.split())

rule = "Cancel <3 days ahead: a fee applies; >3 days ahead: free."
assert naive(rule) == "Cancel 3 days ahead: free."      # the fee is gone
assert "a fee applies" in for_speech(rule)
assert "a fee applies" in for_speech("<one day ahead: a fee applies; >one day ahead: free")
assert "a fee applies" in for_speech("<a day before: a fee applies; >a day before: free")
assert for_speech('Hi <break time="1s"/>there<br>now') == "Hi there now"
```

Keep the three hostile strings as tests: `<number`, `<word ... >word`, and `<a ... >`. Each one
broke a different version of the pattern.

**When not to use:** when the input is a real HTML document — use a parser. When only your own
code writes the markup, a plain strip is fine. And know the limits: a tag missing from the list, or
with unquoted attributes, is read aloud, and `->` becomes "- over". `a<b>c` still loses its
middle. I prefer being read aloud: you can hear it.
