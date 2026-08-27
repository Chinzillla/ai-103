# Creating comprehensive evaluations

The Microsoft Foundry portal's Evaluation feature lets you run systematic evaluations using test datasets and multiple metrics simultaneously.

You can base your evaluation on one of the following:

- Model: Evaluate a deployed model with prompts you specify. The system generates outputs during evaluation.
- Agent: Evaluate an agent's responses with user-defined prompts.
- Dataset: Evaluate pre-generated outputs already present in your test dataset.

When evaluating a model or agent, you need a dataset to provide inputs for assessment. You have three options:

- Upload new dataset: Provide a CSV or JSONL file containing test cases from your local storage.
- Use existing dataset: Select from datasets you've previously uploaded to your project.
- Generate synthetic dataset: If you lack test data, the system can generate sample data based on a topic description you provide. You specify the resource to generate data, the number of rows, and a prompt describing the desired data. You can also upload files to improve relevance to your specific task.

After you configure the metrics you want to calcualte, the evaluation job will take some time to run async.

## Review evaluation results

When evaluation completes, the results show aggregate scores for the metrics you selected and details of each test prompt.

![alt text](image.png)

## Evaluator Catalog

The Evaluator catalog provides a centralized location to view and manage all available evaluators. Access it from your project's Evaluation page by selecting the Evaluator catalog tab.

![alt text](image-1.png)

In the evaluator catalog, you can:

- View Microsoft-curated evaluators for quality, safety, and performance
- Examine evaluator details including name, description, parameters, and associated files
- Review annotation prompts for quality evaluators to understand how metrics are calculated
- Check definitions and severity levels for safety evaluators
- Manage custom evaluators you've created for specific scenarios

## Iterate based on evaluation

Evaluation results inform your next steps:

When scores are lower than required, consider:

- Prompt engineering: Refining instructions and system messages
- Different models: Trying models optimized for your use case
- RAG integration: Adding retrieval capabilities to ground responses in your data
- Fine-tuning: Training the model on your specific domain (if supported)

Each of these steps can grow in complexity (and sometimes cost), so take that into consideration when planning improvements.

When safety metrics show concerns:

- Content filters: Implementing Azure AI Content Safety services
- Prompt hardening: Adding safety instructions to system messages
- Output validation: Checking responses before displaying to users

