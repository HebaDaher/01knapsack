# 0/1 Knapsack Visualizer

**An animated, step-by-step visualizer for the 0/1 knapsack problem.** It shows the dynamic-programming table with include/exclude arrows, the traceback, brute-force intuition, and why the greedy value/weight approach can fail.

**Open it:** https://hebadaher.github.io/01knapsack/

## The problem

Given items with weights and values and a knapsack with limited capacity W, choose items (each taken at most once) to maximise the total value without exceeding W.

## Recurrence

```
if wᵢ ≤ w:  K[i, w] = max( K[i−1, w],  vᵢ + K[i−1, w−wᵢ] )
else:       K[i, w] = K[i−1, w]
```

Time and space are O(n·W). Brute force checks all 2ⁿ subsets.

## Features

- **DP visualizer:** fills the table cell by cell with a plain-English explanation of every step, highlighted pseudocode and a step history
- **Traceback:** shows which items were chosen
- **Operation counters:** DP cells processed, comparisons, assignments and traceback steps
- **Greedy intuition:** an animated value/weight sort, plus a counterexample showing why greedy works for *fractional* knapsack but not for 0/1
- **Algorithm comparison:** growth chart of DP vs greedy vs brute force
- **Presets:** Preset A, Preset B and a worst case, or your own items as `weight,value` lines

## Run it locally

It is a single self-contained `index.html`. Open it in any browser.

## Links

- **Repository:** https://github.com/HebaDaher/01knapsack
- **Live demo:** https://hebadaher.github.io/01knapsack/
- **Earlier version (BCS 309 training):** https://github.com/HebaDaher/0-1-knapsack-training-
- **Author:** [Heba Daher](https://github.com/HebaDaher) · Computer Science, Canadian University Dubai

## More projects by Heba

- [VERA](https://github.com/HebaDaher/vera-study): graduation project: verifiable, human-confirmed AI-assisted research data analysis (study tool + prototypes)
- [Square POS Sales](https://github.com/HebaDaher/square-pos-showcase): multi-shop sales and expense platform on Square, with live sync, MFA, an audit trail and 200+ tests
- [Meal Planner & Ingredient Checker](https://github.com/HebaDaher/meal-planner): HCI project: allergen and sugar checking for real packaged food, with usability tracking
- [SheetSender](https://github.com/HebaDaher/sheetsender): hosted web app that sends consented customers email or WhatsApp messages from one Excel file per shop
- [AI Medicine Recommender](https://github.com/HebaDaher/-ai-searching-for-medicine-part2-): Prolog knowledge base + Flask: ranks medicines by how many symptoms they match
- [Independent Set](https://github.com/HebaDaher/independentset): NP-completeness proof and greedy vs brute-force visualizer
- [HCI Study Tool](https://github.com/HebaDaher/hci-study): interactive lessons on business-function analysis and screen design
- [File Transfer Application](https://github.com/HebaDaher/file-transfer-application): TCP client/server for uploading, downloading and listing files
- [Configurable FSM in VHDL](https://github.com/raafehmd/BCS-307-Digital-Systems-Project) (team project, BCS 307 Digital Systems): ROM-driven finite-state-machine core with four controllers. I worked on the vending-machine controller and its testbench, the traffic-light testbench and the configuration ROM
- [StreamVault](https://github.com/HebaDaher/StreamVault) (team project, Database course, Spring 2026): streaming and analytics web app with Java Servlets/JSP, MySQL and MongoDB. Original repository by Sara Ammar
