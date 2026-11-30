# Stream observations

Measurements of whether live television streams that broadcasters publish
on the internet themselves answer when requested from different
countries. This repository holds data only.

## What is included, and what is not

- Only streams that a broadcaster or a public body publishes itself, from
  its own hosts or its own delivery service.
- Nothing that needs a sign-in, a subscription or rights-management keys.
  A stream found to need any of these is taken out.
- No copies of a channel carried by anyone other than its broadcaster.
- No names, no hosts and no addresses. Nothing here says where a stream
  is, and nothing here can be played. Each record is filed under a key
  computed from the stream's address, so someone who already has an
  address can look it up.

## The files

| File | What it is |
|---|---|
| `v1/manifest.json` | What this snapshot covers |
| `v1/streams.jsonl` | One line for each stream, sorted by key |
| `v1/schema/` | JSON Schemas (draft 2020-12) for exactly this snapshot |
| `v1/key-vectors.json` | Test cases for computing keys |

## Reading a record

An example, not a real record:

```
{"key":"20255c717ed6ad6dc03e2bfd3c713753cb2828deed688760e5774b56aeaba8d5","key_scheme":1,"reach":{"v":1,"period":"2026-11-16","verdict":"restricted","countries":{"KE":{"state":"refused"},"UY":{"state":"ok"}}}}
```

- `key` and `key_scheme`: see "Stream keys".
- `reach` says whether the stream answered from each country.
- `period` is the Monday (UTC) that begins the last week this snapshot
  covers. A snapshot summarises requests made during that week and the
  three weeks before it. No finer time is published.
- `countries` uses ISO 3166-1 two-letter codes. Every record lists the
  same countries, those named in the manifest.

| `state` | Meaning |
|---|---|
| `ok` | The stream's playlist and a piece of its picture or sound were served |
| `refused` | The server answered with a refusal |
| `failed` | No usable answer: not found, no connection, an error, a stream that had stopped, or something that is not a stream |
| `unknown` | Not established for this country in this period |

| `verdict` | Meaning, counting only countries that are not `unknown` |
|---|---|
| `open` | `ok` from every country |
| `restricted` | `ok` from at least one country and `refused` from at least one |
| `unavailable` | `ok` from none |
| `unclear` | Anything else, or fewer than two countries known |

Two cautions.

- `refused` means refused to our request from that country. Services
  refuse requests for reasons other than place, such as the kind of
  network or program a request comes from. It does not show that a viewer
  at home in that country is refused.
- A country here is the country in which the requesting network is
  registered. A service may place the same network somewhere else.

## How often it changes

From time to time: at most once a week, at no fixed hour, and not every
week. A week without an update means nothing.

## Stream keys

Each record is filed under a key computed from the stream's address. To
find a stream, compute the key of its address and look for it in
`v1/streams.jsonl`.

Take the address as text and apply these steps in order. Where a step
says "no key", the address is outside this data.

1. Remove every tab, carriage return and line feed. Then remove spaces
   from both ends. If the text is not well-formed Unicode, or is longer
   than 2,048 bytes as UTF-8: no key.
2. If there is a `#`, remove it and everything after it.
3. The **scheme** is the text before the first `://`. If there is no
   `://`: no key. Put its letters in lower case. It must be `http` or
   `https`; otherwise, no key.
4. The **authority** is the text after that `://`, up to the first `/` or
   `?`, or to the end.
   - If it contains `@`: no key.
   - If it contains `:`, the **port** is the text after the last `:` and
     the **host** is the text before it. Otherwise the host is the whole
     authority and there is no port.
   - If the port is empty, there is no port. Otherwise it must be digits
     only (if not: no key). Remove leading zeros. If nothing is left, or
     the number is above 65535: no key. Drop the port if it is 80 with
     `http`, or 443 with `https`.
   - Put the letters A to Z of the host in lower case. The host must be at
     most 253 characters long and made of two or more labels joined by
     single dots, each label 1 to 63 characters from `a`-`z`, `0`-`9`,
     `-` and `_`. Otherwise, no key. (An internationalised name must be in
     its `xn--` form first.)
   - If the host's last label is all digits, or begins with `0x`, the
     host is an IP address: no key.
5. What remains is the **path**, up to the first `?`, and the **query**,
   after it. A `?` followed by nothing is an empty query and is kept.
6. In the path and in the query separately, working on the UTF-8 bytes:
   - `%` followed by two hexadecimal digits: if it stands for a letter, a
     digit, `-`, `.`, `_` or `~`, replace it with that character;
     otherwise keep it, with the two digits in upper case.
   - Any other `%`: no key.
   - Any byte from 0x00 to 0x20, any byte from 0x7F up, and any of
     `"` `<` `>` `\` `^` `` ` `` `{` `|` `}`: replace it with `%` and its
     two upper-case hexadecimal digits.
   - Leave every other character as it is.
7. Remove dot segments from the path, as in RFC 3986 section 5.2.4.
8. If the path is empty, it becomes `/`.
9. The canonical address is: the scheme, `://`, the host, then `:` and the
   port if one remains, then the path, then `?` and the query if there
   was a `?`.

The key is the SHA-256 of the UTF-8 bytes of the four characters `iptv`
followed immediately by the canonical address, written as 64 lower-case
hexadecimal digits. This is key scheme 1.

