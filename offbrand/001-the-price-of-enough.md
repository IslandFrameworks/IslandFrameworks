**OFFBRAND · Research Notes by Island Frameworks**  
Issue 001 · December 30, 2026

# The Price of Enough

**We're starting a newsletter!**

At Island Frameworks, we spend most of our time developing software and researching artificial intelligence. Occasionally, however, we find ourselves exploring questions that have very little to do with either.

We figured we might as well share some of them.

Welcome to **Offbrand**, an occasional newsletter about the things we get curious about, the experiments we run, and what we learn along the way.

For our first issue, we wanted to explore a question that's probably crossed everyone's mind at some point.

## Why is everything so expensive?

Our question started with the price of computer hardware. At Island Frameworks, we spend a lot of time trying to get more useful work out of computers people already own. So when the cost of an upgrade goes up, we have a professional interest in asking why. We also have a very ordinary interest in the answer. We have to buy the stuff.

Imagine trying to assemble 100 computers. You have 100 processors, 100 motherboards, 100 drives and enough memory for 60 machines. Someone offers to double your supply of processors at half the price.

How many more computers can you ship?

**Zero.**

That’s where this investigation began. If the goal is to make a working computer affordable, which investment actually gets another machine onto somebody’s desk? And what changes when the thing people need is a home, a meal or a warm room?

## Part I — The mathematics of a bottleneck

**Four different things can be happening when a price rises.**

First, there’s general inflation. Think of the overall price level across the economy. A familiar way to keep the arithmetic straight is the equation of exchange.

**MV = PY**

M is the money supply, V is the rate at which that money circulates in the spending measure we’re using, P is the corresponding price level, and Y is real output. If nominal spending grows by 6% and real output grows by 2%, the price level rises by about 3.92%. Divide 1.06 by 1.02 and subtract one.

That identity tells us how the numbers fit together. To explain why they moved, we still need to look at borrowing, expectations, production and economic policy. Even a productivity improvement can push in two directions. A cheaper production process can bring costs down today. The promise of higher incomes tomorrow can encourage people to spend before the extra output arrives. [1, 2]

Second, there’s a relative price change. Memory can get more expensive while televisions get cheaper. The average tells you very little about the bill facing someone whose laptop just broke.

Third, there’s a physical bottleneck. High-bandwidth memory used in AI systems requires more wafer input per bit than conventional DRAM. When the two compete for fabrication capacity, a surge in demand from datacentres can reach the price of an ordinary computer. Advanced packaging, transformers and grid connections can each become the next constraint. [3, 4, 6, 7]

Even within memory, the story varies. In its December 29 outlook, TrendForce projected that conventional DRAM contract prices would rise 3–8% in the first quarter of 2027 while NAND flash contract prices would fall 3–8%. Those were forecasts for contracts. What you pay at a store also depends on inventory, product design and how much of the cost gets passed on. [5]

Fourth, there’s market power. If you can switch suppliers easily, a seller has less room to raise its price. If switching means rebuilding your entire system, that’s a different negotiation.

In a simple single-product monopoly model, the interior profit-maximizing price satisfies

**P = MC / (1 − 1/|ε|)**

MC is the cost of producing one more unit. |ε| measures how strongly buyers respond to price and must exceed one for this formula with positive marginal cost. The equation illustrates why alternatives matter. A high price alone can’t tell us how much came from scarce materials and how much came from bargaining power.

## How a 40% demand increase can produce a 62% price increase

Suppose buyers want 40% more of a component at yesterday’s price. Suppliers can provide 10% more at that price. What happens next depends on how easily either side can adjust.

Economists call that responsiveness elasticity. Suppose a 1% price rise prompts suppliers to offer roughly 0.2% more and buyers to request roughly 0.3% less. In a model where those elasticities stay constant, the market clears when

**1.40 × r^(−0.3) = 1.10 × r^(0.2)**

Here r is the new price divided by the old price. Collecting the powers of r gives us

**r = (1.40 / 1.10)² ≈ 1.6198**

A component that cost $100 would cost about $162. That’s an illustrative calculation. We chose the elasticities to see what happens when neither side has much room to move.

