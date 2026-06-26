# plainly: before & after

Five worked pairs showing what plainly does. Each one starts with a realistic technical answer Claude Code might give, then the plain-English version plainly would produce. The facts never change; only the words do.

Every "after" ends with the same offer, **"Want the deeper version?"**, so you can always climb back to full technical detail.

---

## 1. Re-explaining the last answer

**Before**

> I refactored the auth middleware to use a JWT refresh-token rotation strategy with a Redis-backed denylist. Access tokens now expire after 15 minutes, and each refresh issues a new token pair while invalidating the prior refresh token.

**After**

> Logins are now safer, and you don't need to do anything.
>
> When someone signs in, the app gives them a temporary pass instead of a permanent one. That pass quietly renews itself in the background, so the person never gets logged out mid-task. Each time it renews, the old pass is thrown away and a fresh one takes its place.
>
> We also keep an instant "this pass is cancelled" list. So if an account is ever compromised, we can shut off access right away instead of waiting for the pass to run out on its own.
>
> What this means for you: account security got noticeably stronger, with no change to how your users sign in. The one thing worth knowing is that a stolen login now stops working almost immediately, which is the whole point.
>
> Want the deeper version?

*Why it works: leads with the bottom line, swaps every term ("JWT," "refresh-token rotation," "denylist") for plain words, ends with the decision that's now yours.*

---

## 2. Explaining an error message

**Before**

> ```
> Access to fetch at 'https://api.payments.example.com/charge' from origin
> 'https://app.example.com' has been blocked by CORS policy: No
> 'Access-Control-Allow-Origin' header is present on the requested resource.
> ```

**After**

> Your app tried to talk to the payments service, and the payments service refused to answer.
>
> Think of it like a phone call where the other side only accepts calls from numbers on an approved list. Your app's web address isn't on the payments service's approved list yet, so the call gets dropped before anything happens. (Where this breaks down: it's not really about phone numbers, it's about web addresses, but the "approved list" idea is exactly right.)
>
> Why it matters: until this is fixed, payments from your app won't go through at all.
>
> What to do next: this is a quick configuration change on the payments service, not a rebuild. Tell your engineer: "Our app's address needs to be added to the allowed origins on the payments API." That's the exact phrase they'll need.
>
> Want the deeper version?

*Why it works: names the thing in one line, frames it as what-it-is / why-it-matters / what-next, and hands you the exact words to say back to an engineer.*

---

## 3. Translating a performance metric

**Before**

> After the deploy, p95 latency on the checkout endpoint jumped from 120ms to 800ms. p50 is unchanged at 90ms.

**After**

> Checkout got slower for a slice of your customers after the latest update, and it's worth looking at.
>
> For a typical customer, nothing changed; checkout still feels instant. But for the slowest 1 in 20 customers, the wait went from barely noticeable to almost a full second of staring at a loading spinner. On a checkout page, that's exactly where people get nervous and abandon their cart.
>
> Roughly speaking: a typical checkout is just as fast as before, but the slowest 1 in 20 customers now wait close to a full second instead of a fraction of one.
>
> What this means for you: this is a real regression worth flagging, not background noise. The decision that's yours: ask your engineer whether the latest update caused it and whether it can be rolled back or fixed before it costs you sales.
>
> Want the deeper version?

*Why it works: turns "p95" and "800ms" into a real customer experience and a money consequence, hedges with "roughly," and keeps the load-bearing nuance (the typical checkout is unchanged, only the slow tail degraded).*

---

## 4. An analogy done right

**Before**

> I added a database index on the `orders.customer_id` column. Without it, the query was doing a full table scan; now it's an index seek, which is why the report loads faster.

**After**

> Your orders report loads much faster now, and here's the one change that did it.
>
> Your orders are stored in one giant list. Before, every time the report asked "show me this customer's orders," the system had to read the entire list start to finish to find them. It was like flipping through every page of a phone book to find one name. I added an alphabetical tab system (called an index) so it can jump straight to the right spot instead.
>
> Where the comparison breaks down: a real index is rebuilt automatically as orders come and go, so it never goes out of date the way a paper phone book would.
>
> What this means for you: the report is faster now and stays fast as you add more orders, which is the part that matters as you grow. There's a tiny cost, saving each new order takes a hair longer, but it's not something you'll ever notice.
>
> Want the deeper version?

*Why it works: one familiar analogy (the phone book), an honest "where it breaks down" note, the literal explanation alongside it, and the real trade-off kept intact.*

---

## 5. Keeping the nuance, no baby-talk

**Before**

> The new endpoints are encrypted in transit with TLS 1.3, but the data is still stored unencrypted at rest. We should add encryption at rest before we handle real customer records.

**After**

> Customer data is protected while it's moving, but not yet while it's sitting in storage, and that gap is worth closing before you go live with real records.
>
> When information travels between your app and the server, it's scrambled so no one can read it along the way (this part is solid and up to date). But once it lands in your database, it's currently stored in plain, readable form. So anyone who got direct access to that storage could read it straight off.
>
> Why it matters: "in transit" and "at rest" are two separate locks, and right now only one of them is on. For test data that's fine. For real customer records, it's a genuine risk and, in many places, a legal one.
>
> The decision that's yours: hold off on putting real customer data in until storage is locked down too. Ask your engineer to "add encryption at rest" before launch.
>
> Want the deeper version?

**Counter-example, what NOT to do:**

> Okay so basically your data has a little force-field when it travels, yay! But when it goes to sleep in the database it takes its force-field off, oops! We should give it a cozy blanket before real customers come. Don't worry, it's an easy fix!

*That version is condescending, drops the load-bearing distinction between "in transit" and "at rest," and hand-waves a real security and legal risk. plainly strips the jargon while keeping the rigor, the exact terms you'll need to repeat, and the seriousness intact.*
