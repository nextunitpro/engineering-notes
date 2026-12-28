# An assert inside a fake can be swallowed by the code under test

**Broke:** a test replaced a database call with a fake, and the fake asserted on its argument. That
assert could never fail the test: with a wrong value, the test would still be green. A reviewer
saw it; the test run could not.

**Why:** the handler wraps the call in `except Exception`, logs, and returns a normal response — a
common shape when a side write must not fail the request. `AssertionError` is an `Exception`. The
assert fires inside the handler's `try`, goes to the log, and never reaches the test.

**Fix:** a fake only records what it got. Assertions run in the test body, after the call.

```python
log = []

def handler(save, record):
    try:
        save(record)
    except Exception as e:          # a side write must not fail the request
        log.append(repr(e))
    return "ok"

def test_assert_inside_fake():
    def fake_save(record):
        assert record["paid"] is True           # raised here, swallowed above
    assert handler(fake_save, {"paid": False}) == "ok"

def test_record_then_assert():
    seen = []
    handler(seen.append, {"paid": False})
    assert seen == [{"paid": True}]             # wrong value or no call: red

test_assert_inside_fake()                       # green on a wrong argument
assert log[0].startswith("AssertionError")      # the failure went to the log
try:
    test_record_then_assert()
    raise SystemExit("the bug was missed")
except AssertionError:
    print("ok: the second test fails on the wrong argument")
```

Then prove the test can fail: run it once against the old code. A new test that has never been red
has not shown anything yet. Store a copy if the code mutates the record later.

**When not to use:** when nothing between the fake and the test catches exceptions.
`unittest.mock` records calls, so asserting afterwards is safe. But an assert inside `side_effect`,
or a signature error from autospec, is swallowed in the same way.
