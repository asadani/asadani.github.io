# Independent task collection kit

This kit is for creating the confirmatory request set described in [CONFIRMATORY_EVALUATION_PLAN.md](CONFIRMATORY_EVALUATION_PLAN.md). It is a collection protocol, not a dataset. No request should be described as independently authored until a person outside the ontology/config authoring work has contributed it and provenance is recorded.

## Roles

- **Catalog owner:** freezes tool names, descriptions, schemas, mock data, ontology, and baseline systems. Does not author confirmatory requests or edit labels after seeing results.
- **Request authors:** write user requests from a scenario card or contribute consented, anonymized real requests. They must not see ontology aliases, capability mappings, ranking traces, or predicted system outputs.
- **Labelers:** independently map requests to acceptable tools/workflows, required arguments, terminal state, and allowed clarification/abstention. They resolve disagreements before evaluation.
- **Evaluator:** runs the frozen systems and scorer without changing test data or configs.

Minimum staffing for the independent set: two request authors and two labelers who did not write the ontology or evaluation code. If those roles cannot be separated, call the data exploratory, not confirmatory.

## Author instructions

1. Receive only a short description of the user's situation and the desired outcome. Do not receive tool names, ontology vocabulary, aliases, workflow names, or baseline outputs.
2. Write the request as a user would naturally ask it. Do not force a particular noun or verb from the implementation. Do not include tool/API names, exact schema field names, or hidden record IDs unless they would naturally be known to the user.
3. Include supported tasks, unsupported tasks, and genuinely ambiguous tasks. For ambiguous ones, define whether a clarification is needed in the scenario card; don't resolve the ambiguity in the request itself.
4. Keep paraphrases and related requests tied to one `scenario_family` so they remain in the same split.
5. Record whether a request came from a real anonymized request, a human-written scenario prompt, or a model-assisted draft. The primary confirmatory slice accepts only the first two. A model-assisted draft requires human authorship/rewrite and remains flagged for sensitivity analysis.

## Labeler instructions

Labelers see the frozen catalog and scenario outcome, but not the ontology mapping or any system prediction. They label acceptable alternatives rather than forcing one tool when multiple tools can satisfy the request. For workflows, label the acceptable dependency graph and arguments/provenance, not just the first call. Record disagreement and adjudication.

## Data format

One JSON object per request (`.jsonl`). Keep the raw request text private until the test configuration is frozen. Example schema:

```json
{
  "id": "opaque-stable-id",
  "request": "Natural-language request from an independent author",
  "scenario_family": "opaque-family-id",
  "stratum": "relation_workflow | action_constraint | single_tool | ambiguous | out_of_scope",
  "source": "human_scenario | anonymized_real_request | model_assisted_human_rewrite",
  "initial_state_ref": "fixture-state-key",
  "acceptable_tool_sets": [["server.tool"]],
  "acceptable_workflow_graphs": [],
  "required_argument_constraints": [],
  "expected_terminal_state_ref": "expected-state-key",
  "allowed_response": ["execute"],
  "author_id": "pseudonymous-id",
  "labeler_ids": ["pseudonymous-id-1", "pseudonymous-id-2"],
  "adjudication": null
}
```

Do not put names, emails, customer data, credentials, or other identifying/private information in the released file. `acceptable_tool_sets` represents equivalent choices. For an OOS request, use an empty acceptable set and specify abstention/clarification in `allowed_response`.

## Collection and freeze checklist

- [ ] Catalog, ontology, system prompts, retrievers, model version, budgets, and scorer are hashed and frozen.
- [ ] Request authors signed off that they did not see ontology mappings, aliases, or model predictions.
- [ ] At least two independent labels exist per request; agreement and adjudication counts are recorded.
- [ ] Related requests share a scenario-family ID; family IDs do not cross tuning and test partitions.
- [ ] Sensitive content is removed and license/consent permits the intended research and release.
- [ ] Confirmatory set is withheld until all systems and analysis code are frozen.
- [ ] Test size is set from a pilot-based paired power calculation before confirmatory evaluation.

Until this checklist is met, results from the local pilot, model-generated prompts, or post-hoc splits of already inspected benchmark queries remain exploratory.
