# OpenPay BD

Payment ledger • পেমেন্ট খাতা. Local single-user edition, MIT.

Open index.html directly or run `python3 -m http.server 8100 --bind 127.0.0.1` in this directory. Open the printed address. For Docker run `docker build -t openpay-bd .` then `docker run --rm -p 127.0.0.1:8080:80 openpay-bd` and visit http://localhost:8080.

Use a dedicated browser profile and origin. Records live in localStorage, unencrypted. Clearing browser data removes them. Export JSON regularly. Never commit exports or enter credentials. No server sync, provider API, automated actions or authentication.

Compare each reference and amount against your provider statement before marking matched. This ledger cannot confirm or move funds.

## Smoke test
Add an entry, change its status, reload and check persistence. Search for its reference, export and inspect JSON, then delete the test entry.