```
printf 'iptv%s' 'https://live.example.org/channel/master.m3u8' | sha256sum
20255c717ed6ad6dc03e2bfd3c713753cb2828deed688760e5774b56aeaba8d5
```

Upper and lower case in the path and query, the order of query
parameters, a trailing slash and doubled slashes are all significant: two
addresses that differ in any of these have different keys. If you do not
find an address, try the other spellings you know it by.

Some playlists write player options after an address: a `|`, then
`Name=value` pairs joined by `&`. Those options are not part of the
address. Remove them, with the `|`, before step 1. The nine steps
themselves never remove a `|` (step 6 escapes it), and the test cases in
`v1/key-vectors.json` apply the nine steps to the text exactly as given.

Examples, all on reserved example names; `v1/key-vectors.json` has more:

| Address | Canonical address | Key |
|---|---|---|
| `https://live.example.org/channel/master.m3u8` | the same | `20255c717ed6ad6dc03e2bfd3c713753cb2828deed688760e5774b56aeaba8d5` |
| `HTTPS://Live.Example.ORG:443/channel/./master.m3u8#x` | `https://live.example.org/channel/master.m3u8` | the same key |
| `http://LIVE.EXAMPLE.ORG:00080` | `http://live.example.org/` | `184cfb69cb07729994199dbb225c1ce26747d2c03952977e7e8c2b4039c726ec` |
| `https://live.example.org:8443/a` | the same | `c13f9f72622af7c4a0efe1dec6e321464e6b20ac456c1afc880587ee87efaa82` |
| `https://live.example.org:/a` | `https://live.example.org/a` | `719be492e05e7b82d9c5c01c8e8860369d3e4b1b6c09708f83cfa929f54f9821` |
| `https://live.example.org/a/b/c/../../d?x=1#frag` | `https://live.example.org/a/d?x=1` | `58b9c5e22ca34b32d85d7cdf8606e3e3a8fac6ccf9dc6820fa018753ddac9d3e` |
| `https://live.example.org/%7Echannel/%6d%61ster.m3u8` | `https://live.example.org/~channel/master.m3u8` | `55a388f3e4f627acc3cf65534febdea1acd0d2b8340a3b920ab9362aa02fd580` |
| `https://live.example.org/a%2fb/c%3a` | `https://live.example.org/a%2Fb/c%3A` | `30732083fab148e7b057f5a675ae54717ce58e46cf0c583c116600af75a55013` |
| `https://live.example.org/café/master.m3u8` | `https://live.example.org/caf%C3%A9/master.m3u8` | `1b399fd6c93f8f967b17e984875af25c5a603c55bd8c62e811d8ab0845a68245` |
| `https://live.example.org/a?b=2&a=1&a=1` | the same | `0101f459271bc2d52df6ee6d5719f0919c305ee45ae60491bda0f8bc7ab168b0` |
| `https://live.example.org/a?a=1&a=1&b=2` | the same | `5425644691225331e85d284881d6d5ae22dcc052f5d0d467ef86602231f3e2cd` |
| `https://live.example.org/a?` | the same | `efa06103cfc8bc300f6bb95b6ced1cf887b08fa79751a9d3cc97a62ba80a06b2` |
| `https://live.example.org/a/` | the same | `11b101ecb3cc156fd308fdfd3f0cb1567ea95429b1684ff5bdb77113d3e7fcd8` |
| `https://live.example.org//a//b/` | the same | `5a09dfe6571126d58b89fadac7d92f29b1a03630ec260344fcae33f5427ccdde` |
| `https://live.example.org/Channel/Master.M3U8` | the same | `c96dd9e4b811cad01abe532032ef2382e01763231ad162599e56fd5109997148` |
| `http://live.example.org/a` | the same | `75881b6961ab4a3187135eff1e9bd2b943bbbaf600f7e1cd4da1a1a4453ec866` |
| `https://live.example.org/a b/c` | `https://live.example.org/a%20b/c` | `6f8189aa75e259b89f533a30f241c02eba098ab1b74cfd8d0ba1ddf866ebf0f2` |
| `https://live.example.org` | `https://live.example.org/` | `53875f67c7dba3ccbe864b7becb4a10b937a1d6b9b88038ab2a21fc6f4b01402` |
| `rtmp://live.example.org/app/stream` | no key (scheme) | |
| `https://user:pw@live.example.org/a` | no key (`@`) | |
| `https://192.0.2.7/a.m3u8`, `https://[2001:db8::1]/a.m3u8`, `https://0x7f.1/a` | no key (IP address) | |
| `https://live.example.org:0/a`, `https://live.example.org:65536/a` | no key (port) | |
| `https://live.example.org/100%/a` | no key (stray `%`) | |
| `https://live.example.org./a`, `https://localhost/a` | no key (host) | |

## Versions

The format is `stream-observations`, version 1.0. A record is a key and
named sections; today there is one section, `reach`. Later versions may
add sections, fields, countries and values. A reader should: stop if the
major part of `format_version` is newer than it knows; ignore members and
fields it does not know; skip a section whose `v` is newer than it knows;
treat a state or verdict it does not know as `unknown`. The schemas
describe exactly the snapshot they came with.

## Corrections and removal

This project has no contact address. A stream that stops being
published, or that starts to need a sign-in, a subscription or
rights-management keys, leaves this data by itself.

## Licence

This data is dedicated to the public domain under CC0 1.0. See `LICENSE`.
