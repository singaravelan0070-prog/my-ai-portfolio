# 5 – Individual Mini-Project and Reflection

## Project: AI-55 App Review Feature-Request Miner

**AI tools used:** Claude and Groq API (`openai/gpt-oss-120b`) — [TO FILL: add ChatGPT or others if you used them for prompt preparation and development assistance]

## 1. Problem Statement

Product teams receive large volumes of app-store reviews. Reading them manually to find repeated bugs and feature requests is slow. My mini-project provides a Streamlit interface where a user uploads a CSV of reviews and gets sentiment results, categorized feedback, and a product backlog ranked by the number of distinct reviews assigned to each item.

## 2. Prompts and Workflow

I used structured system prompts to define the AI's role, the allowed output values and a strict JSON schema. An example of the refined classification prompt (from `app.py`) is:

```text
You analyze app-store reviews for a product team.
Return valid JSON only. Do not invent reviews or review IDs.
For every supplied review return exactly one classification:
Bug, Feature Request, Praise, or Other.
A review may mention multiple requests. Create a separate item for each
distinct actionable request in that review.
Use a short, stable item_key and concise backlog_title for each actionable
item. Similar requests must use the same item_key and title.
For Praise and Other, use an empty items array.
Do not include counts. Counts are calculated from review IDs by the application.
```

The workflow is:

```mermaid
flowchart TD
    A[User uploads reviews CSV] --> B[Validate columns and data]
    B --> C[Redact username-like handles]
    C --> D[Groq: sentiment from review text only]
    C --> E[Groq: category and backlog items, batches of 20]
    E --> F[Pandas: count distinct review IDs per item]
    F --> G[Prioritized backlog with version and device splits]
    G --> H[Groq: user stories for top 5]
    D --> I[CSV downloads]
    G --> I
```

I also wrote a separate sentiment prompt that tells the model to judge the review text only, not the star rating, and to return a label (Positive, Negative, Neutral), a score from -1.0 to 1.0, a confidence value and a short explanation.

## 3. Implementation and Scripts

The project uses Python, Streamlit, Pandas, Plotly and the Groq API. The key design rule is that the AI classifies and groups, while Pandas calculates all counts. Example from `app.py`:

```python
# Join metadata and count distinct review IDs with pandas, never from LLM output.
enriched = actionable.merge(data, on="review_id", how="inner")
backlog = grouped.agg(request_count=("review_id", "nunique"), ...)
```

Launch command (from the project directory, after installing dependencies):

```bash
streamlit run app.py
```

Other safeguards in the code: required-column and data validation before any AI call, username redaction, batches of 20 reviews, and a fallback that keeps any missing or invalid AI row as category "Other" instead of dropping it.

## 4. Sample Inputs and Expected Outputs

The following are illustrative examples of the expected JSON shape, not recorded live API responses.

| Sample input (review text) | Expected JSON output |
| --- | --- |
| "App crashes every time I open the payment page." | `{"review_id":"REV-0001","category":"Bug","items":[{"item_key":"payment-crash","backlog_title":"Fix payment page crash","request_summary":"App crashes on payment page"}]}` |
| "Please add dark mode." | `{"review_id":"REV-0002","category":"Feature Request","items":[{"item_key":"dark-mode","backlog_title":"Add dark mode","request_summary":"User wants dark mode"}]}` |
| "Love this app, works great!" | `{"review_id":"REV-0003","category":"Praise","items":[]}` |

The application output is a sentiment chart, a category chart, a ranked backlog table, user stories for the top five items, and CSV downloads. Actual backlog items and counts depend on the dataset.

## 5. Test Results and Failure Observations

Record real outcomes only. Suggested rows are below.

| Test | Observation | Status |
| --- | --- | --- |
| Upload `data/app_reviews.csv` (180 reviews) | [TO FILL] | [TO FILL] |
| Upload CSV with a missing column | [TO FILL] | [TO FILL] |
| Upload CSV with duplicate `review_id` | [TO FILL] | [TO FILL] |
| Upload CSV with stars outside 1–5 | [TO FILL] | [TO FILL] |
| Run sentiment analysis | [TO FILL: counts, confidence] | [TO FILL] |
| Run review mining | [TO FILL: top backlog item and count] | [TO FILL] |
| Check three clusters manually | [TO FILL] | [TO FILL] |
| Generate top-5 user stories | [TO FILL] | [TO FILL] |
| Download backlog and assignments CSV | [TO FILL] | [TO FILL] |
| Run without `GROQ_API_KEY` | [TO FILL] | [TO FILL] |

The demo video in the README shows a full run of the application. [TO FILL: add any errors you hit and how you fixed them.]

## 6. Improvement Evidence

| Before | Improvement made or proposed | Evidence / limitation |
| --- | --- | --- |
| Counts could be taken from the LLM | Counts calculated by Pandas from distinct review IDs | Implemented in `build_backlog`; [TO FILL: verify a count by hand] |
| Missing or malformed AI rows could disappear | Missing rows kept as "Other" | Implemented in `analyze_reviews`; [TO FILL: test evidence] |
| Sentiment could be guessed from star ratings | Separate prompt that uses review text only | Implemented; [TO FILL: compare with stars] |
| [TO FILL: one prompt change you made] | [TO FILL] | [TO FILL: re-test result] |

## 7. What AI Did Well

[TO FILL: edit to match your experience.] AI helped me structure the prompts, design the JSON output format, break the app into steps (validate, classify, group, count, export), and understand errors. It also helped prepare the README and documentation.

## 8. Where AI Failed or Had Limitations

[TO FILL: add specific failures you saw.] Limitations visible in the design:

- Similar requests can get different `item_key` values in different batches, so the same issue may appear as two backlog items.
- The username redaction is basic and does not remove every personal identifier.
- Sentiment and category come from separate AI calls, so they can disagree.
- AI grouping can be imperfect, so clusters must be checked manually before use.

## 9. What I Learned

[TO FILL: write in your own words.] Points you can build on: the AI should classify and the code should count; prompts need strict JSON schemas; AI output must be validated; and a working demo does not prove the results are accurate without testing.

## 10. What I Will Do Differently

- Merge similar backlog items across batches.
- Test with real labelled examples and measure accuracy.
- Compare backlog counts directly with the CSV.
- Handle API failures and rate limits with retries.
- Keep API keys outside the repository and use environment variables.
- Record actual test inputs, outputs and screenshots.

## 11. Verification Note

This reflection was prepared from the project's `app.py` and README. Sample outputs are expected examples, not measured results. Items marked [TO FILL] need your real test evidence and your own words before submission.
