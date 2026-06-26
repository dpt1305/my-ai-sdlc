# LLD — FN-example

> Function template filled by the SA sub-agent. Name the file `FN-<name>.md`.

## Signature
```ts
function example(input: ExampleInput): Promise<ExampleResult>
```

## Input / Output
| Parameter | Type | Description |
|-----------|------|-------------|
| input   | `ExampleInput` | [...] |
| (return)| `ExampleResult` | [...] |

## Logic
```mermaid
flowchart TD
    A[Start] --> B{Valid?}
    B -- No --> E[Return error]
    B -- Yes --> C[Process]
    C --> D[Return result]
```

## Error handling & edge cases
- [Empty input] → [behavior]
- [Overload / timeout] → [behavior]

## Complexity
- Time: O(?) — Memory: O(?)
