# Documentation assets

## Interface captures

Both screenshots show Wren commit `a10a9875a45daa0ec20384e996424eb6008aeb7a`, captured on August 17, 2026. The isolated UI test used fixed fixtures. It blocked network, device, permission, navigation, and popup access.

| Asset | Test scenario |
| --- | --- |
| `wren-control-center.png` | `dash-control-center-full-1.5`, cropped after the last control row |
| `wren-network-editor.png` | `dash-network-editor-full-1` |

The capture wrote to `wren-site`, not the Wren repository. These captures predate the current release. Check the product source before using them to describe new controls.

## Diagrams

The site owns these SVG diagrams. They use square nodes, the Wren palette, and a shared type scale. Labels are at least 12px at the authored size. Each diagram has a title, a text description, and page alt text.

- `wren-request-flow.svg` separates request transport, desktop review, signing, and transaction submission. Message signatures do not follow the broadcast path.
- `wren-per-app-routes.svg` aligns two independent app routes. Each has its own account permission and network.
- `wren-earn-workflow.svg` shows review, signing, confirmation, and the conditional **Resume** loop. It separates retry before submission from checks after submission.

Diagrams use a 320px viewBox width and fit the article width on small screens. Keep labels inside their nodes and arrows clear of text. Verify changes in the rendered docs at desktop and mobile widths.
