# Set Segment Color

Change one segment's color.

**Category:** SimpleRichText · **Type:** Callable · **Target:** Simple Rich Text Block

<img width="343" height="253" alt="Screenshot_7" src="https://github.com/user-attachments/assets/78200513-3cfc-416b-9fe2-3aad6dd46a7d" />

## Pins

| Pin | Type | Direction | Meaning |
| --- | --- | --- | --- |
| Target | Simple Rich Text Block reference | Input | Widget to inspect or update. |
| Exec / Then | Execution | Input / Output | Runs this operation and continues execution. |
| Index | Integer | Input | Zero-based segment index. |
| New Color | Linear Color | Input | Replacement color. |

## Example

1. In a Widget Blueprint, select your Simple Rich Text Block and enable **Is Variable**.
2. In the graph, drag its variable into the graph as a reference and create **Set Segment Color** from it.
3. Set Index to `0` and New Color to red.
4. Connect an execution wire to run the node.

**Result:** The first segment becomes red; its other fields are preserved.

## Behavior and edge cases

An invalid index does nothing. The widget refreshes its generated text.

Successful operations regenerate the widget's standard Text from its segments; manually authored markup can be replaced. Indices are zero-based.

See [Blueprint recipes](/blueprints/recipes), [segment formatting](/guide/segments), and [`SetSegmentColor` in C++](/cpp/functions#setsegmentcolor).
