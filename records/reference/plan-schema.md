---
id: reference/plan-schema
kind: schema
title: "The plan a new strategy needs before it is built"
summary: "Read for: plan, plan field, check_plan, plan code, create_strategy plan, save_definition plan, mainJob, doneWhen, parts, questions"
tools: ["check_plan", "create_strategy", "save_definition", "find_strategies", "get_release"]
links: ["goals/build-a-strategy"]
---
# The plan

Every new strategy starts as a plan: what it must do, how you know it is done, the state it starts from, its inputs,
its parts (each an existing strategy you reuse, or a new part), and up to 3 questions for the user. Reuse first; the new,
unique part goes last.

1. Send the plan to `check_plan`. It writes nothing. Titan searches the main job itself and lists the closest
   strategies (`closest`): every one of them must be reused by a part or named in a new part's `rejected` with a short
   `why`. Fix each `problems` entry and check again.
2. When `ready` is true, show the user `forUser` in plain words (main job, parts, inputs, your questions) and end your
   reply. `forUser.stop` is always true: wait for their answer.
3. After they answer (or say "use defaults"), put the answers into the plan, check it again, and send the same `plan`
   with its `planCode` to `create_strategy`. A save that adds, removes or moves steps also needs `plan` and `planCode`.
   The steps must follow the parts one to one, in order; a reuse part is a call of that strategy; the inputs are the
   plan's inputs. An AI step built for a new part carries that part's `doneWhen` word for word as its own `doneWhen`;
   change the plan (and check it again) rather than the step when the wording must change.

```json
{
  "$comment": "Plan schema v2 (2026-12-21): questions instead of openQuestions; Titan runs the search (no searches); a new part names the close strategies it rejects; inputs carry a default; a part may say when it is done.",
  "type": "object",
  "additionalProperties": false,
  "required": ["mainJob", "doneWhen", "startState", "inputs", "parts"],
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
        "required": ["name", "default"],
        "properties": {
          "name": {"type": "string", "minLength": 1, "maxLength": 80, "description": "The input name; the strategy's input has exactly this name."},
          "default": {"type": "string", "maxLength": 300, "description": "The value used when the user gives none; empty when there is no sensible default."},
          "why": {"type": "string", "maxLength": 300}
        }
      }
    },
    "parts": {
      "type": "array",
      "minItems": 1,
      "maxItems": 20,
      "items": {
        "type": "object",
        "additionalProperties": false,
        "required": ["kind", "does"],
        "properties": {
          "kind": {"enum": ["reuse", "new"]},
          "does": {"type": "string", "minLength": 5, "maxLength": 300},
          "doneWhen": {"type": "string", "minLength": 5, "maxLength": 500, "description": "New part: what is true when this part is done; an AI step built for it carries the same text."},
          "strategy": {"format": "strategy-ref"},
          "rejected": {
            "type": "array",
            "maxItems": 20,
            "items": {
              "type": "object",
              "additionalProperties": false,
              "required": ["strategyId", "why"],
              "properties": {
                "strategyId": {"type": "string", "minLength": 1, "maxLength": 20},
                "why": {"type": "string", "minLength": 5, "maxLength": 300}
              }
            }
          }
        },
        "if": {"properties": {"kind": {"const": "reuse"}}},
        "then": {"required": ["strategy"]},
        "else": {"required": ["doneWhen"]}
      }
    },
    "questions": {
      "type": "array",
      "maxItems": 3,
      "items": {
        "type": "object",
        "additionalProperties": false,
        "required": ["ask", "default"],
        "properties": {
          "ask": {"type": "string", "minLength": 5, "maxLength": 300},
          "default": {"type": "string", "maxLength": 300}
        }
      }
    }
  }
}
```

A `strategy` is `{"strategyId": "<id>", "releaseId": "<id>"}`, both id strings, the exact release you checked.
