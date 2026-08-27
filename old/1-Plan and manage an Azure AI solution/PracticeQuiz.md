# Practice Quiz: Plan and Manage an Azure AI Solution

Use this file in layers:

1. Try the flashcards out loud.
2. Do the multiple choice and multiple select without looking at the key.
3. Finish with the scenario questions in your own words.
4. Revisit any topic you missed in your source notes.

## Part 1: Flashcards

1. Q: What does `temperature` mainly control?
   A: How deterministic versus creative the response is.

2. Q: What is the main tradeoff of a high `temperature`?
   A: More creativity, but more hallucinations and inconsistency.

3. Q: What does `top-p` control?
   A: How wide the pool of likely next tokens is when generating text.

4. Q: What is the main effect of a low `top-p` value?
   A: It restricts the model to more likely token choices and makes output more stable.

5. Q: What does `max tokens` control?
   A: The maximum response length.

6. Q: What is the risk of setting `max tokens` too low?
   A: The response may get cut off.

7. Q: What three deployment details do you need after deploying a model?
   A: Endpoint URL, authentication key or token, and deployment name.

8. Q: Which authentication method is recommended for production?
   A: Microsoft Entra ID authentication.

9. Q: What is the deployment name used for?
   A: Routing API requests to the specific deployed model.

10. Q: What is one key benefit of manual evaluation?
    A: Humans can catch issues automated metrics may miss.

11. Q: Name three common manual evaluation criteria.
    A: Relevance, informativeness, engagement, accuracy, or safety.

12. Q: What is groundedness measuring?
    A: Whether the response is based on provided context instead of speculation.

13. Q: What does coherence measure?
    A: Whether the response flows logically and keeps ideas consistent.

14. Q: What does fluency measure?
    A: Linguistic correctness and natural language quality.

15. Q: What does defect rate represent in safety evaluation?
    A: The percentage of responses that exceed a severity threshold.

16. Q: When are NLP metrics especially useful?
    A: When you have ground truth or reference answers to compare against.

17. Q: Which metric balances precision and recall using shared words?
    A: F1-score.

18. Q: Which metric is especially useful for summarization because it emphasizes recall?
    A: ROUGE.

19. Q: What is the main value of the model leaderboard and benchmarks?
    A: They help identify top-performing models for specific metrics or scenarios.

20. Q: What does TTFT mean?
    A: Time to first token.

## Part 2: Multiple Choice

1. You need the most repeatable output for a coding workflow. Which setting change best supports that?
   A. Increase temperature
   B. Lower temperature
   C. Increase max tokens only
   D. Raise top-p as high as possible

2. Which setting most directly controls how long a model's response can be?
   A. Temperature
   B. Top-p
   C. Max tokens
   D. Groundedness

3. Which item is used in API requests to target a specific deployed model?
   A. Model leaderboard
   B. Deployment name
   C. Latency P95
   D. Evaluator catalog

4. Which evaluation method is most likely to catch confusing tone or unmet user expectations?
   A. User studies
   B. BLEU
   C. F1-score
   D. TTPS

5. Which metric checks whether a response is based on supplied context rather than made up?
   A. Fluency
   B. Groundedness
   C. Latency mean
   D. ROUGE

6. Which metric is most associated with summarization tasks?
   A. ROUGE
   B. TTFT
   C. ASR
   D. MBPP+

7. Which deployment type is described as best for large asynchronous jobs within 24 hours at lower cost?
   A. Global Standard
   B. Standard
   C. Global Batch
   D. Regional Provisioned

8. Which deployment type is the best match when data must stay inside a defined US or EU data zone?
   A. Global Standard
   B. Data Zone Standard
   C. Developer
   D. Global Batch

9. Which benchmark area focuses on latency, TTFT, and tokens per second?
   A. Safety benchmarks
   B. Quality benchmarks
   C. Cost benchmarks
   D. Performance benchmarks

10. Which statement about Microsoft Foundry evaluations is correct?
    A. Evaluations only work with agents
    B. Evaluations can be based on a model, agent, or dataset
    C. Evaluations require only synthetic data
    D. Evaluation jobs return results immediately and synchronously

