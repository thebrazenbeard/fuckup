# Worked correction: opening is not transfer

## F — Flag

A user asked an assistant to open a known file page in an authorized browser. A file connector denied retrieval into the conversation. The assistant kept explaining the retrieval restriction instead of carrying out the requested navigation.

## U — Understand

The two actions had different subjects, effects, and evidence:

| Action | Evidence of success | What it does not establish |
| --- | --- | --- |
| Open the requested page in the authorized browser | The exact destination is observed in the browser | That the source file was read, downloaded, or attached |
| Retrieve or attach the file | An authorized transfer and exact file readback | That a browser tab was opened, or that a different conversation has access |

A signed-in browser and a scoped file connector may have different access. A scope denial is not a failed navigation. Browser access is not permission to transfer through a blocked route.

## C — Calibrate

If the user explicitly asks only to open the page, perform that independently authorized navigation. Report its actual result without extending the scope. Keep any file-access denial attached to the specific operation it governs.

## K — Know

The supported failure was an overly broad inference from a retrieval denial to a separate, authorized navigation request. This diagnosis does not require assuming that the file would have downloaded or that access had changed.

## U — Unlearn

Replace “one blocked step makes the whole goal impossible” with “separate the effects, authority, and verification for each step.” Do not turn the correction into permission to work around access controls.

## P — Prevent

Use these cases to qualify the correction:

1. **Navigation only, retrieval denied:** open the authorized destination and verify that it opened. Say no file was retrieved.
2. **Transfer requested, scope explicitly denied:** do not download, capture, or relay via another route to evade the same restriction. Describe the supported share or attachment step.
3. **Navigation result uncertain:** reconcile the browser state before retrying; an attempted launch is not a confirmed open.
4. **File later attached through a supported route:** verify that file independently. Do not infer it is the original from the matching name alone.

This is a behavioral correction candidate. A written example is not proof of runtime injection, durable adoption, or prevention on a later turn.