The general relationship is easier to reuse in logarithms.

**Δ ln P = (ΔD − ΔS) / (εₛ − εᴅ)**

ΔD and ΔS are the changes in log quantities demanded and supplied at the old price. For this example, they’re ln(1.40) and ln(1.10). The signed demand elasticity is −0.3, so the denominator is 0.5. For curves with changing elasticities, this becomes a local approximation.

There’s a practical consequence here. Qualifying a second supplier, making a component replaceable or giving buyers a workable alternative can soften a price shock even before a new factory opens.

## Find the part that stops the line

Back to our 60 computers. If each machine needs a fixed quantity of every input, the maximum number we can assemble is given by a Leontief production function.

**Q = min(x₁/a₁, x₂/a₂, …, xₙ/aₙ)**

For each part, divide the quantity available by the quantity needed per machine. The smallest answer wins. Round down for complete machines.

If we redesign the software so each computer can do the same job with half the memory, we now have memory for 120. We can still ship only 100. Our bottleneck moved, and suddenly that offer of extra processors is worth revisiting alongside the supply of boards and drives.

Shared inputs make this harder. Suppose a factory supplies both clinics and datacentres. For every input i, the total used by all customers must fit inside what’s available.

**Σⱼ aᵢⱼ qⱼ ≤ xᵢ**

Here aᵢⱼ is how much input i goes into one unit of product j, and qⱼ is the number of units made. The inequality tells us which combinations are physically possible. It leaves us with the uncomfortable question of which orders get filled first.

## Capacity arrives late

An order for a transformer and a working transformer are separated by a fair amount of time. A simple way to keep that delay in the model is

**K(t+1) = (1 − δ)K(t) + I(t−L)**

K is operating capacity, δ is the fraction that wears out each period, and I(t−L) is capacity ordered L periods earlier that comes online during this period. If every producer expands in response to today’s high price, their projects may all arrive after demand has cooled. A delay creates room for overshooting. Whether a cycle develops depends on how firms forecast and invest.

Long-term purchasing agreements can help a supplier justify a new line. Modular expansion can limit the cost of guessing wrong. Meanwhile, repairing existing equipment might put capacity back to work this month.

## Buy the service, not the object

Most of us want a warm room more than we want a kilowatt-hour. The same distinction holds for hardware. We want a calculation finished, a design rendered or a question answered to a particular standard.

**H = S / e**

H is the physical input used over a period, S is useful service delivered and e is service per unit of input. Double efficiency and the same work takes half the input. But what if cheaper computation leads people to run three times as many jobs?

**New input / old input = 3 / 2 = 1.5**

Total use rises 50%. When the extra use is caused by the efficiency gain and exceeds the savings, that’s the backfire case associated with Jevons’ paradox. [8]

How far the service price falls matters. Let η measure how strongly demand responds to a lower service price, and let α measure how strongly that price falls as efficiency improves. Holding other demand drivers fixed, the direct effect is

**d ln H / d ln e = ηα − 1**

Input use rises locally when ηα exceeds one. If doubling memory efficiency barely changes the total cost of a job, you can’t assume the price of running it will halve.

That’s why we’d measure both the resources used per successful job and the total resources used across all jobs. They answer different questions.

## What would count as cheaper?

If hourly compensation rises 4% and output per hour rises 4%, labour cost per unit is unchanged. That’s because unit labour cost is compensation per hour divided by output per hour. Energy, materials and financing can still push the total cost up. And if total costs fall, customers, workers and owners may each get some share of the gain.

For necessities, the number we care about is how much of a household’s income it takes to meet a reasonable minimum.

**B = Σᵢ (pᵢ × qᵢ minimum) / disposable income**

Choose the quantities a household needs, price them where that household can actually shop, and divide by disposable income over the same period. If the basket rises from $1,000 to $1,050 a month while income rises from $2,000 to $2,200, the burden falls from 50% to about 47.7%.

For someone with no income, the ratio is undefined. For someone on a waiting list, a published price may be almost meaningless. We also need to ask what people actually received and how long they waited.

## Part II — We built a miniature economy

We chose six services. Housing, food, energy, transportation, health care and digital access. We gave three income groups the same minimum basket so we could isolate the effect of income. That choice makes comparison easy and leaves out important differences between real families.

