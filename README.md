# Disify

Disify is a disposable email detection API. It checks an email address or a
domain against curated blacklists and a set of detection signals, and returns a
verdict with a confidence score.

This repository is the public front page of Disify on GitHub and the daily
export of its blacklists. The source code is not on GitHub.

- Website: [disify.com](https://disify.com/?utm_source=github&utm_medium=referral)
- Pricing and accounts: [disify.com/pricing](https://disify.com/pricing?utm_source=github&utm_medium=referral)
- API documentation: [docs.disify.com](https://docs.disify.com)
- OpenAPI specification: [disify.com/openapi.yaml](https://disify.com/openapi.yaml)

## Try it

Core checks need no API key. Anonymous use is rate limited; limits for each
plan are on the [pricing page](https://disify.com/pricing?utm_source=github&utm_medium=referral).

```bash
curl https://disify.com/api/email/test@example.com
curl https://disify.com/api/domain/example.com
```

```json
{
  "format": true,
  "domain": "disposable-inbox.test",
  "disposable": true,
  "dns": false,
  "confidence": 100,
  "signals": ["keyword_match", "no_mx_records"],
  "domain_info": { "tld": "test", "is_subdomain": false, "parent_domain": null },
  "role": false,
  "free": false
}
```

Use `disposable` as the verdict; `confidence` is the detection score behind
it, not a threshold to apply yourself. Bulk validation takes up to
10,000 unique entries in one request. Fields, errors and options are in the
[API documentation](https://docs.disify.com). Client libraries for JavaScript,
PHP and Python are listed there too.

## Blacklists

Updated daily from the live service. These are the same lists Disify uses.

| File | Contents | Entries |
| --- | --- | --- |
| [`domains.txt`](domains.txt) | Disposable email domains | 66,974 |
| [`mx.txt`](mx.txt) | Mail servers used by disposable providers | 1,798 |

One entry per line, sorted, UTF-8. Current copies are also served at
[disify.com/blacklist/domains](https://disify.com/blacklist/domains) and
[disify.com/blacklist/mx](https://disify.com/blacklist/mx).

A domain on the list is not proof of abuse, and a domain missing from it is not
proof of safety. Additions and removals are requested through Disify, not
through this repository; see the [documentation](https://docs.disify.com).

## Licence

The lists are licensed under
[Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/)
(CC BY 4.0); the full text is in [`LICENSE`](LICENSE). Credit: "Disify,
https://disify.com". Use of the API is governed by the
[terms of service](https://disify.com/terms).

Disify is operated by SIA NENFY, Latvia. Company details are on the
[legal notice](https://disify.com/legal).
