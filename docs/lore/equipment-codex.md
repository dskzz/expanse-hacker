# Equipment Codex

Status: tracking/reference doc, created 2026-11-25. Where
`flashpoints.md` tracks standing political tensions and
`people-pass-queue.md` tracks unnamed figures, this file is a growing
reference for established technology and equipment that doesn't
belong to any one location file — built once, reused everywhere it
applies. Add entries here as new tech gets worked out; cross-
reference it from location files rather than re-deriving it there.

## The Loadframe: gravity-compensation exoskeletons

A powered exoskeleton built to let the wearer move naturally across
very different gravity environments — real engineering with a real
physical asymmetry baked into how it works in each direction.

**Low-gravity assist (walking normally somewhere like Callisto,
0.126g).** The naive fix — just make the suit heavy enough to
recreate Earth-normal weight — doesn't work: weight scales with
gravity × mass, but inertia scales with mass alone, so a suit heavy
enough to fake 1g weight on Callisto would also be roughly 8× as
sluggish to accelerate, turn, or stop. The real fix is active force
synthesis, not dead mass: motorized actuators at every joint,
calculating what force the foot should feel at each point in the
gait cycle under 1g and applying it directly — a powered push during
ground contact (timed so the reaction force goes into the floor, not
back into the wearer), and motor-controlled joint trajectories
substituting for the arc gravity would normally shape during the
swing phase. This genuinely cannot be done passively — you cannot
synthesize missing force from nothing — which makes this direction a
continuous, serious power-budget problem, the same category of
constraint already established for Peale's magnetic-deflection
sortie suits (`peale-extraction.md`).

**High-gravity relief (a Martian or Belter on Earth, 1g).** The
opposite problem, and mechanically easier: gravity is already
supplying plenty of force, so the suit's job is redirecting most of
it away from the wearer's own body rather than generating anything.
A rigid frame with its own independent load path to the ground can
carry the excess weight structurally, in parallel with the human
body, so the wearer's muscles and joints only ever feel the fraction
matching their home gravity. This can be done largely *passively*,
through the frame's own structural strength, with active control
layered on top only for balance and gait smoothness — a real-world-
precedented mechanism (today's medical rehab and industrial heavy-
lift exoskeletons already use exactly this principle, just not yet
tuned for full gravity-equivalence).

**The asymmetry is the point.** Synthesizing missing force is
inherently active and power-hungry; redirecting excess force is
largely a structural-engineering problem. The same Loadframe platform
can do both, but the two directions cost completely different
things, and neither is a simple mirror of the other.

**Why this is a real necessity, not just a convenience.** Long-term
adaptation to low gravity — bone density loss, muscle atrophy — makes
a sudden jump to full Earth gravity genuinely dangerous, not merely
uncomfortable, a real documented concern in actual spaceflight
medicine for returning astronauts. A Martian or Belter traveling to
Earth without a Loadframe-class suit isn't just going to feel heavy —
they're risking real injury.

## Paper: a genuine, corpus-wide scarcity, not a Venus-specific detail

**Paper is rare everywhere off-world, for the same boring logistics
reason everywhere it's rare: there are no trees and no pulp mills
anywhere but Earth.** Shipping processed paper off-world for
something as disposable as a notice, a flyer, or a single sheet of
scratch writing is a strange use of cargo mass compared to one
durable, reusable display that does the same job indefinitely. This
is true everywhere in this corpus, not just on Venus — it just
happens to matter visibly wherever people would otherwise reach for
a bulletin board, a sign, or a notepad.

**The real off-world replacement is a cheap, ubiquitous flexible
display skin, not a tablet or a kiosk.** The same embedded-display
tech that ends up on ordinary consumer goods back on Earth (a
housing, a pipe gauge, a kitchen pot) scales down just as easily into
a thin, flexible sheet cheap enough to paper an entire wall with,
touch- and stylus-sensitive so people write or sketch on it directly
rather than typing into a form. **The point is that the social
function of paper survives even though the material doesn't** — a
bulletin board built this way still looks and behaves like a real
corkboard: notices overlap, curl at the corners, get scrawled over
and torn down, cluttered and personal rather than a clean app feed.
Nothing about the interaction reads as a screen; it reads as a wall
people actually write on.

**Where it shows up patched rather than pristine, that's a status
read, not just wear-and-tear.** A hand-me-down flex panel with a
visibly cracked corner or a spliced seam between two salvaged sheets,
still running fine, marks a working-class or make-do space (a crew
common room, a union hall) the same way scuffed furniture does
anywhere else — contrast with a wealthy platform's own flex displays,
which would simply be new and seamless.

**A real sheet of actual paper, on the rare occasion one shows up,
reads as a small deliberate extravagance rather than the default** —
a hand-written letter somebody carried from Earth, a printed photo,
precisely because everything around it isn't paper. Worth using
exactly once in a given scene for contrast, not as set dressing to
repeat.

## Open threads

- No manufacturer assigned yet — a plausible fit given established
  companies: Standard Fabrication Co. (`corporations.md`) for the
  actuator/robotics hardware, though nothing's decided.
- Whether Loadframe suits are cheap and common (routine travel gear)
  or expensive and restricted (a real access/class question, the
  same register as the Jovian Exposure Registry's own quiet power
  over who gets certified, `callisto.md`) isn't decided.
- Whether Peale's magnetic-deflection sortie suits (`peale-extraction.md`)
  share any underlying Loadframe engineering, or are a fully separate
  lineage that happens to solve a different problem the same way
  powered suits generally do — not decided.
