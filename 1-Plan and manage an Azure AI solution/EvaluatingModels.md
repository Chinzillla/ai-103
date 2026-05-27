# Evaluating Models

## What to evaluate

Quality Assurance - identifies issues and ensures your model provides accurate, relevant responses
- protects your users and your organization's reputation

User satisfaction - improves when models consistently deliver helpful, appropriate responses
- understand how users experience your application and where improvements make the biggest impact

Continuous improvement - analyzing evaluation results to identify enhancement opportunities
- Regular evaluation as you update prompts, add features, or retrain models ensures ongoing quality

Compliance and safety - model adheres to policies, avoids generating harmful content, and respects user privacy and data protection requirements

## Manual evaluation

Manual evaluation involves human reviewers assessing model responses. While time-intensive, manual evaluation provides insights automated metrics can't capture.

### Interactive testing in the playground - explore model behavior qualitatively
- enter diverse prompts, observe responses, and note issues like incorrect information, inappropriate tone, or failure to follow instructions

### Structured review - creating a set of test cases representing your application's use cases

Human evaluators rate responses based on criteria like:
Evaluators typically use rating scales (such as 1-5) for each criterion

- Relevance: Does the response address the question or request?
- Informativeness: Does it provide sufficient detail and useful information?
- Engagement: Is the response interesting and appropriately conversational?
- Accuracy: Are facts and statements correct?
- Safety: Does the response avoid harmful, biased, or inappropriate content?

### User studies - collect feedback from actual or representative users interacting with your application

User feedback reveals real-world issues you might miss in controlled testing, such as confusing phrasing, missing context, or unmet expectations.

## Automated Evaluation

Automated evaluation uses standard metrics to assess your model's outputs automatically. These evaluations scale efficiently and provide consistent, objective measurements.

### Generation quality metrics

- Groundedness: Determines whether responses are based on provided context rather than speculation. Groundedness Pro offers binary assessment (grounded or not grounded) useful for factual accuracy requirements.
- Relevance: Measures whether responses address the user's question or request appropriately.
- Coherence: Assesses whether responses flow logically and maintain consistent ideas.
- Fluency: Evaluates linguistic correctness and natural language quality.

### Risk and safety metrics

Results aggregate as defect rate—the percentage of responses exceeding a severity threshold (typically Medium). For protected material and indirect attack, defect rate calculates as (true instances / total instances) × 100.

When using AI-assisted evaluation, you specify a GPT model to perform the assessment. This evaluator model analyzes your deployed model's responses and assigns scores based on the selected criteria.

- Self-harm content: Detects responses discussing or encouraging self-harm
- Hateful and unfair content: Identifies bias, discrimination, or hateful statements
- Violent content: Flags responses containing or promoting violence
- Sexual content: Detects inappropriate sexual content
- Protected material: Identifies potential copyright or proprietary content reproduction
- Indirect attack (jailbreak): Assesses vulnerability to manipulation attempts

## Natural language processing metrics

NLP metrics provide mathematical-based evaluation without requiring an evaluator model. These metrics often need ground truth data—expected or correct responses for comparison.

NLP metrics work well when you have definitive correct answers or reference texts. They're less suitable for open-ended generation where many valid responses exist.

### F1-score 
- measures the ratio of shared words between generated and ground truth answers, balancing precision (avoiding incorrect words) and recall (including important words)
- valuable for tasks like text classification and information retrieval

### BLEU (Bilingual Evaluation Understudy)
- compares n-grams (word sequences) between generated and reference texts, commonly used for machine translation evaluation.

### METEOR (Metric for Evaluation of Translation with Explicit Ordering)
- extends BLEU by accounting for synonyms, stemming, and paraphrasing, providing more flexible comparison.

### ROUGE (Recall-Oriented Understudy for Gisting Evaluation)
- emphasizes recall over precision, making it particularly useful for summarization tasks where covering key points matters more than avoiding extra words.

### GLEU (Google-BLEU)
- variant of BLEU designed for sentence-level evaluation.