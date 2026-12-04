# Progressive enhancement

* [What is it?](#what-is-it)
* [Why we use it](#why-we-use-it)
* [Implementation](#implementation)
* [Common concerns](#common-concerns)
  * [How many users turn JavaScript off, anyway?](#how-many-users-turn-javascript-off-anyway)
  * [OK, so how often does JavaScript fail? How can we test for that?](#ok-so-how-often-does-javascript-fail-how-can-we-test-for-that)
  * [So you're saying I can't use JavaScript?](#so-youre-saying-i-cant-use-javascript)
* [Find out more:](#find-out-more)

## What is it?

Progressive enhancement is a design and development practice that focuses on delivering the basic essentials of a website as a primary concern, then building the various layers of refinement and niceties on top of that for those clients that can receive them. In practice this means that we start with developing a logical and semantic HTML application with all the key functionality, then we can enhance this with an aesthetic layer (CSS) and behavioural layer (JavaScript) as desired.

There is a subtle but important difference in this approach vs the outdated approach of "graceful degradation" (or fault-tolerance) which it can often be confused with. Graceful degradation suggests a feature-complete "full-fat" application is designed and built, and is expected to be delivered wholesale to each client. Developers then attempt to build into the system fail safes so that when a client is unable to use the whole application, it can still get some value out of it.

## Why we use it

Progressive Enhancement fits perfectly with the [Rule of Least Power](https://en.wikipedia.org/wiki/Rule_of_least_power).

> In the web front-end stack — HTML, CSS, JS, and ARIA — if you can solve a problem with a simpler solution lower in the stack, you should. It’s less fragile, more foolproof, and just works.
>
> -- [Derek Featherstone, April 23rd 2014](https://web.archive.org/web/20220922175527/https://simplyaccessible.com/article/data-attributes/)

By keeping the Rule of Least Power in mind you can create software that's fault tolerant by design - a key consideration for writing software for the web which will be downloaded and interpreted/executed in an incomprehensibly diverse plethora of devices and environments.

Unlike graceful degradation, this fault tolerance is built in *from the start* and so is much less likely to be skipped out in the interests of hitting a deadline (or because it's less spangly than the next feature X).

Developing software using progressive enhancement also encourages Lean thinking, by aligning development priorities with end-user priorities (people are likely here for your content, not for how pretty your buttons look). This is both very useful for prioritisation of features (and refinement of the fabled MVP) but also biases you towards delivery of software that can be tested early; so you can see if your core content and functionality is working before spending too much time on making it "cutting-edge".

Progressive enhancement also encourages a lighter, more performant delivery of software, because you start with just the most basic layer of content and build from there. For someone on a slow network, or with a device which can't support the layers of sophistication you've built into your site, they'll appreciate being able to access the content and basic functionality you've provided even while the bells and whistles are downloaded/parsed/executed (or none of the above). This matters more as pages get heavier: in 2025 the median mobile home page shipped 632 KB of JavaScript, compared with 22 KB of HTML ([Web Almanac 2025: Page Weight](https://almanac.httparchive.org/en/2025/page-weight)).

Even when JavaScript does arrive, there is a gap between a page *looking* ready and actually *being* ready. Server-rendered HTML can show a search box or a button long before the JavaScript that powers it has loaded. If that control relies on JavaScript, it does nothing when the user interacts with it during that gap. If it's built on a real link or form, it works straight away.

People aren't the only consumers of our pages, either. Many automated clients read only the HTML we send. In December 2024, Vercel and MERJ found that [none of the major AI crawlers they measured executed JavaScript](https://vercel.com/blog/the-rise-of-the-ai-crawler). Content that only appears after JavaScript runs may be invisible to them, and to the discovery tools and answers built on top of them.

## Implementation

Essential content and user journeys should work without JavaScript where possible. JavaScript should then improve the experience, and a late or failed enhancement must never stop someone completing their task.

We enable progressive enhancement at every level of our products.

On the broadest level our [browser support](graded-browser-support.md) approach lets us offer Core versions of our products, in which essential user journeys and essential content work in any browser, and which are then enhanced when the browser is deemed advanced enough.

On the CSS level we build basic implementations first, using primitive CSS, and then enhance in more advanced browsers using the [cascade](https://developer.mozilla.org/en-US/docs/Web/CSS/Cascade), [specificity](https://developer.mozilla.org/en-US/docs/Web/CSS/Specificity), source order, and [feature queries](https://developer.mozilla.org/en-US/docs/Web/CSS/@supports).

With JavaScript we acknowledge that, given our [browser support chart](graded-browser-support.md#graded-browser-support-list), we must support ES5 browsers, which we do so via transpiling from ES6/Next to ES5. However we can then use [feature detection](https://developer.mozilla.org/en-US/docs/Learn/Tools_and_testing/Cross_browser_testing/Feature_detection) to offer more capabilities as the browser supports them.

## Common concerns

### How many users turn JavaScript off anyway?

Not very many, but this usually isn't the question you really need to be asking. A more useful, subtly different, question is "how many users don't have JavaScript available?" The reasons for JavaScript delivery failure are varied. In 2015, Stuart Langridge published an ["Everyone has JavaScript, right?" flowchart](https://www.kryogenix.org/code/browser/everyonehasjs.html). The web is a fast-moving environment, but the causes on the flowchart (network failures, blocking by firewalls and extensions, errors in third-party scripts, and so on) are still relevant. All users will have times when JavaScript fails, for all kinds of reasons, and mostly they're not in control of why and when it happens. The active choice to turn JavaScript off (which people still do), is fairly far down the list of reasons for not having working JavaScript.

Progressive enhancement is not just a solution for clients who have deliberately deprived themselves of JavaScript, it's also a failsafe for EVERY client which guarantees your site/application is as useful as it can be to everyone all the time.

### OK, so how often does JavaScript fail? How can we test for that?

Usually this question comes from the Extreme Programming thinking of "[You Ain't Gonna Need It](https://en.wikipedia.org/wiki/You_aren%27t_gonna_need_it)" - the desire to only implement features when they're necessary. However, as the previous section ("How many users turn JavaScript off anyway?") makes clear, JavaScript delivery failure happens to everyone, some of the time. Robustness is a core requirement for our websites and applications, not an optional feature. Stuart Langridge illustrates why you need to think in terms of [JavaScript failing for a % of _visits_, not _users_](https://www.kryogenix.org/code/browser/why-availability/).

At this stage, you may be wondering why I've not answered the question directly. How many, exactly? That's because it's hard to test for - if there's no JavaScript, there's no tracking. For this reason, not very many people have tried it. Those who do include [Yahoo! back in 2010](https://web.archive.org/web/20130622121741/https://developer.yahoo.com/blogs/ydn/many-users-JavaScript-disabled-14121.html), and [the UK Government Digital Service in 2013](https://gds.blog.gov.uk/2013/10/21/how-many-people-are-missing-out-on-javascript-enhancement/). These groups found a failure rate of about 1.1% to 1.3% of requests. Again, this is across all users and devices, of all capacities and capabilities, not just "people who turned JavaScript off", or "people using old browsers".

### So you're saying I can't use JavaScript?

No, that's a misrepresentation of the purpose of progressive enhancement. There are many situations where you will _need_ to use JavaScript to achieve certain objectives, such as live filtering of search results or an interactive data visualisation.

Before reaching for JavaScript, check whether the platform already does the job. Many patterns that used to need custom scripting are now native HTML. For example, [`<details>` and `<summary>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/details) provide a show/hide disclosure. The browser manages their state and exposes it to assistive technology. Writing your own version means reimplementing that behaviour with JavaScript and ARIA attributes like `aria-expanded`, and it breaks if the JavaScript doesn't run.

Where JavaScript is genuinely needed, build it on top of a working baseline. Use JavaScript defensively, on the assumption that there will frequently be times where it's not available. For example, an interactive chart could enhance a data table, and an autocomplete could enhance a plain search form. And since we're on the subject, [ARIA should be a progressive enhancement too](https://web.archive.org/web/20191113050038/https://developer.paciellogroup.com/blog/2018/06/short-note-on-progressive-aria/).


## Find out more

* [A List Apart: Understanding Progressive Enhancement](https://alistapart.com/article/understandingprogressiveenhancement/) October 07, 2008
* [Progressive enhancement is a team sport](https://sparkbox.com/foundry/Progressive_Enhancement_Is_A_Team_Sport)
* [Progressive enhancement is still important](https://jakearchibald.com/2013/progressive-enhancement-still-important/) July 03, 2013
* [Robustness and least power](https://adactio.com/journal/14327) September 10th, 2018
