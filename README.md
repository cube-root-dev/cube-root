# Cube Root

**Durable execution, derived by a compiler from plain Java, TypeScript and Python.**

Money must move once, even when machines fail. Cube Root makes a workflow durable without an engine SDK: you write plain
code (calls to services, loops, branches, try and catch) and a compiler turns it into a graph of durable steps kept in
PostgreSQL. A finished step is never run again; a failed try undoes the steps it finished; calls that do not need each
other run together.

- Website: [cube-root.com](https://cube-root.com/)
- Try it in the browser, nothing to install: [the IDE](https://ide.cube-root.com/enter)
- [How it compares](https://cube-root.com/compare.html) with Temporal, AWS Lambda durable functions, Azure Durable
  Functions, Inngest, Restate and DBOS
- [Questions, in detail](https://cube-root.com/faq.html)

This repository holds the public material: an overview, the articles, and the sample flows you can open in the IDE. The
compiler and the server are not here.

## The idea in one picture

```text
   your code (plain Java, TypeScript or Python)
          |
          v
   the compiler  ── checks it once: determinism, races, types ── refuses by name, with the line
          |
          v
   a graph of durable steps ── what runs in parallel, what waits, what a try undoes
          |
          v
   our server over PostgreSQL ── every step a row; a crash continues from the rows
          |
          v
   your services ── where you choose: our cloud, your laptop or your servers
```

## A flow

```java
public class CoreTransfer {
    private Flow<Transfer, RiskVerdict> risk;          // an AI agent
    private Flow<Transfer, ScreeningVerdict> sanctions; // the bank's screening service
    private Flow<Transfer, String> review;              // a person, minutes or hours later
    private Flow<Transfer, String> debit;
    private Flow<String, String> send;

    public String invoke(Transfer t) {
        RiskVerdict r = risk.invoke(t);
        ScreeningVerdict s = sanctions.invoke(t);       // runs beside the agent: it does not need r
        String decision = "approved";
        if (r.level().equals("high") || s.result().equals("hit")) {
            decision = review.invoke(t);                // waits for a person; no thread waits
        }
        String outcome = "rejected in review";
        if (decision.equals("approved")) {
            try {
                String posting = debit.invoke(t);
                outcome = "sent " + send.invoke(posting);
            } catch (Exception e) {                     // the debit is undone before this runs
                outcome = "refused by the rail - the debit is reversed";
            }
        }
        return outcome;
    }
}
```

No workflow class, no activity stubs, no retry options, no `Promise.all`, no compensation code.

## Three ways to make code durable

| | Declared graph | Code, durable by journal and replay | Code, durable by the compiler |
|---|---|---|---|
| Examples | AWS Step Functions, Google Cloud Workflows | Temporal, Restate, Azure Durable Functions, AWS Lambda durable functions | Cube Root |
| How it is written | a graph in JSON or YAML | ordinary code calling the engine's SDK | plain Java, TypeScript or Python |
| After a crash | the service continues the graph | the code runs again from the start; finished calls are skipped | work continues from the rows; nothing is replayed |
| Determinism | few rules: the logic is in the graph | checked while running and by replay tests | checked once, when compiled |
| Parallel calls | declared states | written by hand | derived from the data |

## Articles

1. [Durable execution without an SDK: one money transfer, in plain Java](articles/01_durable_execution_without_an_sdk.md)
2. [Replay or rows: three ways to make code durable](articles/02_replay_or_rows.md)
3. [A try that undoes what it finished](articles/03_a_try_that_undoes_what_it_finished.md)
4. [Two labels instead of two workflow classes](articles/04_two_labels_instead_of_two_workflow_classes.md)
5. [An AI agent is an ordinary while loop](articles/05_an_ai_agent_is_an_ordinary_while_loop.md)
6. [A version never changes](articles/06_a_version_never_changes.md)

## Languages

Java, TypeScript and Python today. C# and Go are coming.

## Contact

[cube-root.com/contact](https://cube-root.com/contact)