## Part 3: Multiple Select

Choose all that apply.

1. Why do teams evaluate models?
   A. Quality assurance
   B. User satisfaction
   C. Continuous improvement
   D. Compliance and safety
   E. To eliminate all need for human review forever

2. Which are manual evaluation approaches from your notes?
   A. Interactive testing in the playground
   B. Structured review
   C. User studies
   D. Latency P99
   E. Generated tokens per second

3. Which are generation quality metrics?
   A. Groundedness
   B. Relevance
   C. Coherence
   D. Fluency
   E. WMDP

4. Which are safety or risk evaluation areas?
   A. Self-harm content
   B. Hateful and unfair content
   C. Violent content
   D. Sexual content
   E. Protected material
   F. Indirect attack

5. Which options can provide test data for a model or agent evaluation job?
   A. Upload new dataset
   B. Use existing dataset
   C. Generate synthetic dataset
   D. Use latency P50 as a dataset

6. Which benchmark or metric interpretations are correct?
   A. Lower ASR indicates safer behavior
   B. Higher WMDP score indicates more dangerous knowledge
   C. Lower estimated cost indicates more cost-effective models
   D. Higher TTFT means users get the first token faster

## Part 4: Scenario Questions

Answer these without looking back at the notes.

1. Your app gives inconsistent answers to the same prompt. Which model parameters would you review first, and why?

2. You are wiring a deployed model into an application. What are the three key deployment details you must collect before coding?

3. A team wants evaluation results that scale across many test cases but still include objective scoring. What kind of evaluation should they use, and what is one limitation?

4. You are building a factual question-answering app that must stay grounded in provided documents. Which metric matters most, and why?

5. Your organization needs high throughput with reserved capacity inside a specific compliance boundary. Which deployment family should you think about first?

6. You do not have a real test dataset yet, but you still want to start evaluating a model in Microsoft Foundry. What option is available?

7. A model scores well on quality but has concerning safety results. Name two practical next steps from your notes.

8. You are comparing two models. One is cheaper, the other is faster to first token and has better reasoning benchmarks. What benchmark categories are you comparing?

## Part 5: Answer Key

### Multiple Choice Answers

1. `B`
   Reason: Lower temperature makes output more deterministic.

2. `C`
   Reason: `max tokens` sets the response length ceiling.

3. `B`
   Reason: The deployment name routes requests to the specific deployed model.

4. `A`
   Reason: User studies reveal real-world experience issues that pure metrics may miss.

5. `B`
   Reason: Groundedness checks whether the answer is based on provided context.

6. `A`
   Reason: ROUGE emphasizes recall and is especially useful for summarization.

7. `C`
   Reason: Global Batch is for large async jobs with a lower-cost batch model.

8. `B`
   Reason: Data Zone Standard is the pay-per-token option tied to a specific data zone.

9. `D`
   Reason: Those are performance metrics.

10. `B`
    Reason: Evaluations can be based on a model, agent, or dataset.

### Multiple Select Answers

1. `A, B, C, D`

2. `A, B, C`

3. `A, B, C, D`

4. `A, B, C, D, E, F`

5. `A, B, C`

6. `A, B, C`
   Reason: Higher TTFT is worse, not better.

## Part 6: Fast Recall Drill

Say the answer in one sentence each:

1. Temperature versus top-p
2. Manual versus automated evaluation
3. Groundedness versus relevance
4. Global Standard versus Standard
5. Batch versus Provisioned
6. Quality benchmarks versus safety benchmarks
7. Latency versus throughput
8. F1-score versus ROUGE

## Part 7: Common Exam Traps

- Mixing up `temperature` and `top-p`
- Forgetting that deployment name is required in requests
- Assuming automated metrics replace all human review
- Confusing groundedness with general response quality
- Mixing up quality, safety, cost, and performance benchmarks
- Forgetting that synthetic datasets can be used to start evaluations
- Treating lower safety defect rates and lower ASR as bad when they are usually better
