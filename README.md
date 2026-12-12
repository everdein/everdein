# Matthew Clark

![There’s sophistication in simplicity. — Matthew Clark](assets/dark-modern/banner-thumbnail.png?v=20261024-simplicity)

**Senior Software Engineer | Application & Data Architecture | Technical Leadership**

[Portfolio](https://everdein.github.io/portfolio/) · [Résumé](https://everdein.github.io/portfolio/resume/) · [LinkedIn](https://www.linkedin.com/in/everdein/)

I build applications and the data systems behind them. One question I like to ask during design reviews is *what happens if we do this twice?*

## Current Work at PBK

I've been a **Senior Software Engineer at PBK** since September 2026. I independently designed and built the initial enterprise data foundation in Microsoft Fabric.

I kept a history of raw inputs from multiple sources in Bronze, cleaned the data in Silver and stored a history of curated records in Gold for applications to use. That lets me rerun transformations from the original inputs. Idempotent writes keep retries from adding duplicate records.

[Read about recovery and reconciliation](https://everdein.github.io/portfolio/work/enterprise-data/#operations)

I also work with business and engineering teams on application reviews and technical handoffs. An AI-assisted document review workflow to flag missing project data is in progress.

## Professional Impact

I joined **State Farm** as a Software Engineer in June 2021 and served as Lead Software Engineer from September 2023 through September 2026. During my time there, I owned frontend architecture for two customer-facing applications and supported a six-engineer team through design reviews, pairing and mentoring.

- I built a 45-page engineering knowledge base. Other engineers extended the patterns I created with dashboards and automated reports.
- I organized automated checks into six CI gates so engineers could isolate failures, including browser and accessibility issues.
- The transaction workflows I led supported 1,404 submissions across 1,174 policies during a measured 30-day production period.

## Two independent projects you can inspect

### [Pay Period Planner](https://github.com/everdein/pay-period-planner)

What if two tabs save different versions of a household plan? The Spring Boot API checks the workspace version in PostgreSQL. When a save conflicts, the React interface keeps the draft visible so the user can decide what to do next.

Saving the whole plan keeps the cash-flow projection consistent. The tradeoff is that even edits to different parts of the plan can conflict. The project runs locally with synthetic household data.

[![Pay Period Planner case study](assets/dark-modern/pay-period-planner-thumbnail.png)](https://everdein.github.io/portfolio/work/pay-period-planner/)

[See the save sequence](https://everdein.github.io/portfolio/work/pay-period-planner/#system) · [Inspect the test evidence](https://github.com/everdein/pay-period-planner/blob/main/docs/engineering-evidence.md)

### [DSA Dojo](https://everdein.github.io/dsa-dojo/)

Try **Find Largest** with `-4, 8, 8, 3`. Step forward to the second `8`, then rewind. What changed when the algorithm encountered a tie?

Each step comes from a stored execution trace, so the code highlight, narration and visualization move together. Keeping those snapshots in memory lets one player handle 55 lessons across 20 topics.

[![DSA Dojo live application](assets/dark-modern/dsa-dojo-thumbnail.png)](https://everdein.github.io/dsa-dojo/)

[Open the studio](https://everdein.github.io/dsa-dojo/studio) · [Read the source](https://github.com/everdein/dsa-dojo) · [Explore the architecture](https://github.com/everdein/dsa-dojo/blob/main/docs/studio-architecture.md)

I designed and built both projects with AI-assisted programming. I make the architecture decisions and review the implementation and tests.

## Explore more

<a href="https://everdein.github.io/portfolio/"><img src="assets/dark-modern/portfolio-thumbnail.png" width="31%" alt="Engineering portfolio"></a>
<a href="https://everdein.github.io/portfolio/resume/"><img src="assets/dark-modern/resume-thumbnail.png" width="31%" alt="Résumé"></a>
<a href="https://www.goodreads.com/everdein"><img src="assets/dark-modern/goodreads-thumbnail.png" width="31%" alt="Goodreads bookshelf"></a>

[Email me](mailto:everdein@gmail.com) · [See what I'm reading](https://www.goodreads.com/everdein)
