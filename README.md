# Pulse — Independent Redbird-inspired product concept
Prepared for Suchi Patel's Product Manager application. Not affiliated with Redbird. Synthetic data only.

## 90-second walkthrough
1. Analytics workspace: compare two signup cohorts and filter by acquisition channel.
2. Workflow builder: inspect collect → clean → join → analyze → report. Edit alert threshold and rerun.
3. Inject schema drift: verify stale data is explicitly marked and last successful result preserved; restore schema.
4. Data quality: inspect exclusions; export the actually computed joined CSV.
5. Ask the data: try the built-in questions; unsupported questions are declined. No live LLM.
6. Weekly report: download a report computed from the current segment and last successful run.
7. PM case study: discovery questions, roadmap, acceptance criteria, proposed metrics, onboarding.

## Research
- https://www.redbird.io/solutions/product/
- https://www.redbird.io/
- https://docs.redbird.io/docs/transform-and-analyze-your-data

Redbird already supports these analytical workflows. This is a fictional customer solution demonstrating a proposed application rather than a redesign. No real data, integrations, predictions, or measured ROI. The dataset is generated deterministically in JavaScript. The conversational interface uses supported question patterns and actual calculated results rather than a live AI model. Schema drift is a simulation. All data stays in the browser.

## Deploy
Open index.html locally or publish to GitHub Pages from main / root. No dependencies.
Run node test-workflow.cjs for a lightweight mocked-DOM logic test.