We connected the industries through a table of input requirements. Food production uses transport. Transport uses energy. Producing energy requires transport too. To account for these indirect requirements, we used

**x = (I − A)⁻¹ f**

A records the inputs needed per unit of each industry’s output, f is the final order, I is the identity matrix and x gives gross production required throughout the network. We then checked the orders against capacity, available labour and an emissions ceiling. Where the system couldn’t deliver everything, we scaled orders down.

The price equations earlier in this article are separate illustrations. In the simulator, prices respond to input costs, assumed markups and pressure on capacity. We didn’t use the 62% example to predict household bills.

## The test we thought we’d passed

We tried six changes, alone and together. Expand the grid, use energy more efficiently, reduce markups, build housing, automate production and provide a targeted payment funded by an income levy.

Six on-or-off decisions gave us 64 combinations including the baseline. We tried each one in 81 different settings by varying population growth, demand response, how much of the cost saving reached customers and how much projects cost. Every run covered 25 years.

In the pilot’s central setting, the lower-income group needed an average of 85.45% of its disposable income to buy the minimum basket. Improving energy efficiency alone brought that to 83.58%. A targeted payment alone brought it to 80.55%. Together they brought it to 78.78%.

Most of the immediate relief came from moving money between households. We wanted to know who paid for it.

We required the lower-income group’s average burden to fall by at least three percentage points. We allowed the burden on either of the other groups to rise by at most half a percentage point. We also checked supply gaps, programme costs, emissions and whether prices covered variable costs.

The efficiency programme paired with the full payment passed those average checks in all 81 settings.

Then we asked a question we should have asked at the start.

**What happens to the family paying for the work before the savings arrive?**

We applied the half-point protection and the aggregate shortage check every year, keeping the other average tests. The same package passed in zero settings. In year one of the central case, the middle-income group’s burden rose by 0.92 percentage points. The efficiency savings started in year two.

## What changed when we added more detail

For our second round, we let wages respond to labour demand and operating profits affect the following year’s investment. Construction now used labour and other resources that could have gone towards household needs. Each group placed its own orders within its budget.

The original pair still passed 81 times on averages and zero times under annual protection. The size of the gain changed. In the revised central scenario, the lower-income burden averaged 87.49% without the package and 79.06% with it. Switching off the wage response reduced the estimated improvement from 8.43 points to 6.66. That’s a good reason to be cautious about the size of the effect.

Delaying the full payment until year three brought the annual pass count up to 72. But once we required the lower-income group to be no worse off in any year either, that delayed plan failed all 81. The households waiting for help were already paying for the project.

We tried a smaller payment of one model unit in each of the first two years, followed by six a year. That plan cleared the annual burden and aggregate access checks in 48 settings. Then we checked whether any individual income group was going short.

## What happens when you have enough?

Imagine three households that each need 10 units of electricity to comfortably get through the day.

- The first household orders 10.
- The second orders 12.
- The third orders 18.

The electricity provider has 30 units available.

Everyone collectively ordered 40, so the provider decides to give everyone 75% of what they requested. That sounds reasonably fair, right?

Here's what happens.

- Household A needs 10 and receives 7.5.
- Household B needs 10 and receives 9.
- Household C needs 10 and receives 13.5.

Two households don't have enough electricity, despite there being enough electricity for everyone.

Now imagine the provider fulfilled everyone's basic needs before distributing anything extra.

Everyone gets 10.

We haven't generated a single additional unit of electricity, yet we've eliminated the shortage experienced by those households.

That little example captures what went wrong in our simulated economy.

In year one of the central case, the phased payment brought the lower-income group’s basket cost down from 85.37% to 85.00% of disposable income. Yet its biggest shortfall across the six services grew from 3.78% to 4.35% of what it needed. Every service had enough total output to cover the population’s minimum.

We ran the same experiment twice. In one version we filled the same fraction of each group’s order for a given service. In the other, we filled affordable minimum orders first and then distributed any extras. We applied each rule to its own comparison economy too.

We added one final test. No group’s worst service shortfall could increase in any year relative to its baseline.

