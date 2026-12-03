# Blueprint workflows

First add a Simple Rich Text Block to a Widget Blueprint, enable **Is Variable**, and use its variable as the Target of these nodes. The [node index](/blueprints/) describes every pin.

<img width="849" height="542" alt="Screenshot_21" src="https://github.com/user-attachments/assets/053501e6-a3e1-4e84-a4a1-8583c79c1956" />

<img width="568" height="82" alt="Screenshot_22" src="https://github.com/user-attachments/assets/9da8939d-eea1-48ee-a3f7-baeb6be91b08" />

## Build a message

1. Create a Make Simple Rich Text Segment struct with Text `Score: ` and your chosen color.
2. Call [Add Segment](/blueprints/nodes/add-segment), then add another struct containing the score. Save its returned index.

<img width="790" height="650" alt="Screenshot_23" src="https://github.com/user-attachments/assets/44d52cd2-0316-4ce6-a97c-51c92b41a368" />

3. Later call [Set Segment Text](/blueprints/nodes/set-segment-text) with that index and the updated score converted to Text.

<img width="648" height="366" alt="Screenshot_24" src="https://github.com/user-attachments/assets/f5b9f074-fe22-435f-b2c8-c17ae9f4f7b8" />

## Change color or size

Call [Get Segment Count](/blueprints/nodes/get-segment-count) to ensure the index exists, 

<img width="331" height="127" alt="Screenshot_14" src="https://github.com/user-attachments/assets/a61bf57c-ba59-4e6d-ba3b-1c1eefe6c22f" />

then call [Set Segment Color](/blueprints/nodes/set-segment-color) 

<img width="343" height="253" alt="Screenshot_7" src="https://github.com/user-attachments/assets/d0270669-d2a7-4fa5-93d9-ad034e4875dc" />

or [Set Segment Size](/blueprints/nodes/set-segment-size). Indices start at zero; removing a segment changes later indices.

<img width="340" height="247" alt="Screenshot_6" src="https://github.com/user-attachments/assets/faf9486c-ce56-47bd-aa93-ab81b16514c8" />

## Change font or typeface safely

There is no dedicated Set Segment Font node. Get the widget's read-only **Segments** array, get the struct at the desired index, and copy it. Change its Font and Typeface fields, preserving Color and Size. Pass that struct and index to [Set Segment Format](/blueprints/nodes/set-segment-format). The node preserves the segment's text but replaces all formatting. Confirm the selected typeface exists in the font.

<img width="340" height="250" alt="Screenshot_5" src="https://github.com/user-attachments/assets/fdb00680-4183-4c00-a77d-84e122c5ba0d" />

## Build from one field

Set Segment Separator to `|` and call [Set Combined Text With Formats](/blueprints/nodes/set-combined-text-with-formats) with `HP: |100` and an array of two format structs. Their Text fields are ignored; the pieces receive the formats in order. See [input modes](/guide/input-modes) for empty pieces and positional behavior.

<img width="367" height="236" alt="Screenshot_13" src="https://github.com/user-attachments/assets/1cb48716-7a4e-470c-975b-e38437c7b1ba" />

