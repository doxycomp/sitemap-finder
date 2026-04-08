# [Abro's Sitemap Finder](https://github.com/Abromeit/sitemap-finder)

A battle-tested bash script to find XML sitemaps on a website.

## The Problem

You know the drill. You're doing an audit, and the first thing you check is `robots.txt` for the sitemap location. Most of the time, it's right there. But sometimes... it's not.

So you start guessing. `sitemap.xml`, `sitemap_index.xml`, `sitemap-1.xml`... you poke around for a few minutes and maybe you find it. This script does that guesswork for you. If it comes up empty, you can be confident that further black-box testing is pointless. It's time to pick up the phone and call the client.

## The Solution

It's a simple, two-stage process:

1. **The Civilized Method**: It first checks `/robots.txt` for a `Sitemap:` entry. For each URL found there it immediately verifies reachability via a HEAD request. If a URL is valid (2xx + XML/GZIP/plain content type), it is reported as found. If the entry exists but the URL is unreachable, the script continues to stage 2 rather than silently trusting a stale `robots.txt`.
2. **The Brute-Force Method**: If `robots.txt` has no `Sitemap:` entry, or all listed sitemaps are unreachable _(or `-f` / `QUIT_ON_FIRST_RESULT=0` is set)_, the script methodically tests a list of ~1,700 potential sitemap URLs based on paths i've seen in the wild over the years.

The script checks each candidate URL via HEAD requests, until it receives a `2xx` status code and a content type that looks like XML, GZIP, or plain text. (Since Google allows sitemaps in `.txt` format, we check for that too.)

## Usage

1. Make it executable:

   ```bash
   chmod +x sitemap-finder.sh
   ```

2. Run it against a website:

   ```bash
   ./sitemap-finder.sh 'https://www.example.com/'
   ```

   FQDNs without a scheme are accepted too — `https://` is prepended automatically:

   ```bash
   ./sitemap-finder.sh 'www.example.com'
   ```

   Pass multiple domains to scan them sequentially in one run:

   ```bash
   ./sitemap-finder.sh 'example.com' 'example.org' 'https://www.example.net/'
   ```

   Use `-f` to run a **full scan** per domain (do not stop after the first valid sitemap found):

   ```bash
   ./sitemap-finder.sh -f 'https://www.example.com/'
   ```

### Example Output

```
===============================================
= sitemap finder started for:                 =
=                                             =
= https://www.example.com                     =
=                                             =
= 2025-07-28 20:11:26h ========================


- checking robots.txt...
- no hint in robots.txt

- starting try & error run...
- testing *.xml...
- Found URL with code 200 and type application/xml: https://www.example.com/en/googlesitemap.xml
- testing *.xml.gz...
- testing *.txt...


= 2025-07-28 20:14:14h ========================
=                                             =
= done.                                       =
=                                             =
= script runtime:       217sec. ~= 3.61min.   =
= sum of http-requests: 1684                  =
= avg. requests / sec:  7.76                  =
===============================================
```

Real-life example:

![Screenshot of the Sitemap Finder in action, where it found 6 very deep xml sitemap URLs on a big ecommerce site, despite A) having no hint in the robots.txt and B) the sitemaps being only available as dot-gz (gzip) files](docs/screenshot.png)

## Configuration

The recommended way to change the scan mode is the `-f` command-line flag (see [Usage](#usage)).
You can also tweak the script's behavior by editing the file directly.

- `QUIT_ON_FIRST_RESULT`: By default, this is `"1"`, so the script stops as soon as it finds the first valid, reachable sitemap. Set it to `"0"` (or pass `-f` on the command line) if you want to keep searching for all sitemaps even after the first hit. Note: a sitemap entry in `robots.txt` only counts as a hit when the URL is actually reachable.

### Dependencies

You probably already have these, but the Sitemap Finder needs:

- `bash`
- `curl`
- `tput` (for the fancy colors)
- `bc` (for the math at the end)
- `perl` (for that one little regex)

## Q&A

**Q: Why is the script not faster?**

**A:** The Sitemap Finder is already running at a speed that's better than "nice citizen mode" – without turning the scan into a real stress test for the target server. That's because every request goes to the same host, and hammering it with more parallel requests would be, well, not cool (some requests might not get answered correctly by the remote server any more or worse).

So, this is the sweet spot: We're as fast as possible without causing too much trouble on well configured servers. After all its just a couple of sequential requests. Not 100s of thousands as in a DOS attack. If the remote machine cannot deal with that, it cannot deal with internet traffic.

And you – just check your mails or go for a coffee, the script will finish in a few minutes.

## Copyright

Copyright (c) 2025 Daniel Abromeit (https://daniel-abromeit.de/)

Released under the MIT License. [See LICENSE for details.](LICENSE)
