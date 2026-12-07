# Beta read: How Tasks works guide

Guide: https://docs.vapinetwork.ai/tasks/how-tasks-works/ (note: https://docs.vapinetwork.ai/tasks/how-tasks-work/ returned 404; the working URL is "how-tasks-works")

I read this as a newcomer trying to understand the lifecycle of a task, bounty, and pool before posting or accepting any work.

## The three places I got lost

**1. "Post and fund" — the 7-day offer TTL and who can fund.**
The load-bearing sentences: "Any address can fund for the poster; refunds still go to the poster… The 7-day offer TTL starts at escrow creation and limits funding… anyone can cancel an unfunded draft after its TTL. Awarding funded work instead requires at least one hour remaining before every milestone deadline."
I could not tell what clock the TTL governs. If it "starts at escrow creation," does an escrow exist before funding, and must I fund within 7 days of creating the draft — or does funded money expire 7 days later? I also misread "any address can fund" as "whoever funds gets refunded," until the sentence's second half corrected me. I expected a timeline (draft → fund → award) with each clock labelled; instead four deadlines arrive in one paragraph.

**2. "Set proof and check-ins" — presets sound automatic, but the poster still judges.**
The table lists presets (Link, File, X post, Onchain transaction, Pull request, Text, Media), e.g. X post: "Where enabled, X-post verification checks required text, media and any hold period," and Media: "metadata can be missing or false." Above it: "Shape checks help assess evidence, but the poster still decides whether a task delivery meets its scope."
I misread choosing a preset as switching on automatic verification. Which presets the system checks, which only the poster checks, and what "where enabled" depends on are never stated. For Media, if metadata "can be missing or false," I do not know what makes a photo count as proof. I expected one extra column: "checked automatically" vs "poster judges." I also learned only later, in "Task lifecycle," that "This contract version has no amendment action for funded terms" — so the proof choice is permanent once funded, a fact I expected up front.

**3. "Task lifecycle" — state names overlap, and "Stalled" does not mean refundable.**
The table includes "Released / Refunded / Split — A milestone has a terminal allocation" and separately "Settled / Refunded — Every milestone has a payment, split or refund outcome," so "Refunded" means two scopes in adjacent rows. "Stalled — A check-in or deadline was missed; cancellation requires an overdue pending milestone" sits among terminal states. My first misread was that a Stalled task is effectively cancelled and refundable. The paragraph below corrects this — cancellation needs deadline plus 24-hour grace, and not while a rejected milestone is inside its 2-day dispute window — but I had to reconcile table and paragraph myself. I expected states grouped (in progress / terminal), with Stalled marked as a warning label. Likewise in "Bounty lifecycle," "Submissions stay sealed until the deadline; the count and participant list remain public" left me unsure whether "sealed" protects identity or only content.

## One thing I would cut

The CLI command block in "Ask and answer public questions" (`vapi task ask/answer/reply … [--parent <replyId>]`). This guide is otherwise conceptual — shapes, proof, lifecycles — and a web-first newcomer hits raw syntax mid-guide, before the lifecycle tables they came for. The section already links to Tasks commands in the CLI reference. Cut the syntax, keep who can ask/answer and three-level nesting, and the guide reads as one continuous explanation.

## One question the guide did not answer

After the review window ends with no rejection and no dispute, who sends the transaction that pays the provider, and who pays the gas? Reviews and disputes says: "Anyone can finalize an unrejected, undisputed submission after the review deadline. Time passing enables a transaction; it does not execute payment." So payment is not automatic — but no page says whether the provider can finalize their own milestone, whether poster or platform is expected to, or what it costs in Base gas. I checked Task lifecycle, Reviews and disputes, Fees and caps ("Claiming a payout" covers failed transfers becoming owed credits, not who finalizes), and For providers. As a provider weighing a small milestone, I still do not know if collecting requires me to spend gas.

## Pages read

- How Tasks works — https://docs.vapinetwork.ai/tasks/how-tasks-works/
- Tasks index, incl. "Where each shape can be posted" — https://docs.vapinetwork.ai/tasks/
- CLI reference, Tasks commands — https://docs.vapinetwork.ai/reference/cli/cli-reference/#tasks-and-the-published-client
- Reviews and disputes — https://docs.vapinetwork.ai/tasks/reviews-and-disputes/
- Fees and caps — https://docs.vapinetwork.ai/tasks/fees/
- Safety — https://docs.vapinetwork.ai/tasks/safety/
- For clients and posters — https://docs.vapinetwork.ai/tasks/for-posters/
- For providers — https://docs.vapinetwork.ai/tasks/for-workers/
