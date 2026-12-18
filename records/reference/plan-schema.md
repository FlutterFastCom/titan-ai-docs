---
id: reference/plan-schema
kind: schema
title: "The plan a new strategy needs before it is built"
summary: "Read for: plan, plan field, create_strategy plan, save_definition plan, mainJob, doneWhen, parts, openQuestions"
tools: ["create_strategy", "save_definition", "find_strategies", "get_release"]
links: ["goals/build-a-strategy"]
---
# The plan

Every new strategy is created with a `plan`: what it must do, how you know it is done, the state it starts from, its
inputs, and its parts — each an existing strategy you reuse, or a new part with the searches that found nothing. A plan
with any open question is refused: ask the user first. Reuse first; the new, unique part goes last.

```json
{
  "$comment": "Plan schema v1, owner-locked fields (plan §21): mainJob, doneWhen, startState, inputs, parts, openQuestions.",
  "type": "object",
  "additionalProperties": false,
  "required": ["mainJob", "doneWhen", "startState", "inputs", "parts", "openQuestions"],
  "properties": {
    "mainJob": {"type": "string", "minLength": 10, "maxLength": 300, "description": "The one result the user asked for, in plain words."},
    "doneWhen": {"type": "string", "minLength": 10, "maxLength": 500, "description": "What is true on the phone at the end of a successful run that was not true before."},
    "startState": {"type": "string", "minLength": 5, "maxLength": 500, "description": "The state the phone and app must be in when the run starts."},
    "inputs": {
      "type": "array",
      "maxItems": 20,
      "items": {
        "type": "object",
        "additionalProperties": false,
        "required": ["name", "why"],
        "properties": {
          "name": {"type": "string", "minLength": 1, "maxLength": 80},
          "why": {"type": "string", "minLength": 5, "maxLength": 300}
        }
      }
    },
    "parts": {
      "type": "array",
      "minItems": 1,
      "maxItems": 20,
      "items": {
        "type": "object",
        "required": ["kind", "does"],
        "properties": {
          "kind": {"enum": ["reuse", "new"]},
          "does": {"type": "string", "minLength": 5, "maxLength": 300},
          "strategy": {"format": "strategy-ref"},
          "searches": {"type": "array", "minItems": 1, "maxItems": 10, "items": {"type": "string", "minLength": 2, "maxLength": 200}}
        },
        "if": {"properties": {"kind": {"const": "reuse"}}},
        "then": {"required": ["strategy"]},
        "else": {"required": ["searches"]}
      }
    },
    "openQuestions": {"type": "array", "maxItems": 0, "description": "Must be empty: ask the user before you create the strategy."}
  }
}
```

A `strategy` is `{"strategyId": "<id>", "releaseId": "<id>"}`, both id strings, the exact release you checked.
