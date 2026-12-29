# Exemplar Stack

Sixteen principles for running software that people and AI agents change and operate together. Each one names a failure it prevents and a check that proves you meet it.

They fit any architecture, language or vendor. You don't need any particular tool, and you don't need all sixteen. The runnable example is [wandercom/exemplar](https://github.com/wandercom/exemplar), whose [guide](https://github.com/wandercom/exemplar/blob/main/ECOSYSTEM.md) covers the principles that apply inside one program.

## Start here

1. Pick the last incident that hurt.
2. Find the principle below that would have caught it.
3. Look for where one of your systems already meets it, and copy that pattern.
4. Add the check, run it on every change, and stop until the next one earns its place.

## Before you build

| Principle | It prevents | Proof that you meet it |
|---|---|---|
| **Write the intent down where a machine can read it** | Rules that live only in a chat or in one person's head | A change that breaks the rule fails a check that reads it |
| **Look at what exists before you govern it** | Rules written for an imagined system | A list drawn from the code and live traffic, with its gaps marked |
| **Check data at every boundary** | A payload that passes the type checker and breaks the receiver | A malformed payload is refused, and drift between two copies of a contract fails the build |
| **Declare what each piece of data requires, once** | Personal data in a log because one of five lists was out of date | Masking and retention come from one declaration, and a test value marked private never reaches a log |

## While it runs

| Principle | It prevents | Proof that you meet it |
|---|---|---|
| **Put a limit on every wait** | One slow dependency that uses up every worker | When the dependency never answers, the caller gives up within its limit and frees what it held. A normal answer still gets through |
| **Be able to redirect or stop traffic to any dependency** | An outage handled by editing business logic | For each dependency you say you can stop: traffic to it ends, and work that doesn't need it carries on |
| **Let health decide what is allowed** | Writes that carry on while the database is unreachable | With a dependency down, the action that needs it is refused and changes nothing, and other actions still work |
| **Judge access by what happened as well as what was declared** | A permission list that is right on paper and wrong in use | Observed access is compared with the policy, and differences are reported |
| **Give credentials a narrow scope and an end date** | One leaked key that opens everything | A key works for its own job, and is refused outside that job, after its end date and once revoked |

## When it goes wrong

| Principle | It prevents | Proof that you meet it |
|---|---|---|
| **Have an emergency stop, and practise it** | Working out how to stop a runaway process during the incident | In a drill, it stopped what it should, left the rest alone, and you recovered. The record says when and what happened |
| **Notice drift before it reaches an alarm** | A slow decline that no fixed threshold catches | A baseline for each important operation, and a person who sees the unusual ones |
| **Join events into one story** | Three teams reading three logs of the same failure | From one identifier you can pull up every event for a request, from every service it touched, in order |

## As it learns

| Principle | It prevents | Proof that you meet it |
|---|---|---|
| **Make human judgment part of the system** | Approvals that can't be found, or that covered something else | An action with no approval, a refusal, or an approval for an older version has no effect, and an approved one goes ahead. Each decision records who, what, why and when |
| **Look for patterns across tools** | The same coordination problem showing up as five unrelated bugs | Someone reads across the work tracker, reviews and incidents, on a schedule |
| **Move work to a cheaper model only on evidence** | Saving money by quietly getting worse | The cheaper model meets a quality and cost bar set before the test, on real cases it hasn't seen, and you have practised moving back |
| **Test the whole path** | Parts that pass alone and fail together | One check drives a real request through everything, and fails unless the answer and the changes it should cause are the ones you expected |

## How to operate by them

1. **A check beats a document.** If a rule matters, something should fail when it's broken.
2. **Say what is only a stub.** Don't describe an emergency stop as real until it has stopped something.
3. **When a safety check can't tell, it says no.** Missing contracts, stale health and unknown states reduce what is allowed.
4. **Optional work may fail quietly. Nothing else may.** A failed step that may already have taken effect needs cleanup, not a blind retry.
5. **Check the running system after every change.** A process that started is not yet a service that works.
6. **Record which version of everything is running.**

## When a principle isn't worth it

A small internal tool rarely needs traffic control, drift baselines or patterns across tools. Limits on waits, checks at boundaries, narrow credentials and one test of the whole path pay for themselves almost everywhere.

## Example tools

Open-source projects have explored many of these ideas, including Constrain, Pact, Cartographer, Covenant, Ledger, Aegis, Baton, Arbiter, Signet, Scram, Vigil, Chronicler, Witness, Stigmergy, Apprentice and Tessera. They are examples to learn from. Your existing tools may already do the job.
