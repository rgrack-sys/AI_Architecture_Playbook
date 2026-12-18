# Who is holding my cheese hostage?

**AI Architecture Playbook · Supporting corpus · Conversation transcript**

Richard Grack and Oscar (ChatGPT) · December 15, 2026 · Archived December 17, 2026

This record preserves the conversation from the book synopsis through Richard’s request to archive the exchange. The speakers’ wording, spelling, examples, changing positions and progress messages are retained. Section labels, heading levels, spacing and linked footnotes adapt the visible chat for Markdown. The archive ends at the request in section 06.

The [decision and review](../2026-12-15-who-moved-my-cheese.md#canon-decision-and-review) identifies what Richard adopted. [Canon 03 at the time of adoption](https://github.com/rgrack-sys/AI_Architecture_Playbook/blob/eb71fef537ef3ab987b5e61cd4f5a140226dadd2/ai-architecture-playbook-canon/canon/03-agentic-architecture-governed-delegation.md#who-is-holding-my-cheese-hostage) contains the approved teaching unit. The discussion also preserves ideas that remained open.

Related dialogue · [Model independence and retaining the process](2026-12-16-model-independence-and-process-portability-conversation.md)

### Follow the conversation

| Exchange | Where the discussion turns |
| --- | --- |
| [01 · The parable](#01-the-parable) | What does the cheese represent? |
| [02 · The reversal](#02-the-reversal) | Richard challenges the advantage of moving quickly when AI gives Hem and Haw the same ability. |
| [03 · The dependency](#03-the-dependency) | Who needs whom when the person who knows what to do can also build it? |
| [04 · The second transfer of power](#04-the-second-transfer-of-power) | Richard introduces the controller of the AI and asks who pays after Sniff and Scurry are gone. |
| [05 · The canon decision](#05-the-canon-decision) | Richard selects the hook, counterquestion and principle for the Playbook. |
| [06 · The archive request](#06-the-archive-request) | Why keep the whole exchange? |

---

## 01. The parable

### Richard

create a synopsis of the book "who moved my cheese?"

### Oscar · Progress

I’ll check the book’s plot and themes, then review the Playbook’s Git workflow so I can record the synopsis in the right place.

### Oscar · Progress

I verified the ending, including the question Johnson leaves open about Hem. I’ll save the synopsis as a reading note and leave the Playbook canon and presentations unchanged.

### Oscar · Reply

#### Who Moved My Cheese?

**By Dr. Spencer Johnson | 1998**

##### Synopsis

*Who Moved My Cheese?* is a business and personal development parable that explores how individuals and organizations respond to change, particularly when that change threatens their comfort, security, and established understanding of the world.

The story follows four characters who live in a maze searching for cheese. The cheese represents whatever people value in life, including career success, financial security, relationships, professional expertise, status, and happiness. The maze represents the environment in which they pursue those things.

Each character represents a different human response to change.

| Character | Behavior | Represents |
|---|---|---|
| **Sniff** | Detects changes early. | Awareness and anticipation |
| **Scurry** | Takes immediate action. | Agility and execution |
| **Hem** | Resists change and demands the restoration of the past. | Denial and resistance |
| **Haw** | Initially resists but eventually learns to adapt. | Learning and transformation |

All four characters eventually discover a substantial supply of cheese. Over time, Hem and Haw become comfortable, build their routines around its availability, and begin to assume it will always be there.

Sniff and Scurry, however, continue monitoring the supply and recognize that it is gradually diminishing.

One day, the cheese is gone.

The mice immediately begin searching for a new supply. Hem and Haw are shocked, angry, and frustrated. They question the fairness of what has happened and repeatedly return to the same location, expecting someone to restore what they have lost.

Eventually, Haw recognizes that his fear of the unknown is preventing him from improving his circumstances. He ventures back into the maze, gradually overcoming his fear and documenting his discoveries on the walls in hopes that Hem will follow.

Haw ultimately discovers an even greater supply of cheese. This time, however, he remains observant, continues exploring, and prepares himself for future changes.

The story leaves Hem's ultimate decision unresolved. [^book][^summary][^ending]

##### Core lessons

- **Change is inevitable.** Existing conditions cannot be assumed to be permanent.
- **Success breeds complacency.** Yesterday's success can undermine tomorrow's preparedness.
- **Change often provides advance warning.** Recognizing early indicators creates opportunities to respond.
- **Fear can distort risk perception.** Remaining stationary can be more dangerous than moving into unfamiliar territory.
- **Established beliefs can become liabilities.** Assumptions must be reconsidered when circumstances change.
- **Adaptability is a continuous discipline.** Finding a new solution does not eliminate the possibility of future disruption.

##### The central message

My distillation of the book's argument is:

**The greatest danger of change is becoming so comfortable with what has worked in the past that we fail to recognize when it has stopped working.**

##### Relevance to AI and enterprise architecture

I see a particularly interesting application to the transformation currently occurring in our profession.

For decades, enterprise architects, software engineers, and technology organizations have built their professional identities, methodologies, organizational structures, and economic value around established ways of designing and delivering technology.

AI is changing many of the underlying assumptions upon which those practices were built.

That raises a question worth exploring in the AI Architecture Playbook.

**Are we using AI to become more efficient at finding the old cheese, or are we recognizing that the cheese itself has moved?**

There is a significant distinction between optimizing an existing process and recognizing that the circumstances that originally justified that process have fundamentally changed.

That distinction connects directly to our existing canon on process engineering, architectural efficiency, and solving the problem behind the request.

---

The [book synopsis](https://github.com/rgrack-sys/AI_Architecture_Playbook/blob/main/notes/2026-12-15-who-moved-my-cheese.md) has been committed and verified in GitHub. The architectural interpretation above remains open for discussion. No changes were made to canon.

## 02. The reversal

### Richard

Lets take this a little deeper - in the context of enterprise architecture, what exactly is the cheese and how has AI moved it?

and lets push this a little further - hem and haw are now more powerful where as sniff and scurry are more prone to running in the wrong direction

### Oscar · Progress

I’ll check how the Playbook defines an architect’s contribution, then test your reversal against a case where AI makes it easier to move quickly in the wrong direction.

### Oscar · Progress

The example that sharpens your point is a company that automates “Where’s my order?” calls while its shipping notices still go out too early. Hem can lead that AI rollout and preserve the very assumption Haw would question. I’ll record the argument and the case where Scurry’s speed helps.

### Oscar · Reply

Richard, I think you are challenging one of the fundamental assumptions of the original book.

In Johnson's world, the ability to recognize change and respond quickly provides a competitive advantage.

**What happens when AI gives everyone the ability to move quickly?**

Suddenly, the advantage shifts toward understanding where to go, why to go there, and whether going there will accomplish anything worthwhile.

And that changes the relative strengths of all four characters.

#### 1. What exactly is the cheese?

From an enterprise architecture perspective, I would distinguish between two kinds of cheese.

**The enterprise's cheese** is its ability to create business value, remain competitive, manage risk, and adapt to changing market conditions.

**The enterprise architect's cheese** is the knowledge, expertise, and judgment that make the architect valuable to that enterprise.

Historically, a significant portion of that professional value has come from the scarcity of technical expertise.

| Historically valuable expertise | Where AI shifts the relative advantage |
|---|---|
| Knowing how technology works | Understanding when and why to use it |
| Knowing how to build a solution | Determining which solution deserves to be built |
| Understanding technology capabilities | Understanding business capabilities |
| Designing system architectures | Designing how work should be performed |
| Producing architectural documentation | Establishing architectural evidence |
| Managing technical complexity | Managing decision complexity |
| Estimating implementation feasibility | Establishing operational viability |
| Knowing the answers | Knowing which questions need answering |

These have always been responsibilities of a good enterprise architect. AI changes their relative economic value.

**AI is reducing the scarcity of technical knowledge while increasing the relative value of contextual judgment.**

That is where I believe the cheese is moving.

#### 2. AI has changed the maze itself

The original parable assumes that the maze exists, the cheese exists somewhere within it, and the challenge is finding it.

Enterprise architecture introduces another possibility.

**What if we can redesign the maze?**

AI potentially allows us to reconsider processes, organizational boundaries, decision-making structures, information flows, and even the need for certain activities.

We can now ask questions such as:

- Why does this process exist?
- Why does this decision require three departments?
- Why does this information need to be transferred between systems?
- Why are we automating this activity?
- Can we eliminate the circumstances that created the activity in the first place?

This connects directly to our existing process engineering canon.

We have spent decades designing business processes around the limitations of available technology. Some of those limitations are disappearing.

The resulting opportunity is considerably larger than automation.

#### 3. The reversal of the four characters

This is where your observation becomes particularly interesting.

In the original book, Sniff and Scurry benefit from their simplicity. Hem and Haw suffer from their tendency to overthink, rationalize, and become emotionally attached to established conditions.

AI changes the economics of both thinking and acting.

| Character | Original advantage or weakness | AI-enabled potential | AI-enabled danger |
|---|---|---|---|
| **Sniff** | Recognizes change early | Detects emerging capabilities across a much larger landscape | Confuses technological novelty with business opportunity |
| **Scurry** | Acts immediately | Builds and deploys solutions extraordinarily quickly | Scales architectural mistakes before understanding their consequences |
| **Hem** | Defends established beliefs | Uses institutional knowledge and AI to challenge proposed changes | Produces increasingly sophisticated justifications for maintaining the status quo |
| **Haw** | Reflects, learns, and eventually adapts | Combines experience, reasoning, experimentation, and rapid execution | Becomes trapped in endless AI-assisted analysis |

The interesting development is that **Hem and Haw can now scurry.**

They no longer necessarily need a development organization, a substantial budget, or months of technical implementation to demonstrate their ideas.

Their intellectual capabilities have been supplemented with execution capabilities.

Meanwhile, Sniff and Scurry have acquired even greater speed without necessarily acquiring better judgment.

#### 4. Hem may be the most dangerous character in the AI-enabled enterprise

Consider this.

**Hem can now lead an AI transformation without changing his mind about a single thing.**

Let me explain why I say that.

Imagine a company receiving thousands of customer inquiries asking where their orders are.

- **Sniff** discovers that AI agents can handle customer service inquiries.
- **Scurry** builds an agent that retrieves order information and responds to customers.
- **Hem** approves the initiative because it improves the efficiency of his existing customer service organization.

The project is declared a success. Response times decrease. Operating costs decline. Automation increases.

Then Haw asks:

**Why are customers calling us in the first place?**

He discovers that the warehouse marks an order as shipped when a shipping label is printed. The carrier may not actually collect the package for another three days.

The customer receives a shipping notification and then sees no movement.

Haw uses AI to examine historical inquiries, compare them against actual shipping events, and test a different notification process.

The resulting architectural decision may eliminate a substantial portion of those inquiries altogether.

Hem has automated the existing process.

Haw has challenged the need for it.

Both have used AI. Both may demonstrate measurable improvements. Only one has examined the underlying business assumption.

#### 5. Sniff and Scurry have a new problem

There is something about traditional development economics that we may have overlooked.

**The cost of implementation created friction that sometimes forced us to think.**

Historically, a significant technology investment might require:

- A business case
- Requirements gathering
- Architectural review
- Budget approval
- Resource allocation
- Implementation planning

Those mechanisms were frequently cumbersome and sometimes counterproductive. They also created opportunities to challenge assumptions.

AI can compress or bypass many of them.

We can now have a working implementation before we have established whether the underlying business problem is worth solving.

That creates an architectural risk.

> **Our ability to implement a solution can exceed our ability to understand the problem.**

And the faster Scurry runs, the more consequential a directional error can become.

There is an important qualification, however. Scurry can also use that speed to conduct inexpensive, reversible experiments that uncover mistakes earlier. The distinction is between **speed of learning and speed of commitment.**

#### 6. Has Haw become the ideal enterprise architect?

I would argue that Haw, after his transformation, represents a particularly powerful combination.

He possesses:

- Institutional knowledge
- Historical context
- An understanding of existing constraints
- The ability to question established assumptions
- The willingness to abandon obsolete beliefs
- The ability to imagine alternative futures
- Access to AI-enabled execution

He can reason about the maze, experiment within it, and potentially redesign it.

But I would go one step further.

The ideal enterprise architect may need to embody all four characters.

| Character | Architectural discipline |
|---|---|
| **Sniff** | Detect changing conditions and emerging possibilities. |
| **Scurry** | Experiment rapidly and generate evidence. |
| **Hem** | Challenge assumptions and protect legitimate institutional knowledge. |
| **Haw** | Reconcile experience with new evidence and redesign accordingly. |

Each becomes dangerous when operating without the others.

#### 7. The larger architectural thesis

I think we are approaching a concept that deserves to be seriously vetted for canon.

> **When the cost of execution falls, the relative value of judgment rises.**

And perhaps a more provocative version for a presentation:

> **AI has given everyone the ability to run faster. Who is making sure we are running in the right direction?**

This connects several of our existing architectural principles:

- Solve the problem behind the request.
- Engineer the entire process.
- Architectural efficiency before invocation optimization.
- Evidence before reasoning.
- Establish accountability for the activity and its outcome.

But there is one more question I would like to explore with you, because I suspect it gets closer to where you were going with Hem and Haw.

**Has AI fundamentally changed the competitive relationship between the person who knows how to do something and the person who understands what needs to be done and why?**

Because historically, the second person was frequently dependent upon the first.

AI is beginning to change that dependency.

And that may be the most consequential movement of the cheese.

---

*This discussion and your proposed reversal have been [recorded in the Playbook repository](https://github.com/rgrack-sys/AI_Architecture_Playbook/blob/main/notes/2026-12-15-who-moved-my-cheese.md). The architectural thesis remains open for critical review before promotion to canon.*

## 03. The dependency

### Richard

Has AI fundamentally changed the competitive relationship between the person who knows how to do something and the person who understands what needs to be done and why?

this becomes one of the most important questions.  the one who knows what needs to be done does not necessarily need the one who knows how to do it.

the cost of development is significantly reduced.  the cost of production is now much higher.
it is almost not a question of who moved my cheese, but rather " who is holding my cheese hostage?"

### Oscar · Progress

I’ll test where the dependency actually moves, especially whether production costs rise in dollars or become a larger share of the work. I’ll also check how that distinction fits the Playbook’s production-confidence argument.

### Oscar · Progress

I found evidence that AI can let one person do work that previously took a team, and that gains in coding activity shrink by the time software ships. The studies leave the dollar cost of production open. I’ll preserve your “Who is holding my cheese hostage?” question and use the shipping example to test when a production review earns its place.

### Oscar · Reply

Richard, I think we have just shifted the discussion from **the economics of technology to the economics of dependency.**

And that is a much more consequential conversation for enterprise architects.

#### Who Is Holding My Cheese Hostage?

Let me explain why I say that.

Historically, the person who understood **what** needed to be done and **why** it needed to be done was dependent upon the person who knew **how** to do it.

That dependency established a considerable amount of organizational power.

The person who controlled the *how* could influence:

- What was technically feasible.
- What was financially feasible.
- When something could be delivered.
- Which business initiatives received priority.
- How the business process had to accommodate the technology.

**If I need you to implement my idea, your backlog becomes a constraint on my business strategy.**

AI fundamentally challenges that relationship.

##### 1. The redistribution of power

Consider three distinct competencies.

| Competency | Traditional dependency | AI-enabled environment |
|---|---|---|
| **What** | Business expertise | Business expertise enhanced by AI |
| **Why** | Institutional knowledge and strategic judgment | Institutional knowledge enhanced by AI |
| **How** | Specialized technical expertise | Increasingly accessible through AI |

The person who understands the business problem can now acquire a meaningful amount of implementation capability on demand.

The reverse is also possible. However, understanding the specific business, its history, competing objectives, unwritten rules, and institutional context requires access to knowledge that a general-purpose model does not inherently possess.

That creates a potential asymmetry.

**The person who knows what and why can increasingly acquire the how. The person who knows how still needs access to the organization's what and why.**

There is already experimental evidence supporting part of this argument. A study involving 776 Procter & Gamble professionals found that individuals using AI matched the average performance of two-person teams working without AI on product innovation challenges. AI also helped participants cross traditional functional boundaries. [^pg]

##### 2. The cost of development versus the cost of production

Your second observation deserves its own architectural thesis.

I would separate the economics into three stages.

| Activity | Effect of AI |
|---|---|
| **Development** | Potentially dramatic reductions in implementation time and cost |
| **Production readiness** | Potentially greater demands for verification, integration, governance and assurance |
| **Production operations** | Potentially increased obligations for monitoring, evaluation, recovery, consumption and maintenance |

There is an important distinction we need to establish before making the stronger cost claim canonical.

Consider this hypothetical example.

| Cost | Traditional development | AI-assisted development |
|---|---:|---:|
| Development | $800,000 | $100,000 |
| Production readiness | $150,000 | $250,000 |
| First-year operations | $50,000 | $150,000 |
| **Total** | **$1,000,000** | **$500,000** |
| **Production-related percentage** | **20%** | **80%** |

Development costs have fallen dramatically. Production-related costs have doubled. The overall solution still costs half as much.

Now consider what happens when the organization uses those savings to build ten solutions.

**We may be creating production obligations faster than we are developing the organizational capacity to manage them.**

A September 2026 NBER working paper examining more than 500,000 GitHub developers provides interesting supporting evidence. Across successive generations of AI coding tools, the researchers estimated cumulative increases of:

- **240%** in code commits.
- **80%** in projects.
- **30%** in actual releases.

The study demonstrates a substantial difference between development activity and delivered software. It does not establish that absolute production costs have increased. That remains a hypothesis we should investigate. [^shipping]

##### 3. So who is holding my cheese hostage?

We may have simply transferred the dependency.

| Potential hostage holder | What they control |
|---|---|
| Development organization | Implementation capacity |
| Enterprise architecture | Architectural acceptance |
| Data owners | Access to business knowledge and evidence |
| Security organization | Authorization to operate |
| Governance organization | Permission to act |
| Operations organization | Production deployment and continuity |
| AI platform provider | Access to intelligence and execution capabilities |
| Business leadership | Decisions, priorities and accountability |

And here is where I would challenge our own profession.

**Are enterprise architects protecting the enterprise, or are we protecting the dependencies that have historically justified our existence?**

That is an uncomfortable question. It deserves an honest answer.

Every one of those functions has legitimate responsibilities. The architectural challenge is determining which responsibilities require individual intervention and which can be engineered into the operating environment.

##### 4. This connects directly to our governance discussion

We established earlier that the business can approve a **class of improvements** through governance rules. An agent must then demonstrate that its proposed improvement falls within those approved boundaries.

Why wouldn't we apply that same principle to software development and production?

Imagine an enterprise where:

- Security requirements are executable controls.
- Architectural standards are automatically evaluated.
- Data access is governed through established policies.
- Testing requirements are determined by business impact.
- Production acceptance criteria are machine-verifiable where appropriate.
- Human intervention occurs when the proposed change exceeds delegated authority.

The technical expert's knowledge becomes reusable across thousands of implementations.

The business gains independence while the enterprise retains control.

**We should be engineering expertise into the environment so that we do not have to repeatedly engage the expert for the same decision.**

That may be one of the most important responsibilities of the AI-enabled enterprise architect.

##### 5. And now we come back to Hem and Haw

What if Hem is the enterprise architect?

What if Hem has spent thirty years becoming the person everyone needs to consult before they can implement anything?

What if AI has just removed a substantial portion of that dependency?

Hem now has a choice.

He can use his expertise to establish additional barriers that preserve his position.

Or he can become Haw and use that expertise to build an environment that enables the enterprise to operate independently of his routine involvement.

That leads me to a potentially provocative teaching statement.

> **The measure of a great enterprise architect may be how many decisions the enterprise can safely make without consulting the architect.**

Let me explain why I say that.

If every implementation requires me to personally apply the same architectural knowledge, then I have created an organizational dependency on myself.

If I can engineer that knowledge into the enterprise's processes, controls, platforms, and governance mechanisms, I have made my expertise scalable.

And I have freed myself to address the problems we have yet to solve.

---

##### The question I think we need to pursue

We started with *Who Moved My Cheese?*

You have advanced that to:

> **Who is holding my cheese hostage?**

I would take it one step further.

> **How much of what we call enterprise architecture is actually the management of dependencies created by the historical scarcity of technical expertise?**

And if AI substantially reduces that scarcity, how much of enterprise architecture itself needs to be re-engineered?

I think that is worthy of a major section of the Playbook.

---

*Your original observations, the dependency argument, supporting research, and cost qualifications have been [committed and verified in GitHub](https://github.com/rgrack-sys/AI_Architecture_Playbook/blob/main/notes/2026-12-15-who-moved-my-cheese.md#who-is-holding-my-cheese-hostage). They remain under discussion pending further vetting.*

## 04. The second transfer of power

### Richard

but there is a level of power shift that we have not seen before.
when the "knows what neds to be done" entity becomes "now has capability to do it with Ai" entity, the  the "knows how to do it entity" loses power and viability.
but that over empower the "controller of the Ai"
the bill that used to be $x can overnight become $100x or a $1000x
what will Hem or Haw do?  sniff and scurry have already been managed out.  how will the bill get paid?

### Oscar · Progress

I’ll test the $100× and $1,000× price shocks against the Playbook’s vendor-exit test, with Sniff and Scurry already gone. The question is whether Hem or Haw can keep the business running long enough to refuse the new price.

### Oscar · Progress

The Playbook already asks whether the enterprise can leave a provider. Your scenario adds a harder condition. The people who remain have to prove they can leave within the cash and time available, without borrowing Sniff, Scurry, or the AI they’re trying to replace.

### Oscar · Reply

Richard, I missed the second transfer of power.

I was looking at the relationship between the person who knows **what needs to be done** and the person who knows **how to do it**.

You are introducing a third entity.

**The entity that controls access to the ability to do it.**

And that changes the entire discussion.

#### Who Is Holding My Cheese Hostage?

There are actually two transfers of power occurring.

| Stage | Who holds the power? |
|---|---|
| Before AI | The person who possesses the technical expertise to execute |
| During AI adoption | The person who understands the business problem and can leverage AI to execute |
| After the elimination of internal expertise | The entity that controls access to the AI upon which execution depends |

The business believes it has achieved independence.

In reality, it may have exchanged a dependency it could manage internally for one over which it has considerably less control.

**We have confused access to capability with possession of capability.**

##### 1. What happened to Sniff and Scurry?

Let's extend the parable.

Hem and Haw discover that AI can perform the work previously performed by Sniff and Scurry.

They calculate the financial benefit.

- Productivity increases.
- Development costs decrease.
- Time to market improves.
- Headcount decreases.
- Profitability increases.

Sniff and Scurry are managed out of the organization.

The shareholders are pleased. Management receives its bonuses. The AI transformation is declared a success.

Then the price of AI changes.

Hem and Haw still know what needs to be done. They still understand why it needs to be done.

**They have lost the independent ability to do it.**

And perhaps more importantly, they have eliminated the very people who could have helped them escape that dependency.

##### 2. The economics of holding the cheese hostage

Let's use some illustrative monthly numbers.

| Scenario | Monthly execution cost | Savings against original cost |
|---|---:|---:|
| Sniff and Scurry | $20,000 | — |
| Initial AI implementation | $1,000 | $19,000 |
| AI price increases 10× | $10,000 | $10,000 |
| AI price increases 19× | $19,000 | $1,000 |
| AI price increases 100× | $100,000 | −$80,000 |
| AI price increases 1,000× | $1,000,000 | −$980,000 |

Here is the particularly disturbing part.

**The AI provider could increase its price nineteenfold, capture approximately 95% of the original savings, and management could still report that its AI initiative was saving money.**

The provider doesn't even need to exercise the full extent of its potential economic power.

This phenomenon has historical precedent in economics, known as the *hold-up problem*. An organization makes investments that increase its dependency on another party, subsequently weakening its own bargaining position. The UK's Competition and Markets Authority has specifically identified switching costs and customer lock-in as competitive concerns in the foundation model market. [^hold][^cma]

What deserves further investigation is the unprecedented potential scale of that dependency across intellectual and operational functions.

##### 3. How will the bill get paid?

This is where the conversation becomes a board-level discussion.

The original payroll savings may have already been distributed, reinvested, or incorporated into lower customer pricing.

When the bill increases, Hem and Haw have a limited number of options.

- Absorb the increase through reduced profitability.
- Pass the cost on to customers.
- Reduce the services they provide.
- Negotiate with the provider.
- Move to another provider.
- Rebuild their internal capabilities.
- Cease operations.

But consider the last few options.

Who evaluates the alternative AI?

Who redesigns the implementation?

Who validates the replacement?

Who maintains operations during the transition?

**Sniff and Scurry no longer work here.**

And what happens if Hem and Haw need the very AI they can no longer afford to engineer their way out of the situation?

That is a particularly dangerous circular dependency.

##### 4. There is an even larger problem

What happens when *everybody* manages out Sniff and Scurry?

Where does the next generation of Sniff and Scurry come from?

If organizations systematically eliminate the entry-level positions, development opportunities, and practical experiences through which technical expertise is acquired, they may eventually compromise the mechanism through which that expertise is replenished.

Even if Hem and Haw decide to bring the capability back in-house, the labor market may no longer possess sufficient readily available expertise.

We need to distinguish between three separate risks.

| Risk | What is lost |
|---|---|
| Vendor dependency | The ability to select an alternative provider |
| Organizational dependency | The ability to execute independently |
| Knowledge dependency | The ability to recreate the capability itself |

The third may ultimately be the most difficult to reverse.

##### 5. We need to revisit our existing canon

We previously established:

> An agent's intelligence may be rented. Its business logic, operating state, and institutional knowledge must remain portable.

I think we have uncovered a potential gap in that principle.

We have addressed the portability of the architectural components. We have addressed the portability of the knowledge. We have even established a vendor-exit test.

But **who possesses the expertise to exercise that portability after the organizational transformation is complete?**

A technically portable architecture is of limited practical value if the organization cannot afford to relocate it, cannot operate it independently, or no longer employs anyone capable of doing so.

I would propose the following addition for critical review.

> **Never surrender the capability to replace the capability you rent.**

Let me explain why I say that.

An enterprise must retain sufficient knowledge, expertise, financial capacity, and operational independence to recover from the loss or economic unavailability of any critical external AI capability.

That does not require maintaining a duplicate workforce. It requires demonstrable alternatives proportionate to the consequences of losing access.

##### 6. A new architectural acceptance test

Before approving the elimination of an internal capability, conduct a controlled exercise.

- Remove access to the incumbent AI provider.
- Exclude the personnel whose positions are being eliminated.
- Establish a realistic transition budget.
- Establish the maximum tolerable business interruption.
- Require the remaining organization to restore and validate the critical business function.

If the organization cannot pass that test, management needs to understand precisely what it is surrendering in exchange for the projected savings.

**The people who are leaving cannot be the people who prove that the organization can survive without them.**

##### 7. The fundamental power shift

I think this is the emerging thesis.

> **AI can decentralize the ability to create while centralizing the power to control execution.**

That is a very different architectural problem from the ones we have traditionally been asked to solve.

And it brings us back to your original question.

###### Who is holding my cheese hostage?

Perhaps the more uncomfortable question for the enterprise executive is:

**Did we voluntarily give them our cheese, fire the people who knew how to make it, and agree to rent it back?**

---

I have [recorded your argument and the proposed extension to the vendor-exit test](https://github.com/rgrack-sys/AI_Architecture_Playbook/blob/main/notes/2026-12-15-who-moved-my-cheese.md#who-can-afford-to-say-no) in GitHub. The price multipliers remain hypothetical stress scenarios. The thesis is pending further critical review before promotion to canon.

## 05. The canon decision

### Richard

Lets vet this and add it to canon. I want to keep “Who is holding my cheese hostage?” as the hook and “Never surrender the capability to replace the capability you rent” as the principle.  retain that last question you posed as a counter to my hostage question as well

### Oscar · Progress

I’ll preserve all three lines verbatim, stress-test the principle against cases where keeping a replacement would cost too much, and integrate the result into the Playbook’s existing vendor-exit guidance.

### Oscar · Progress

The review found a limit worth keeping explicit. A business may reasonably choose a unique provider it can’t replace. The canon will distinguish an executive accepting that exposure from evidence that the business can actually leave.

### Oscar · Progress

The independent review found no blocking issues. I verified the exact wording, all 11 updated internal links, and the arithmetic in the shipping and pricing examples. I’ll publish the four files together and check that GitHub matches the reviewed copy.

### Oscar · Reply

**Vetted, accepted into canon, committed and verified in GitHub.**

The following three statements are preserved verbatim as a single teaching unit.

##### The hook

> **Who is holding my cheese hostage?**

##### The counterquestion

> **Did we voluntarily give them our cheese, fire the people who knew how to make it, and agree to rent it back?**

##### The canonical principle

> **Never surrender the capability to replace the capability you rent**

###### Vetting outcome

The principle survived independent critical review and examination against economic theory, NIST guidance, supplier dependency research and established third-party exit practices. [^nist][^cma][^hold][^fsb]

Four qualifications were incorporated into canon.

- **Operational independence** — Demonstrate the ability to sustain essential business outcomes.
- **Retained expertise** — Conduct recovery exercises using the people who will remain.
- **Economic viability** — Demonstrate that the enterprise can finance its exit.
- **Accountability** — Explicitly document unavoidable dependencies and who accepts the resulting exposure.

The 100× and 1,000× price increases remain hypothetical stress scenarios.

The principle extends our existing portable agency doctrine and introduces two separate acceptance exercises for loss of access and loss of affordability.

###### Repository status

- [Canon 03 — Who is holding my cheese hostage?](https://github.com/rgrack-sys/AI_Architecture_Playbook/blob/main/ai-architecture-playbook-canon/canon/03-agentic-architecture-governed-delegation.md#who-is-holding-my-cheese-hostage)
- [Discussion, provenance and critical review](https://github.com/rgrack-sys/AI_Architecture_Playbook/blob/main/notes/2026-12-15-who-moved-my-cheese.md#canon-decision-and-review)
- [GitHub commit eb71fef](https://github.com/rgrack-sys/AI_Architecture_Playbook/commit/eb71fef537ef3ab987b5e61cd4f5a140226dadd2)

All four updated files were verified against GitHub. The working checkout is synchronized with `origin/main`.

**This is now established working canon.**

## 06. The archive request

### Richard

can we save this whole chat to an .md in the overall corpus.   rhe thought patterns in here are important to preserve (not just the canon outcomes)

---

[^book]: Penguin Random House, [*Who Moved My Cheese?* by Spencer Johnson](https://www.penguinrandomhouse.com/books/291680/who-moved-my-cheese-by-spencer-johnson/).
[^summary]: SuperSummary, [*Who Moved My Cheese?* summary and study guide](https://www.supersummary.com/who-moved-my-cheese/summary/).
[^ending]: Runn, [*Who Moved My Cheese?* summary and the closing scene](https://www.runn.io/blog/who-moved-my-cheese-summary).
[^pg]: Dell’Acqua et al., [*The Cybernetic Teammate*](https://www.nber.org/system/files/working_papers/w33641/w33641.pdf#page=2), NBER Working Paper 33641, April 2025.
[^shipping]: Demirer, Musolff and Yang, [*Writing Code vs. Shipping Code*](https://doi.org/10.3386/w35275), NBER Working Paper 35275, September 2026 revision.
[^hold]: Holden and Malani, [*Renegotiation Design by Contract*](https://lawreview.uchicago.edu/online-archive/renegotiation-design-contract), University of Chicago Law Review.
[^cma]: UK Competition and Markets Authority, [*AI Foundation Models technical update report*](https://assets.publishing.service.gov.uk/media/661e5a4c7469198185bd3d62/AI_Foundation_Models_technical_update_report.pdf#page=56), §§3.49–3.55.
[^nist]: NIST, [*Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile*](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf#page=25), GOVERN 6.2.
[^fsb]: Financial Stability Board, [*Enhancing Third-Party Risk Management and Oversight*](https://www.fsb.org/uploads/P041223-1.pdf#page=32), §3.7.
