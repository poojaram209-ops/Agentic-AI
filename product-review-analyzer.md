# Product Review Analyzer (Parallel Agent Workflow)

Takes a single piece of unstructured customer feedback (an app review, support ticket, etc.) and returns a structured, multi-dimensional analysis in one pass — built for speed and completeness.

## What It Does

1. A customer review is pasted into the workflow.
2. The review text is sent to **three independent AI agents at the same time**, not one after another:
   - A **Sentiment agent** classifies the review as Positive, Negative, or Mixed, with a confidence score and reasoning.
   - A **Feature Mentions agent** extracts which specific product features are referenced in the review.
   - A **Complaint Category agent** determines whether the review contains a complaint, classifies its type, and assigns a severity level.
3. A **merge node** waits for all three agents to complete, then combines their outputs into a single structured summary.
4. The final output can optionally be logged automatically to a Google Sheet for tracking review trends over time.

## Key Design Decisions

- Chose a parallel architecture deliberately because the three analyses are independent of each other — sentiment doesn't need to know the complaint category, and vice versa. Running them concurrently instead of sequentially cut the total processing time versus a serial design.
- Set all three analysis agents to zero temperature to keep classification consistent and repeatable across runs.
- Designed the output schema to be structured (fixed fields like `sentiment_score`, `complaint_category`, `severity`) rather than freeform text, so the results are directly usable in downstream reporting or dashboards, not just human-readable.
- Validated the workflow against distinct test cases — a clearly negative review, a clearly positive one, and a mixed review with both praise and criticism — to confirm each agent's classification logic held up across edge cases, not just the obvious case.

## Why This Pattern

This is a parallel/fan-out agent architecture — multiple agents process the same input independently and their results are merged at the end. It's the right pattern whenever you need several independent judgments about the same input and there's no dependency between them, since running them concurrently is strictly faster than chaining them.

## Product Impact

At scale, this workflow lets a team run hundreds of reviews through the same pipeline to surface patterns — which features get praised most, which complaint categories are trending up, and which issues are high-severity — without any manual tagging.
