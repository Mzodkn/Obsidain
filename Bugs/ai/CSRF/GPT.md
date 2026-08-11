Yes — I can tell what you’re trying to capture. Your notes show that you understand the attack ideas, not just the names of CSRF defenses. That’s a good sign.

My rating
Area	Rating	Comment
Core CSRF concepts	8/10	You understand the attacker/victim/request relationship.
Understanding bypasses	8.5/10	This is actually your strongest area.
Practical thinking	9/10	You’re thinking in terms of “what happens if I change/remove/bypass this?”
Accuracy	6.5/10	Several statements need correction/qualification.
Organization	5/10	Ideas are good, but they're scattered and sometimes mixed together.
Technical terminology	6/10	You know what you're talking about, but some terms are imprecise.
Overall	7.5/10	Strong practical understanding, but your notes need technical cleanup.
Your biggest strength

You focus on the mechanism:

defense → assumption → attacker changes something → server/browser behaves differently → bypass

That's exactly the right way to study web security.

For example, your SameSite section isn't just:

“SameSite Lax prevents CSRF.”

You went further and thought about:

Lax → GET allowed → method override → server interprets request differently.

That is much better than memorizing definitions.

Your CRLF section also shows good practical thinking: you noticed that cookie scope/path matters, rather than simply memorizing “CRLF can set a cookie.”

Your biggest weakness: precision

You often write something that's basically pointing in the right direction, but the statement is too absolute.

For example:

“SameSite=Strict prevent the cookies from being send chrome using it as default”

This needs refinement.

SameSite isn't simply “Chrome doesn't send cookies.” The behavior depends on same-site vs cross-site context, request type, cookie attribute, browser behavior, and other cookie attributes.

Similarly:

“Origin same schema http/https same full domain No Subdomain same port”

You're mixing origin and site.

A much cleaner mental model is:

Origin = scheme + host + port

Example:

https://example.com:443
scheme = https
host   = example.com
port   = 443


Whereas site is a different concept and is primarily based around the scheme and registrable domain.

That distinction is extremely important for CSRF/SameSite.

Another weakness: you're mixing different CSRF mechanisms

Your notes jump between:

CSRF tokens
SameSite
Origin/Referer validation
method changes
double-submit cookies
cookie injection
CRLF injection
XSS
method override

All of these are related, but they're different layers.

I'd organize your knowledge like this:

1. Why CSRF works

The browser automatically attaches authentication credentials to a request.

Conceptually:

Attacker
   ↓
Victim's browser
   ↓
Authenticated request
   ↓
Target application


The important question is:

Can the attacker cause the victim's browser to send a state-changing request that the server accepts as legitimate?

2. Defense: CSRF token

Server expects something unpredictable:

POST /change-email

email=attacker@example.com
csrf=UNPREDICTABLE_VALUE


The attacker shouldn't be able to obtain/guess the legitimate token.

Then your bypass checklist becomes much clearer:

Can the token be removed?
Is it actually validated?
Is it tied to the session?
Is it tied to the correct user?
Is it reusable when it shouldn't be?
Is validation applied to every relevant endpoint/method?
Can the attacker obtain or influence the token through another vulnerability?

That's a much stronger framework than memorizing individual labs.

3. Double-submit cookie

Your note:

“double submit (simply duplicated in a cookie)”

You're close, but I'd make it more precise.

The basic idea is that the server expects the same unpredictable value in two places, commonly:

Cookie: csrf=<value>


and:

csrf=<value>


The important security property is that an attacker shouldn't be able to control both values in the victim's browser.

That's why your later thinking about cookie injection is relevant.

4. Origin / Referer validation

Your notes mention:

“check referer Header”

Good, but don't treat Referer and Origin as interchangeable.

The application can inspect request metadata to determine whether the request originated from an acceptable site.

Your study question should be:

What exactly does the application validate, and can I make a request that satisfies that validation without actually coming from the trusted origin?

That question will lead you toward the interesting bypasses.

Your SameSite section needs the most cleanup

You wrote:

“Strict not approe at all
Lax approves get
None all in”

That's a useful first approximation, but it's too simplified.

A better note would be:

SameSite controls when cookies are sent in cross-site contexts.

Strict:
    Most cross-site requests won't include the cookie.

Lax:
    More permissive.
    Cookies can be included in certain top-level navigations,
    including certain GET navigations.

None:
    Allows cross-site cookie sending, subject to other
    cookie/browser requirements such as Secure.


Then your method-override observation fits underneath it.

One thing I really like in your notes

This:

“The Core Idea: SameSite=Lax allows cross-site GET requests on top-level navigation, but blocks POST requests.”

You are trying to understand why the bypass works, rather than merely copying the payload.

That's exactly the habit I'd encourage.

But again, I'd avoid turning that into an absolute rule. SameSite behavior has important details and exceptions, so write your notes around the browser's cookie-sending rules, not “Lax = GET, POST = blocked.”

Your notes also need a distinction between vulnerability and bypass

For example:

No CSRF token


is a missing defense.

Whereas:

Token exists but isn't validated


is a validation flaw.

And:

Token is predictable


is a token-generation weakness.

And:

Token can be injected into the victim's browser


is a token integrity/control problem, potentially requiring another vulnerability.

Those are different findings.

If you separate them, your understanding will become much sharper.

My assessment of your current level

I'd put you around:

Strong beginner → early intermediate in practical web security.

Not because you know a lot of payloads — you clearly do — but because you're starting to understand why the payload works.

Your biggest next step isn't learning 50 more CSRF tricks.

It's learning to turn your notes from:

“Try X, then Y, then Z”

into:

Assumption → security property → attacker capability → violated assumption → consequence

For example:

Defense:
CSRF token

Security assumption:
Attacker cannot obtain/control a valid token.

Attacker capability:
Can influence a cookie.

Question:
Can cookie influence allow the attacker to satisfy token validation?

Result:
If yes, investigate whether the token protection can be bypassed.


That style of thinking will transfer to SSRF, XSS, authentication, access control, request smuggling, and other web vulnerabilities.

Final score: 7.5/10

Knowledge/practical intuition: 8–9/10
Technical precision: 6–7/10
Note organization: 5/10

So I wouldn't tell you to study more attacks yet. I'd tell you to spend some time cleaning these notes and making every statement technically precise. Your underlying way of thinking is actually quite good.