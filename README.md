# OT-SIM build system

Everything needed to rebuild and verify the eleven published files. Drop this
folder into a working directory and the commands below work as-is.

## What ships vs what builds

The eleven files in the parent folder — `index.html` and `ot-sim-00` through
`ot-sim-09` — are the deliverable. They are self-contained and need nothing from
here to run. This folder is the machinery that produces them.

## Shared pieces

| File | What it is |
|---|---|
| `core.js` | **OT-SIM CORE v1.0**, 7,576 bytes, byte-identical inside all nine simulators. Fixed-timestep engine, tag table, three-category fault registry, clock with per-source skew, event log. If you change it, rebuild all nine. |
| `tokens.css` | Design tokens, layout, and every shared component: cards, logs, the standalone framing block, the guided walkthrough, the presenter dock, tooltips, the text-size control. |
| `fontsize.js` | The text-size IIFE. Only `m00` splices this separately; the other files already carry it inline. |
| `casekey.json` | The bench 09 scenario key, **extracted from the built bench**, injected into the index so the answer key cannot drift from the simulator it documents. |

`ot-sim-01-current-loop-bench.html` is the odd one out: it was built by hand
before the template system existed, so it carries its own inline copy of the
tokens. Any change to `tokens.css` must be applied to it separately. Everything
else builds from a `.template.html`.

## Rebuild

```python
import json, os
tok  = open('tokens.css').read()
core = open('core.js').read()
fsz  = open('fontsize.js').read()

pairs = [('m02.template.html', 'ot-sim-02-scan-cycle-io-image.html'),
         ('m03.template.html', 'ot-sim-03-forcing-keyswitch.html'),
         ('m04.template.html', 'ot-sim-04-transport-delay.html'),
         ('m05.template.html', 'ot-sim-05-safety-system.html'),
         ('m06.template.html', 'ot-sim-06-historian-replay.html'),
         ('m07.template.html', 'ot-sim-07-syslog-correlation.html'),
         ('m08.template.html', 'ot-sim-08-motor-starter.html'),
         ('m09.template.html', 'ot-sim-09-scenario-runner.html')]
for tpl, out in pairs:
    open(out, 'w').write(open(tpl).read()
        .replace('/*__TOKENS__*/', tok).replace('/*__CORE__*/', core))

open('ot-sim-00-reading-the-drawings.html', 'w').write(
    open('m00.template.html').read()
        .replace('/*__TOKENS__*/', tok).replace('/*__FONTSIZE__*/', fsz))

key  = json.load(open('casekey.json'))
slim = [{k: c[k] for k in ('cat','title','truth','disc','discCost','total')} for c in key]
open('index.html', 'w').write(open('index.template.html').read()
    .replace('/*__TOKENS__*/', tok)
    .replace('/*__CASEKEY__*/[]', json.dumps(slim, indent=0).replace('\n', '\n  ')))
```

## Verify

Needs `jsdom` and `playwright` (`npm install jsdom playwright`).

```bash
for f in qa0.js qa.js qa2.js qa3.js qa4.js qa5.js qa6.js qa7.js qa8.js qa9.js qaIndex.js; do
  printf "%-11s " "$f"; node $f | grep -E "ALL CHECKS|CHECK\(S\)"
done
```

`qa.js` is bench 01; `qa0.js` is the primer; `qaIndex.js` is the index. **1,761
checks** across the eleven gates. Each gate does static hygiene (no inline
handlers, no external requests, no eval, one script block, every DOM target
resolving), then a jsdom render exercising the model, every fault, the guided
walkthrough, the presenter dock, the tooltips and the text-size control.

Browser sweeps:

```bash
node hscroll7.js   # page-level overflow, 11 files x 4 viewports
node fsSweep.js    # overflow at all five text sizes
node a11y0.js      # contrast + tap targets, both themes (one per bench)
```

## Invariants worth not breaking

- **The core is byte-identical in all nine simulators.** Verified by diff; a gate
  asserts the marker comment is present. Promote shared machinery deliberately.
- **No browser storage anywhere.** The index advertises this as a feature — it is
  what lets the suite run on an air-gapped training machine with no student data
  to look after. The cost is that theme, text size and presenter mode reset per
  file.
- **No external requests.** No CDN, no fonts fetched, no analytics.
- **Interactive elements must not sit inside a group that is cleared every
  frame.** This bit three times: the force table in bench 03, the evidence cards
  in bench 09, and the tooltip pads in benches 02, 03 and 08. The fix is a
  persistent layer whose contents are updated rather than recreated. There are
  regression tests holding node references across 60 frames.
- **The bench 09 answer key is generated, never typed.** `qaIndex.js` re-parses
  both files and asserts the categories, titles and evidence costs match.

## Open items

1. **Domain review.** Bench 08's motor starter circuit and bench 05's SIL
   arithmetic should be read by a controls engineer or electrician. Both carry
   scope notes; one wrong detail costs more credibility than the suite earns.
2. **Facility naming.** All ten share one invented plant, Clearwater Regional
   Water Reclamation. Reskinning is a find-and-replace but is easier to decide
   before students have seen them. The name "OT-SIM" and the ten-item ordering
   are now baked into the index, the arc diagram and every framing block.
3. **Optional modules** from the original plan, none load-bearing: logic
   integrity and known-good restore, a bottle-filling batch process, a Modbus
   frame reader.
