# Breakdown Patterns

Breakdown produces thin **vertical slices**: each ticket cuts through every layer it needs (schema, API, UI, logic, integrations, tests) to deliver an observable change in behaviour. A completed slice is demoable or verifiable on its own.

## INVEST

| Letter | Means       | What it asks of a ticket                                                        |
| ------ | ----------- | -------------------------------------------------------------------------------- |
| **I**  | Independent | Can be prioritised on something other than technical dependency                |
| **N**  | Negotiable  | Leaves room for collaboration on the details of what and how                   |
| **V**  | Valuable    | Adds a visible increment of value for a user: not a component, layer or task   |
| **E**  | Estimable   | Defined enough that the team can size it relative to other tickets             |
| **S**  | Small       | When it reaches the top of the backlog, 6–10 fit in a sprint                   |
| **T**  | Testable    | A concrete change in system behaviour with a way to know it is done            |

An epic must pass INVEST minus Small. Each ticket must pass all six.

## The 3-step flow

1. **Get the input ready.** The epic names a persona and an outcome. Then ask: would 6–10 peers fit in a sprint? If not, slice.
2. **Apply a pattern.** Walk the patterns below in order; the first that fits is usually right. Try one, evaluate, iterate.
3. **Evaluate the split.** For each slice: is it vertical, does it pass INVEST, and does the set partition the epic's value with no gaps? Refine a failing slice or pick another pattern.

## The 9 patterns

### 1. Workflow Steps

A multi-step workflow. Value sits at the **beginning and end**: slice the simplest end-to-end path first, then add middle steps and special cases as their own slices. Middle steps alone rarely deliver value.

*Publish a news story to the corporate website* → publish directly; publish with editor review; publish with legal review; view on a staging site; publish from staging to production.

### 2. Operations

Verbs like **manage**, **handle**, **support** hide a set of operations. Ask which are in scope.

*Manage my account* → sign up; edit account settings; cancel account.

### 3. Business Rule Variations

One feature, several business-rule interpretations.

*Search flights with flexible dates* → "n days between x and y"; "a weekend in December"; "± n days of x and y".

### 4. Variations in Data

Complexity lives in the data shape. Classic case: one language first, further languages as separate slices.

*Search transport providers by origin and destination* → by county; by county, city, town or neighbourhood; different origin and destination areas.

### 5. Data Entry Methods

UI complexity, not feature complexity.

*Search flights between two destinations* → simple date input; calendar picker.

### 6. Major Effort

Most of the work goes into the first variant; later variants are cheap. Keep the asymmetry visible.

*Pay with VISA, MasterCard, Diners Club or AmEx* → pay with one card type; pay with all four card types.

### 7. Simple / Complex

When an estimation conversation balloons ("what about X?"), capture the simplest version as one ticket and split each variation off.

*Search flights between two destinations* → core search; maximum stops; nearby airports; flexible dates.

### 8. Defer Non-functional

The feature is easy; the non-functional requirement is the effort. Works for performance, scale, security, accessibility. Use sparingly.

*Search flights* → make it work (slow, show a spinner); return results in under 5 seconds.

### 9. Break out a Spike

The implementation is the unknown, not the user-facing change. A spike is the one acceptable non-vertical slice: it produces knowledge, is time-boxed, and its title starts with `[Spike] `.

*Pay by credit card* → `[Spike] Investigate credit card processing`; implement credit card processing.

## Picking a pattern fast

1. **Workflow Steps**: steps or stages are visible
2. **Operations**: "manage", "handle", "support"
3. **Business Rule Variations**: behaviour depends on a rule set
4. **Simple / Complex**: fallback; pull out the core
5. **Break out a Spike**: the implementation is the unknown

If two fit equally, pick the one whose slices carry the most independent value.

## Slice shape

- Each slice carries its own testing; "design", "implement" and "test" are one ticket, not three.
- Slice by behaviour, never by architectural layer (UI / backend / database).
- Propose only variants the user asked for; ask before adding speculative ones.
- Three solid vertical slices beat ten task-shaped items.
