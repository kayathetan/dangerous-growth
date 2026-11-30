# Business: unit economics, pricing, go-to-market and experiments

Grades as in SKILL.md. Most items here are Practitioner tools: rules of thumb used by operators and investors, not lab findings. Treat thresholds as starting points, not laws.

## 1. Which framework answers which business question

| Business question | Start with |
| --- | --- |
| Is this business working? | Cohort retention curve, then unit economics (section 2) |
| Where should the next dollar or hour go? | CAC and payback by channel; incrementality tests (marketing.md) |
| Why did a metric move? | Analysis of Competing Hypotheses (intelligence.md) |
| What should we charge? | Pricing research (section 3), then A/B test |
| Who exactly is the customer and why do they buy? | Jobs to Be Done switch interviews with the cognitive interview method |
| How do we stand out? | Positioning (section 4), category entry points, distinctive assets |
| Should we launch, raise prices, enter a channel? | Pre-mortem, key assumptions check, indicators set in advance |
| Is this result real? | Experiment design (section 5) |
| Could this decision kill us? | Ruin avoidance and reversibility (intelligence.md) |

## 2. Unit economics

| Metric | Definition | Rule of thumb | Grade |
| --- | --- | --- | --- |
| CAC (customer acquisition cost) | Total acquisition spend for a channel ÷ new customers from it | Measure per channel, using incremental customers, not attributed ones | Practitioner |
| Blended vs paid CAC | Blended includes organic; paid includes only paid-driven customers | Never judge paid channels on blended CAC; it hides poor paid performance | Practitioner |
| Gross margin | (Revenue − direct costs, including compute and payment fees) ÷ revenue | Include AI inference and storage costs per customer | Practitioner |
| LTV (lifetime value) | Average monthly gross profit per customer ÷ monthly churn rate | Use gross profit, not revenue; use cohort churn, not one month's | Practitioner |
| LTV:CAC | LTV ÷ CAC | About 3:1 is a common healthy benchmark; far above it can mean underinvesting in growth | Practitioner |
| Payback period | CAC ÷ monthly gross profit per customer | Under 12 months is common for subscriptions; for a bootstrapped founder, shorter is safer | Practitioner |
| Net revenue retention | Revenue this period from last period's customers ÷ last period's revenue | Above 100% means existing customers grow revenue on their own | Practitioner |
| Contribution margin by channel | Revenue minus all variable costs from a channel | Kill channels with negative contribution after a fair test | Practitioner |

**Retention compounding:** small churn improvements have outsized effects. Expected customer lifetime is roughly 1 ÷ churn, so cutting monthly churn from 10% to 8% raises lifetime from 10 to 12.5 months (+25%). (Solid maths)

**Cohort curves:** plot the share of each signup cohort still active by month. A curve that flattens means a core of retained users and a real product. A curve that keeps falling toward zero means acquisition is filling a leaking bucket; fix retention before scaling spend. (Practitioner)

## 3. Pricing strategy

| Tool | How it works | Grade |
| --- | --- | --- |
| Value-based pricing | Price from the value to the customer and the next-best alternative, not from cost | Practitioner |
| Van Westendorp price sensitivity | Ask at what price the product is too cheap to trust, a bargain, getting expensive, too expensive. The overlaps suggest an acceptable range | Practitioner |
| Gabor-Granger | Ask willingness to buy at a sequence of prices to estimate a demand curve | Practitioner |
| Survey vs behaviour | Stated willingness to pay overstates real behaviour; confirm with live price tests | Solid |
| Price tests | Test prices on new visitors only, with enough sample per arm; never show different prices to the same person | Practitioner |
| Good-better-best tiers | Three tiers with the target in the middle; use compromise and anchoring effects (marketing.md) | Decent |
| Price increases | Grandfather existing customers or give notice; raise for new customers first; explain the added value | Practitioner |
| Discounting | Habitual discounts train customers to wait and anchor value lower; prefer time-limited, reason-based offers | Practitioner |
| Annual plans | Improve cash flow and retention; offer an honest discount for commitment | Practitioner |
| Free trials vs freemium | Trials create urgency and work when value shows quickly; freemium works when free users create distribution or network value | Practitioner |

## 4. Go-to-market

| Principle | Rule | Grade |
| --- | --- | --- |
| Positioning (Dunford, *Obviously Awesome*) | Define competitive alternatives, unique attributes, the value they enable, the customers who care most, and the market category that makes the value obvious | Practitioner |
| Category design (Play Bigger) | Sometimes the winning move is to name and define a new category rather than compete in an existing one | Theory |
| Channel concentration | Most startups grow mainly through one or two channels. Test several cheaply, then concentrate on the one that works | Practitioner |
| Channel-product fit | The product's price, complexity and audience must suit the channel; low-price consumer products cannot support expensive sales | Practitioner |
| Founder-led sales | Early on, founders selling directly learn objections and language faster than any agency | Practitioner |
| Distribution moats | Owned audiences, communities and content compound and are hard to copy | Practitioner |
| Referral loops | Two-sided rewards (both people benefit) usually outperform one-sided; the product must be worth recommending first | Practitioner |
| Partnerships | Partner where both sides grow (positive-sum); identify each partner's motivation (MICE) | Practitioner |
| Business-to-business buying | Buying involves several stakeholders with different jobs; map them, address each one's risk | Practitioner |

## 5. Experiment design

| Rule | Why | Grade |
| --- | --- | --- |
| Decide the metric, minimum detectable effect and sample size before starting | Prevents fishing for a result afterwards | Solid |
| Rough sample size per arm for a conversion test ≈ 16 × p(1 − p) ÷ d², where p is the baseline rate and d the absolute change you want to detect (80% power, 5% significance) | Small changes need large samples; a 3% to 3.6% lift needs about 13,000 visitors per arm | Solid |
| Do not peek and stop early | Stopping when results look good inflates false positives dramatically | Solid |
| Run full weekly cycles | Weekday and weekend behaviour differ | Practitioner |
| One primary metric, a few guardrail metrics | Prevents trading a short-term win for long-term damage (for example, conversion up, refunds up) | Practitioner |
| Small businesses: test big changes | With little traffic, only large effects are detectable; test bold variants, not button colours | Practitioner |
| Holdouts for retention and brand | Long-term effects need long-running holdout groups | Practitioner |
| Pre-register in a decision log | Write the prediction, the result and what changed; review quarterly to calibrate | Practitioner |

## 6. Founder decision hygiene

- **Reversible decisions fast, irreversible decisions slow.** Most product and marketing choices can be undone. (Practitioner)
- **Kill criteria in advance.** For every new initiative, write what result by what date ends it. Sunk costs make stopping hard later. (Solid, sunk-cost research)
- **Base rates first.** Before forecasting a launch, look at how similar launches went. (Solid)
- **Focus.** Each extra priority dilutes the others; keep two at most. (Practitioner)
- **Survive first.** Avoid any decision with a meaningful chance of ending the company. (Solid maths)
