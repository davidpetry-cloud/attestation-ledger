# Security

`attestation-ledger` exists so that what people receive is exactly what was attested, which makes its own integrity matter. It has zero runtime dependencies and no network code, so there is very little to attack, but I'd still like to hear if you find a way.

Fixes go into the latest published version on npm.

## Reporting a vulnerability

Spotted something that looks off? Thank you. I'd much rather hear about it quietly first than watch the whole neighbourhood find out.

Please use GitHub's private vulnerability reporting: **[report it here](https://github.com/davidpetry-cloud/attestation-ledger/security/advisories/new)**. Only I (and GitHub) can see what you send. No email address, no public issue, no fuss.

A good report says what you found, where you found it, and how to make it happen again. Screenshots and rough notes are welcome; it doesn't need to be polished.

### What's in scope

This repository and the `attestation-ledger` package on npm.

Other people's sites, and the services this project runs on (GitHub, Netlify, Cloudflare, npm and the like), are out of scope here; please report those to their owners.

### What to expect

Reports are welcome, and I'll credit you in the fix if you'd like (or keep you anonymous if you'd rather). Mistakes in the content itself, such as a wrong fact or a typo, aren't security problems: an ordinary issue is the right place for those.