**Proportional distribution. The phased plan passed in 0 of 81 settings.**

**Minimum orders first. The same plan passed in 48 of 81 settings.**

The other 33 cases are worth a closer look. None showed a worsening of any group’s largest service gap. All crossed our half-point burden limit for the other income groups. The largest increase in each case was about 0.57 percentage points.

Who decided that 0.50 was acceptable and 0.57 wasn’t? We did. That choice belongs out in the open.

## How much confidence should we put in this?

Round two covered 64 original packages plus four payment schedules, each tested in 81 settings under two distribution rules. That’s 68 × 81 × 2 = **11,016 evaluations**. The two distribution rules share production paths by design. In this model, changing who receives the output has no administrative cost and doesn’t change what people order next year.

We introduced the priority test after seeing the household shortfalls. The 48 passes tell us how often this particular plan cleared our chosen rules in our grid. They give us no probability of success in Canada.

We also tried a separate reality check using Statistics Canada’s annual food, shelter and transportation price indexes. From 2021–2023 data, we compared carrying the 2023 level forward with extending the earlier growth trend into 2024 and 2025. Across just six comparisons, the simple unchanged-price benchmark had a lower average absolute percentage error, 4.21% versus 5.59%. The trend did better for shelter. [9]

That small exercise tested two forecasting shortcuts. The policy simulator still needs independent calibration and validation. It leaves out borrowing, firm failures and the differences between households within each group. A priority rule also does little for someone who can’t afford to place a minimum order at all.

## Part III — The philosophy of enough

**A price is a relation, not a soul.**

The same memory chip can be cheap in a glut, priceless during a shortage and worthless after a design change. The chip didn’t acquire a new essence. The relations around it changed.

A price can tell us something about scarcity. It can also reflect bargaining power, geography, law, time and the alternatives available to each side. A clinic with an urgent need and a student with an empty bank account can both disappear from an order book. One found another supplier. The other simply went without. Looking at sales alone, how would we tell the difference?

## Demand is not the enemy

A person who wants a faster computer might be trying to run a business. Someone asking for more electricity might be heating a poorly insulated home. We can respond to the second person by asking them to turn down the thermostat, increasing generation, insulating the house or helping them move somewhere suitable.

Those choices have very different costs. They also give the household very different amounts of control over its life.

The question we find most useful is what the person was trying to accomplish in the first place.

## Enough is an engineering specification

Enough memory for which task? Enough housing within what distance of work? Enough electricity to heat what kind of home, through what kind of winter? How long can a clinic wait for a replacement part before patients miss appointments?

Every answer puts a different requirement on the system we’re building. A household with medical equipment may need more electricity and much greater reliability than the family next door. Our three identical minimum orders are a convenient teaching example. Turn them into a rule for real families and the first thing you’d need is a way to challenge that rule.

We’d put survival and dignity first, followed by the tools people need to participate in society. Comfort, personal expression and status goods raise different questions. We see a stronger case for protecting access to basic computing than for guaranteeing everyone the fastest graphics card. Where to draw that line is a public decision.

## Abundance is different from excess

A library can make a book widely available with far fewer copies than there are readers. It can also have a six-month waiting list for the book everyone needs this week. The number of books in the building tells us very little about which experience a reader will have.

That distinction matters to software developers. A computer someone already owns might be perfectly capable of doing a job once we remove an unnecessary memory requirement. Extending its useful life by two years could mean more to its owner than a higher score on a benchmark.

There’s a limit to that argument too. If the machine is already doing everything it can, telling the owner to keep optimizing is a way of ignoring a real shortage. Sometimes we do need to build more.

## Who pays while we wait?

Imagine a landlord owns the building, a tenant pays the electricity bill and better insulation would save money over ten winters. The landlord has to pay for the work. The tenant gets the immediate savings. The tenant might move next spring.

The engineering calculation can be right and the project can still go nowhere.

Now imagine offering the tenant a rebate after the work is complete. Who pays the contractor on Friday? Who has permission to open the walls? Who keeps the savings if the rent changes?

These are the questions our annual test brought us back to. A household lives through each month of an investment plan. It never gets to live in the 25-year average.

