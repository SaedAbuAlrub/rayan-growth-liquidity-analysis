# Rayan Commercial Supplies — Growth & Liquidity Review

**Project type:** Integrated business analysis simulation  
**Status:** Portfolio case study — simulated company/data, not a real client engagement  
**Tools:** Excel, SQLite/SQL, Power BI, DAX, structured analytical review

## Business problem

Rayan Commercial Supplies is a fictional regional B2B distributor serving restaurants, cafés, hotels, and other hospitality customers. The company had grown rapidly, but management could not explain why cash availability was deteriorating despite strong revenue growth and stable gross margins.

The initial question was:

> **Why is the company growing while cash is disappearing?**

## My role

I treated the case as an end-to-end business investigation rather than a dashboard exercise.

My work included:
- separating stakeholder interpretations from observable evidence;
- framing and testing competing hypotheses;
- analyzing working-capital trends across revenue, receivables, inventory, payables, and cash;
- drilling into customer payment terms and receivables exposure;
- analyzing SKU-level inventory movement and urgent replenishment behavior;
- identifying timing/grain risks in SQL joins and correcting for them;
- quantifying the financial premium created by emergency purchasing;
- building a Power BI management report;
- converting the analysis into prioritized management actions and monitoring controls.

AI assistance was used for iterative query drafting, technical review, and communication refinement. Business logic, joins, definitions, and outputs were manually checked against control totals and the evidence model.

## Key findings

### 1. Growth outpaced working-capital capacity

Revenue increased by approximately **123%**, while cash fell to only **5.8K JOD**.

At the same time:
- Accounts receivable reached **235.9K JOD**
- Inventory reached **224.6K JOD**
- Accounts payable reached **119.2K JOD**

The business was profitable on paper, but more cash was becoming trapped inside receivables and inventory.

![Executive Overview](assets/01_executive_overview.png)

### 2. The customer mix became more cash-intensive

Growth shifted heavily toward hotels and large restaurant groups. These customer groups had materially longer payment terms than the company’s traditional smaller customers, increasing the amount of working capital required to support each unit of revenue.

Large restaurant groups and hotels together represented roughly **72% of July outstanding receivables**.

The evidence showed two simultaneous mechanisms:
- part of the cash pressure was structural because Rayan had deliberately accepted longer payment terms;
- part came from overdue receivables and weak collections/control processes.

![Commercial & Receivables](assets/02_commercial_receivables.png)

### 3. Inventory was both excessive and poorly allocated

Rayan was not simply “holding too much inventory.” It was holding the wrong mix.

**82.5K JOD** of inventory was classified as slow-moving or had recorded no sales in the previous 60 days — approximately **36.7% of total inventory**.

The concentration was strongest in Small Equipment and Hotel Linens, while fast-moving product groups were still generating frequent urgent replenishment events.

The investigation also found inconsistent stock-target logic across warehouses, including verbal sales expectations, supplier minimum order quantities, warehouse judgement, recent stockout memory, and recent sales.

### 4. The cash crisis became an operational amplifier

Urgent replenishments were already occurring before liquidity became critical, so poor planning and allocation existed first.

However, as cash deteriorated, normal purchasing increasingly became delayed by cash approvals and supplier credit constraints.

Across the urgent purchasing records:
- total emergency purchasing premium was approximately **23.25K JOD**;
- approximately **14.86K JOD** of that premium was associated with cash-approval delays or supplier credit holds;
- this represented roughly **63.9%** of the total emergency premium.

This created a reinforcing loop:

> weak planning + longer cash conversion  
> → cash trapped in AR and inventory  
> → liquidity pressure  
> → delayed normal purchasing  
> → more emergency buying  
> → higher purchasing costs  
> → further liquidity pressure

![Inventory & Operations](assets/03_inventory_operations.png)

## Management recommendations

### Immediate stabilization
- Accelerate collection of overdue receivables.
- Review large Net-60/90 customer exposures.
- Protect cash for essential fast-moving inventory and normal supplier purchases.
- Review slow/no-sale inventory for reduction, redeployment, or deferred replenishment.
- Check the other warehouse before emergency purchases and transfer usable stock where practical.

### Structural repair
- Require Finance participation in extended payment-term approvals.
- Create a shared Sales–Operations–Finance demand and cash forecast.
- Replace informal inventory targets with SKU-level reorder and safety-stock rules based on demand, supplier lead time, and MOQ.
- Plan inventory across both warehouses as one network.
- Include working-capital requirements and downside scenarios in future growth decisions.
- Establish a formal collections and customer-credit process.

### Monitoring and decision rules
Management should regularly monitor:
- cash balance / liquidity buffer;
- AR days and overdue AR %;
- Net-60/90 exposure;
- inventory days and stagnant inventory %;
- stockouts and urgent replenishments;
- emergency purchasing premium;
- supplier payment delays and credit holds.

Thresholds should be based on actual operating capacity rather than arbitrary targets. Each threshold should have an owner, trigger, and defined action.

![Management Actions](assets/04_management_actions.png)

## Analytical discipline / limitations

This was a simulation, so the conclusions are only as strong as the available evidence.

Important limitations and controls included:
- Month-end balances were not treated as the same thing as monthly activity.
- July inventory snapshots were not used to infer historical stock levels at earlier urgent-purchase dates.
- Emergency purchasing premiums were described as **associated with** liquidity-related delays rather than being claimed as fully avoidable losses.
- Slow/no-sale inventory was not treated as automatically recoverable cash.
- No arbitrary management thresholds were invented without evidence of the company’s true operating capacity.

## What this project demonstrates

This project demonstrates my ability to:
- structure an ambiguous business problem;
- move from symptoms to evidence-backed mechanisms;
- use SQL and BI tools to investigate rather than merely report;
- identify grain, denominator, and time-context risks;
- connect financial and operational evidence;
- communicate findings to management;
- recommend controls tied directly to the diagnosed failure.
