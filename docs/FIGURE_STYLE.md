# Article figure style

Keep technical diagrams readable at the article's displayed width. Use the same dark panel, violet node borders, cyan accents, and clear type across figures. Lumi cutouts are separate page illustrations and do not carry diagram meaning.

## Arrows

| Form | Meaning |
| --- | --- |
| Solid cyan line, one filled head | One-way request, action, or information flow. |
| Solid cyan line, two filled heads | A genuine two-way exchange on the same link. |
| Solid violet line, one filled head | Feedback or a return to an earlier decision in a loop. |

Use a roughly 3 px stroke and 14–16 px filled heads. Define SVG markers with `markerUnits="userSpaceOnUse"` so their size does not grow with the stroke. Leave about 12 px between an arrow tip and a box, and give a two-headed connector at least about 60 px of visible length. Widen the layout if needed. Put labels beside arrows when direction alone does not explain the exchange. Use dashed neutral lines only for guides such as sequence-diagram lifelines.

## Nodes and export

Use rounded dark nodes with violet borders. A cyan border can emphasize an entry point, application boundary, or validation step; it does not imply a different arrow direction. Keep node labels large enough to read in the article. Every SVG needs a descriptive `<title>` and `<desc>`, and every Markdown image needs useful alt text. Keep the corresponding Mermaid source in `docs/diagrams/` aligned with the exported SVG.
