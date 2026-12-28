# Glossary Format

## Structure

A `Glossary` section on the project's Notion card:

```md
## Glossary

- **Order**: {A one or two sentence description of the term}. *Avoid: purchase, transaction.*
- **Invoice**: A request for payment sent to a customer after delivery. *Avoid: bill, payment request.*
- **Customer**: A person or organization that places orders. *Avoid: client, buyer, account.*
```

## Rules

- **Be opinionated.** When multiple words exist for the same concept, pick the best one and list the others after *Avoid*.
- **Keep definitions tight.** One or two sentences max. Define what it IS, not what it does.
- **Only include terms specific to this project's context.** General programming concepts (timeouts, error types, utility patterns) don't belong even if the project uses them extensively. Before adding a term, ask: is this a concept unique to this context, or a general programming concept? Only the former belongs.
- **Group terms under subheadings** when natural clusters emerge. If all terms belong to a single cohesive area, a flat list is fine.

## Projects with several areas

Most projects need one flat list. When the same word means different things in different parts of a project, such as ordering and billing, give each part a subheading under Glossary, with one line on how it relates to the others:

```md
### Ordering

Receives and tracks customer orders. Tells Fulfillment when an order is placed.

- **Order**: ...
```

Work out which part the current topic belongs to. If unclear, ask.
