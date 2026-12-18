# Who Moved My Cheese?

**Spencer Johnson, M.D. · G. P. Putnam’s Sons, 1998**

Reading note and discussion · December 15, 2026 · The [canon decision and review](#canon-decision-and-review) records the scope of the subsequent approval. Earlier discussion statuses are preserved as history.

[Full conversation transcript](corpus/2026-12-15-who-moved-my-cheese-conversation.md) · Read the questions, replies and revisions that led to the principle.

## Synopsis

At a reunion, a group of former classmates discuss how much their lives have changed. One of them tells a story about two mice, Sniff and Scurry, and two tiny people, Hem and Haw, who live in a maze. All four discover a large supply of cheese at the same station. For Hem and Haw, the cheese represents what people count on for happiness and security, such as a career, a relationship, or a familiar way of life.

The day the cheese runs out, only Hem and Haw are surprised. Sniff and Scurry have watched the supply dwindle and immediately set off to find more. Hem and Haw keep returning to the empty station. They worked hard to find that cheese. Surely someone owes it to them to put it back.

Eventually, Haw realizes that staying put feels safe even as he grows weaker from hunger. Still afraid, he ventures into the maze. He finds a few scraps, begins to enjoy exploring again, and writes what he learns on the walls in case Hem follows.

Haw finally catches up with the mice at a new station full of cheese. This time, he keeps his running shoes handy and checks the supply each day. When he hears movement nearby, he hopes it is Hem. Johnson leaves that question open.

## Takeaway

Haw begins to feel better long before he finds the new supply. Once he starts exploring, he can test his fears against what he actually finds. Johnson encourages readers to notice small changes early and to start exploring while they still have choices.

## Sources

- [Penguin Random House, publisher’s description and edition details](https://www.penguinrandomhouse.com/books/291680/who-moved-my-cheese-by-spencer-johnson/)
- [SuperSummary, plot and framing story](https://www.supersummary.com/who-moved-my-cheese/summary/)
- [Runn, closing scene and classmates’ discussion](https://www.runn.io/blog/who-moved-my-cheese-summary)

## Has AI moved the architect’s cheese?

**December 15, 2026 · Discussion only.** Richard asked what the cheese represents in enterprise architecture and how AI has moved it. He proposed that Hem and Haw now have more power while Sniff and Scurry are more likely to run in the wrong direction. The interpretation below explores that proposition. It remains open to challenge.

### Whose cheese?

For a customer waiting on a shipment, the prize is a delivery they can plan around. For the enterprise, it is the ability to make and keep that promise at a sustainable cost. For an architect, the question is where their expertise gives the enterprise an advantage in doing so.

Suppose a service manager can use AI to turn a description of the problem into a working prototype before the first architecture meeting. An architect who once controlled which solutions could get a hearing has less leverage at that point. The manager can now bring a working alternative to the table. The architect can still see something the prototype may miss, especially where different parts of the business act on different meanings of the same word.

### One order, four reactions

Imagine an order that the warehouse marks as shipped when a label prints on Friday. The carrier takes possession on Monday. The customer spends the weekend wondering why the tracking page shows no movement.

- **Sniff** correctly spots that an AI assistant can now understand the customer’s question and look up the order. The leap is assuming the enterprise needs a better way to answer that question.
- **Scurry** builds the assistant and demonstrates faster answers. The assistant can faithfully repeat a misleading status to every customer.
- **Hem** owns the existing process. He can now lead a highly visible AI initiative, lower the cost per inquiry and defend the existing definition of shipped with a stronger business case.
- **Haw** knows why the warehouse chose that milestone. He can use AI to compare inquiry text with fulfillment records, then check the pattern against actual carrier events. He can put a competing design in front of the same decision makers. Keep the label event for the warehouse and tell the customer when the carrier takes possession.

Hem and Haw gain the means to act on what they know. Hem can make resistance look like innovation. Haw can turn a doubt into a test. In this example, Sniff and Scurry can deliver exactly what Hem wants.

### What would change our minds?

Compare the assistant, clearer status messages and their combination against the current process in a limited trial. Count inquiries per 100 orders, verify status accuracy against carrier records, and check whether customers get timely warnings about actual delays. A lower contact rate could mean customers gave up. If inquiries mostly concern exceptions after carrier pickup, Haw’s explanation weakens and the assistant may be valuable.

A fast, reversible experiment makes Scurry an asset. A rollout based on the wrong success measure makes speed expensive. The argument predicts greater harm from premature commitment under those conditions. It does not establish that AI generally increases the frequency of wrong decisions.

This example applies the Playbook’s distinction between [discovering a capability and designing a production process](../ai-architecture-playbook-canon/canon/02-ai-ready-enterprise-architecture.md#2-process-first-ai-architecture) and its requirement to [compare outcomes with the baseline](../ai-architecture-playbook-canon/canon/02-ai-ready-enterprise-architecture.md#9-prove). See also [AI Architecture Starts Before the AI](../linkedin/01_ai_architecture_starts_before_the_ai.md).

**Question for further discussion.** When every department can demonstrate a working solution, who has the authority to decide that the enterprise should eliminate the work that solution performs?

## Who is holding my cheese hostage?

**December 15, 2026 · Richard’s question and hypothesis · Open for review**

The preceding discussion asked whether AI changes the competitive relationship between the person who knows how to do something and the person who understands what needs to be done and why. Richard identified this as one of the central questions and wrote:

> this becomes one of the most important questions.  the one who knows what needs to be done does not necessarily need the one who knows how to do it.
>
> the cost of development is significantly reduced.  the cost of production is now much higher.
> it is almost not a question of who moved my cheese, but rather " who is holding my cheese hostage?"

### What changes hands?

**Interpretation for discussion.** The cheese here is the ability to turn an understood business need into a dependable result on the business’s timetable. A specialist who controls implementation capacity can effectively decide which ideas get tested. AI can give a domain expert a credible alternative. Even if the expert ultimately hires the same specialist, the negotiation changes once the expert can demonstrate the idea, test assumptions and reject an inadequate implementation.

The word *necessarily* matters. A person who understands the problem and can verify a result may be able to finish the work independently. For a shared service, the same person may be able to build it but unable to tell when it silently fails. AI can also help engineers learn a domain. The advantage depends on who can establish what is true in this business and recognize consequential exceptions.

### Is someone holding up a decision, or protecting a promise?

Suppose Haw builds a rule to send a shipping notice on carrier pickup. A replay shows that some carriers occasionally skip the first scan. Waiting for a scan could now leave a customer uninformed even after delivery. Asking Haw to prove how those orders are handled protects a customer promise. The fulfillment owner must decide what customers should be told when the evidence is missing.

Now suppose the owner has approved the exception rule, the relevant tests pass and the change falls within an existing grant of authority. If Haw still waits six weeks for a specialist to repeat the same checks by hand, ask which remaining risk requires that person’s intervention. The dependency may be a consequence of how the enterprise organized the work. A scarce engineer could build and maintain those checks once for every team making the same class of change.

The same test applies to Haw. If only Haw knows what the rule means or how to recover when it fails, he has made himself indispensable to everyone who relies on it. A platform can create a similar dependency if the organization cannot recover the workflow and its state elsewhere.

### What would prove the cost claim?

Separate the cost to build, the cost to qualify and release, and the ongoing cost to operate, change and recover. Compare equivalent outcomes, service levels, risk and time periods. Include remediation and support labor wherever the enterprise books it.

- **Share of cost.** In an illustrative first year, development falls from $80,000 to $20,000. Release and operations stay at $20,000. Their share rises from 20% to 50% with no dollar increase.
- **Cost of one service.** Running a model on each order can introduce evaluation, monitoring and usage costs. Haw could instead use AI during development and deploy an ordinary event rule. Measure both approaches before generalizing.
- **Cost across the enterprise.** If ten departments each launch a service that costs $5,000 a year to run, they have committed $50,000 a year. Compare the total against what those services replace and the additional business value they deliver. A higher bill alone says little about the cost per successful outcome.

### Evidence and limits

- [Dell’Acqua et al., The Cybernetic Teammate, NBER Working Paper 33641](https://doi.org/10.3386/w33641). In a randomized experiment with 776 Procter & Gamble professionals, AI-assisted individuals matched unaided pairs on average in early product innovation. The study tested proposals. Operating a production service requires separate evidence.
- [Demirer, Musolff and Yang, Writing Code vs. Shipping Code, September 2026 revision, NBER Working Paper 35275](https://doi.org/10.3386/w35275). A matched study of more than 500,000 GitHub developers estimated cumulative gains of 240% in commits and 30% in releases across successive tool generations. These are output measures. Neither figure establishes a change in operating costs.

The argument draws on [production confidence](2026-12-15-production-confidence.md), [approval by class](../ai-architecture-playbook-canon/canon/02-ai-ready-enterprise-architecture.md#approval-by-class-of-improvement) and [the vendor exit test](../ai-architecture-playbook-canon/canon/03-agentic-architecture-governed-delegation.md#acceptance-test-vendor-exit--relocation-drill). No canon or presentation change was requested.

**Open question for the architect.** Which parts of the specialist’s judgment must be exercised afresh for each change, and which can the enterprise build into the environment so others can act safely without waiting for that specialist?

## Who can afford to say no?

**December 15, 2026 · Richard’s challenge · Discussion, pending review**

> but there is a level of power shift that we have not seen before.
> when the "knows what neds to be done" entity becomes "now has capability to do it with Ai" entity, the  the "knows how to do it entity" loses power and viability.
> but that over empower the "controller of the Ai"
> the bill that used to be $x can overnight become $100x or a $1000x
> what will Hem or Haw do?  sniff and scurry have already been managed out.  how will the bill get paid?

### Two transfers of power

I previously treated technical know-how as something the domain expert could acquire on demand. Richard’s challenge exposes the condition behind that claim. The domain expert may have gained access to a capability that another party can reprice or withdraw.

First, Hem and Haw can bypass Sniff and Scurry. Then the enterprise removes the people who could operate the old process, judge a replacement and move the work. Unless someone else can do those things, the enterprise has given up a bargaining option. Hem and Haw can have more autonomy at work while their employer has less freedom to choose its supplier.

The economic precedent is the [hold-up problem](https://lawreview.uchicago.edu/online-archive/renegotiation-design-contract). The UK Competition and Markets Authority discusses how [switching costs affect competition among foundation models](https://assets.publishing.service.gov.uk/media/661e5a4c7469198185bd3d62/AI_Foundation_Models_technical_update_report.pdf#page=56) in §§3.49–3.55. The question specific to this scenario is how much leverage one supplier gains when the enterprise relies on the same service both to perform the work and to replace that service. The claim of unprecedented scale remains open.

### What can the bill consume?

Illustrative monthly figures for unchanged workload and service quality. Assume $20,000 in previous staffing costs was fully replaced by a $1,000 service. Hold other costs fixed. The price shocks are hypothetical, with no assumption about any actual supplier’s intentions or contract terms.

| Monthly AI bill | Effect relative to the former $20,000 monthly cost |
| --- | --- |
| $1,000 at adoption | $19,000 saved |
| $19,000 at 19× | $1,000 saved. The supplier now receives $18,000 of the original $19,000 saving as additional revenue. |
| $100,000 at 100× | $80,000 more than the former cost |
| $1,000,000 at 1,000× | $980,000 more than the former cost |

The old payroll is a historical comparison. Finance may already have committed the savings elsewhere. Each month at unchanged volume now requires $99,000 or $999,000 above the current AI budget. The enterprise can fund that gap temporarily, renegotiate, reduce paid usage, switch, recover costs from customers where feasible, or suspend work. A spending limit protects cash and may also stop the operation. The accountable owner needs to know what happens to outstanding obligations when the limit is reached.

Hem and Haw may both pay the first bill if they can. Haw’s test is whether he can name the last bill he has to pay. If a replacement takes 90 days to qualify and available cash covers only ten days, technical portability alone will not keep orders moving.

### Proposed extension to the vendor-exit drill

[Canon 03 already tests recovery time, cost, lost capability and sharp price changes](../ai-architecture-playbook-canon/canon/03-agentic-architecture-governed-delegation.md#acceptance-test-vendor-exit--relocation-drill). Change who takes the test and what they can spend.

1. Before retiring a critical internal capability, run a controlled exercise using only the people and contracted support that will remain. Exclude departing experts and the incumbent AI, including its use to write or evaluate the replacement.
2. Give the team a real operating deadline, a declared transition budget and unfinished orders with exceptions. Require the process owner to specify the minimum service that must continue and who verifies the results.
3. Demonstrate the fallback within those limits. Include the cash needed before receipts arrive, the work that must stop, the backlog that accumulates and the cost of recovery. Confirm the alternative does not fail with the same provider.
4. If the team cannot do it, identify the missing capability and the person authorized to fund it or knowingly accept the exposure. Repeat after material staffing or platform changes.

**Boundary case.** If Haw used AI to build an ordinary shipping rule that runs independently, a price shock may affect future changes while today’s orders keep moving. If each shipment requires the supplier’s live inference, the supplier can affect every order. Test both ongoing execution and the ability to repair the system after the next change.

**Question for discussion.** How much of the apparent saving came from doing the work more efficiently, and how much came from giving up the ability to do it another way?

## Canon decision and review

**December 15, 2026 · Accepted for [Canon 03](../ai-architecture-playbook-canon/canon/03-agentic-architecture-governed-delegation.md#who-is-holding-my-cheese-hostage)**

**Richard’s instruction**

> Lets vet this and add it to canon. I want to keep “Who is holding my cheese hostage?” as the hook and “Never surrender the capability to replace the capability you rent” as the principle.  retain that last question you posed as a counter to my hostage question as well

**Counterquestion retained at Richard’s request**

> Did we voluntarily give them our cheese, fire the people who knew how to make it, and agree to rent it back?

Richard supplied the hook. The assistant proposed the principle and counterquestion in the discussion, and Richard selected both for retention. The three lines form one Playbook teaching unit. They come from this discussion, which extends Spencer Johnson’s parable.

This decision supersedes the pending status of the replacement principle and drill above. The synopsis, hypothetical prices and wider predictions about the labor market remain supporting discussion. The review tested the argument against counterexamples. No enterprise recovery exercise was performed.

### What the review changed

The [existing portability test](../ai-architecture-playbook-canon/canon/03-agentic-architecture-governed-delegation.md#acceptance-test-vendor-exit--relocation-drill) already covers recovery time, cost and provider loss. The extension changes who takes the test, requires a funded transition and separates losing access from losing the ability to afford continued use.

| Challenge | Decision |
| --- | --- |
| A small firm could never reproduce the rented model. Would this prohibit using it? | Test the business obligation. Another process may meet it. For a unique critical service with no substitute, disclose the exposure and record the decision. Retiring an optional feature settles a different question from replacing it. |
| Sniff and Scurry passed the last drill. Why repeat it? | Their success describes the former team. Test the people who will remain, including whether they can change a rule and judge the result without the departing experts or the incumbent AI. |
| The new supplier has a different name. Is that enough? | Trace the dependencies used in operation, migration and verification. A shared upstream model can disable both offers. An alternative that needs the incumbent to build or grade it cannot establish independent recovery. |
| A price cap or a spending limit protects the budget. Does it protect customers? | A capped rate can buy time. A spending limit can stop work. Demonstrate what happens to orders still in progress and who can authorize the transition. |
| Is every dependency a hostage situation? | No. The hook challenges the buyer’s choices. Supplier misconduct, a universal increase in production cost, unprecedented market power and a particular price increase are outside the accepted claim. |

### Worked check for the shipping desk

Illustrative assumptions only. Start with an empty queue. Each day 100 orders arrive and a manual team can process 80. The owner permits at most 100 outstanding orders at close of business. After five days the queue reaches 100. A sixth day of manual processing leaves 120 and fails the test, even if the team can afford another month of manual work. If a replacement takes over at the start of day six and processes 125 orders per day, the extra 25 daily completions clear the backlog in four days. Verify order age, exceptions, duplicate prevention and the recovery deadline separately.

For the price exercise above, a $1,000 monthly bill becomes $100,000 at 100× or $1,000,000 at 1,000×, holding use constant. With monthly prepayment and $50,000 available, neither first payment is affordable. A technically successful migration that requires even one such payment fails under those assumptions. Test the actual contract, payment schedule, available funds and fallbacks before drawing conclusions about a real service.

### Evidence and limits of the analogy

- [NIST AI 600-1, GOVERN 6.2, actions GV-6.2-001 and GV-6.2-003](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf#page=25) supports identifying dependence and fallbacks, assigning responsibility and rehearsing third-party AI incident plans.
- [UK Competition and Markets Authority, AI Foundation Models technical update, §§3.49–3.55](https://assets.publishing.service.gov.uk/media/661e5a4c7469198185bd3d62/AI_Foundation_Models_technical_update_report.pdf#page=56) connects switching costs to buyer choice and competitive pressure. The [hold-up problem](https://lawreview.uchicago.edu/online-archive/renegotiation-design-contract) explains why the buyer’s alternatives matter when renegotiating.
- [UK Government Digital Service, Managing technical lock-in in the cloud](https://www.gov.uk/guidance/managing-technical-lock-in-in-the-cloud) identifies the skills a buyer retains as a factor in dependence and recognizes benefits from managed services.
- [Financial Stability Board, third-party risk toolkit, §3.7](https://www.fsb.org/uploads/P041223-1.pdf#page=32) distinguishes short-term continuity from an orderly exit and examines the cost of rapid substitution. This is a comparison with financial-sector practice.

The staffing constraint, funding test and separate verdicts are Playbook design choices. Revisit them if drills show that the tests miss a material dependency or the cost of maintaining a particular fallback exceeds the benefit for the obligations at stake.