## What we’d try in practice

**For a city approving housing.** Pick one stalled project and trace it from application to occupancy. Count the days lost to design changes, financing, water connections, inspections and shortages of trades. If the water connection is holding up the entire street, measure how many homes a new connection would unlock, what it costs and how soon people could move in. Check whether the next constraint is already close behind.

**For a government responding to a price shock.** Separate immediate relief from capacity expansion. A targeted payment can help someone meet a bill this winter. If supply is fixed, some of the payment may flow through to higher prices. Track the amount households actually retain. Where a price ceiling creates excess demand, make the allocation rule explicit. Who gets served first, how long do people wait, and who can appeal?

**For a company buying equipment.** Before approving a fleet replacement, take one job that fails on the oldest machine you still support. Measure peak memory, runtime, energy and the quality of the result. Change one thing. Try batching work differently, avoiding duplicate computations or using a smaller model for easier requests. Run the same job again. Then count how many machines can now finish it acceptably and what it cost to get there.

**For a household or community.** Compare the cost of keeping a device working over its useful life with the cost of replacing it. A repair café, a loan programme or a shared workshop can make occasional tools accessible to more people. That only works if parts are available and somebody has the time and skills to maintain them. A household shopping carefully can’t fix a global memory shortage on its own.

**For anyone proposing a solution.** Write down the service people need, what limits it today, who pays up front, when the first benefit arrives and what result would make you abandon the plan. Track prices, waiting time, unmet need, quality and environmental cost side by side. Check the worst year as well as the average.

## Make scarcity boring

We started out wondering why computer hardware was getting expensive. We ended up wondering how often we count the things we produce without checking whether people can use them.

For our own work at Island Frameworks, there’s a simple test. If we say we’ve made a piece of software more efficient, can somebody now do something useful on a computer they already own that they couldn’t do yesterday? Can they do it reliably, at the same quality, without quietly moving the cost to a server somewhere else?

That’s a question we can put to a test bench.

The broader ambition is to make the foundations of everyday life wonderfully boring. Boring grid connections. Boring housing approvals. Boring food logistics. A replacement part that arrives when you need it. A computer that still does its job next year.

When the foundations are boring, people get to spend more of their time deciding what to build on top of them.

**If you could remove one bottleneck in your community, which one would you start with, and how would you know it worked?**

Thanks for reading the first issue of Offbrand!

*Island Frameworks — Independent Research & Software Development*

[Explore Offbrand on GitHub](https://github.com/IslandFrameworks/IslandFrameworks/tree/main/offbrand)

## Sources and further reading

[1] [Ambrosino, Chan and Tenreyro, Productivity and inflation dynamics, Bank of England Working Paper 1201 (2026)](https://www.bankofengland.co.uk/working-paper/2026/productivity-and-inflation-dynamics)

[2] [Federal Reserve Bank of St. Louis, How Does Productivity Affect Inflation, Jobs and Pay? (2026)](https://www.stlouisfed.org/open-vault/2026/aug/role-productivity-inflation-jobs-pay)

[3] [TrendForce, Diverging memory market outlook, July 30, 2026](https://www.trendforce.com/presscenter/news/20260730-13158.html)

[4] [TrendForce, AI server demand and memory contract prices, September 30, 2026](https://www.trendforce.com/presscenter/news/20260930-13258.html)

[5] [TrendForce, First-quarter 2027 DRAM and NAND outlook, December 29, 2026](https://www.trendforce.com/presscenter/news/20261229-13376.html)

[6] [International Energy Agency, Energy and AI (2025)](https://www.iea.org/reports/energy-and-ai/executive-summary)

[7] [Deloitte Insights, Leading-edge chip shortage, TMT Predictions 2027](https://www.deloitte.com/us/en/insights/industry/technology/technology-media-and-telecom-predictions/2027/advanced-node-chip-shortage.html)

[8] [Sorrell and Dimitropoulos, The rebound effect, Ecological Economics (2008)](https://doi.org/10.1016/j.ecolecon.2007.08.013)

[9] [Statistics Canada, Annual average Consumer Price Index, table 18-10-0005-01](https://doi.org/10.25318/1810000501-eng)
