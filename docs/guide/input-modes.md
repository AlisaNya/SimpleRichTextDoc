# Input modes

<img width="622" height="79" alt="Screenshot_20" src="https://github.com/user-attachments/assets/0c3554d2-ad12-4484-a75b-faec584b563c" />

## Per Segment Fields

<img width="625" height="233" alt="Screenshot_17" src="https://github.com/user-attachments/assets/87436718-1bfd-494d-8743-2a060dc9ab38" />

The default mode gives each segment its own text field and formatting controls. Editing segments generates markup in the widget's standard Text property. In the editor, adding an empty segment does not replace manually authored Text when the generated markup is empty.

## Single Field + Separator

<img width="625" height="307" alt="Screenshot_18" src="https://github.com/user-attachments/assets/0e0e2f9e-0254-432a-ab65-21c7f44a14d7" />

Choose **Single Field + Separator** in Input Mode. Enter combined text and use Segment Separator (default `|`) to divide it. For example, `Hello |beautiful |world|!` produces four pieces, including spaces. Piece 0 uses format 0, piece 1 uses format 1, and so on.

Extra pieces copy the last existing format; reducing the number of pieces removes trailing segments and their formats. Inserting a separator in the middle shifts which format applies to later text. Empty pieces are retained. An empty separator makes the entire string one piece; choose a separator that will not occur as literal content.

When switching to this mode in the editor, existing segments are joined if Combined Text is empty. If it already contains text, that text is applied. Runtime changes to segment text or count synchronize Combined Text in this mode. See [Set Combined Text](/blueprints/nodes/set-combined-text).
