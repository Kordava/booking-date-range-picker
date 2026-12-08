# Booking Date Range

A booking coordinator can choose up to three days and export synthetic bookings. Selecting March 5 then March 3, 2026 exports the same rows as typing March 3 through March 5.

[Run and verify the demo](#run-and-verify-the-demo)

## Run and verify the demo

Verified in Google Chrome 158.0.8127.107 on Linux. Browser tests use CPython 3.12.3.

Open `index.html` in Chrome. The heading indicates the page is ready. Close its tab to stop. For the automated demo, start in the checkout root in Bash.

```bash
PROJECT="$(pwd)"
cd "$(mktemp -d)"
```

```bash
python3.12 "$PROJECT/tests/test_browser.py"
```

## Engineering decision

Use one validation rule for both calendar clicks and typed dates. Dates are compared by ISO order and checked by elapsed UTC days. Only a valid candidate replaces the selected range.

Select day 5 and then day 3. Show booking export displays Oak on March 3 and Ash on March 5.

See the [implementation](index.html) and the [regression tests](tests/test_browser.py).

## Run the tests

Run the full browser suite from the same temporary directory.

```bash
python3.12 -m unittest discover -s "$PROJECT/tests" -v
```
