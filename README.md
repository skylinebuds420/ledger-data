# ledger-data

Encrypted data feeds for Matt's ledger apps (TCG Tracker and Reseller HQ).

Every *.json file here is an AES-256-GCM encrypted envelope
({"v":1,"alg":"AES-256-GCM","iv":...,"ct":...}). The plaintext feeds
contain personal data (buyer names and shipping addresses) and are NEVER
stored in this repo in readable form. The apps hold the decryption key
natively and decrypt after fetching. Managed by Muse's ledger pipeline
(~/workspace/ledger-data-pipeline).
