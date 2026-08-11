Good raw material here — you clearly worked through the PortSwigger CSRF material hands-on (the CRLF/cookie injection trick especially shows real understanding, not just copy-paste). But as _notes_, they need work. Here's the honest breakdown.

## What's strong

- **The CRLF-into-Set-Cookie attack** (injecting via the search param to plant `csrfKey`) is the most advanced technique here and you got the core insight right: you need a _second_ vulnerability (header injection) to make classic CSRF-token defenses fail. That's the right mental model — most people memorize "no CSRF token = vulnerable" and never learn how to defeat systems that _do_ have tokens.
- You correctly identified the **`Path=/` gotcha** on the injected cookie — a detail most people skip and then get confused when their exploit only half-works.
- The **SameSite=Lax bypass via `_method=POST` override** is a genuinely advanced technique (Symfony-style method spoofing) and you explained the mechanism correctly: browser sees GET (allowed under Lax), server reinterprets it as POST.

## Where it's weak

**1. No structure.** This reads like a stream-of-consciousness brain dump, not notes you could review in six months. Right now "Common flaws," "Bypasses," and "Defenses" are interleaved instead of separated. A reader (including future-you) can't tell where one technique ends and the next begins.

**2. Fragment sentences that only make sense while you're mid-thought.** E.g. "Use another user token / non-session cookie Token / 2 seperate tokens" — this is describing the double-submit-cookie pattern, but written as three disconnected fragments instead of one explained idea.

**3. The double-submit explanation is actually backwards/incomplete.** You wrote "double submit (simply duplicated in a cookie)" — but the _point_ of double-submit is that the attacker **can't read or set** the victim's cookie cross-origin (no XSS), so they can't make the `csrfKey` cookie value match the `csrf` request param. Your notes don't state _why_ it's secure, only that it exists. Same gap appears right before it when you list `csrfKey` vs `csrf` as if just noting syntax rather than the defense logic.

**4. Origin vs Site vs SameSite section is good bones, badly labeled.** You correctly separated "origin" (scheme+domain+port) from "site" (scheme+domain, no port) — but you never wrote the payoff: _this distinction is why SameSite cookies use "site" not "origin," so subdomains can still send cookies to each other._ You have the facts but not the "so what."

**5. Formatting artifacts.** The `height=”0”` uses curly quotes (probably from Notion/Word autocorrect) — copy-paste that into a real payload and it'll silently fail. Small thing, but it'll bite you.

**6. Missing entirely:**

- JSON-body CSRF and why `Content-Type` checks are a common (bypassable) defense — you _mention_ "check content type" as a defense but never note the classic bypass (submitting as `text/plain` form-encoded that servers still parse as JSON).
- Referer-based defenses — you list it as both a defense and something to bypass but never wrote the bypass (stripping the Referer header via `Referrer-Policy` meta tag, or using a URL where your attack domain naturally becomes part of the referer path).
- Impact/severity — no notes on what CSRF actually _lets you do_ (account takeover via email/password change, which you have examples of, but you never state that as the "why it matters" framing).

## Rating: 6/10

Technical substance is genuinely above beginner level — the CRLF cookie injection and the Lax bypass are not things script-kiddies know. But as a study artifact it's a 4/10: too unstructured to be useful for review or for writing up a report later. The gap between "I understand this" and "I wrote it down so I'll still understand it in a month" is the thing to close.

**One concrete suggestion**: rewrite each technique as _Mechanism → Precondition → Payload → Defense it beats → Defense that stops it_. That template alone would fix 80% of the clarity problems without you needing to learn anything new.