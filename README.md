# Collatz in the complex plane

Open [index.html](index.html) directly in a modern browser. It is a single,
self-contained HTML file with JavaScript and CSS: no installation, server,
external libraries, or network connection is required for the explorer.
Download the file itself if viewing this directory on GitHub; the GitHub
source viewer does not execute it.


## Explore

- Scroll or pinch to zoom around the pointer; double-click to zoom in.
  Shift-click zooms out.
- Drag to pan. Click a point to inspect its complex orbit, or enter its real
  and imaginary coordinates in the side panel.
- Use the preset views for the positive basins, their boundaries, the
  preimages of zero, and negative cycles of the modified extension.
- Switch between maps without changing the viewport. Change the iteration
  budget, pixel detail, excursion threshold, or contour coloring.
- `+` and `-` zoom; arrow keys pan; `0` resets; `Escape` stops rendering.
- **Undo view** restores the previous viewport. **Save PNG** exports the
  rendered view with its map, coordinates, and iteration settings.
- A local bookmark retains the view and principal settings in the URL
  fragment. No settings are transmitted to a server.

Rendering uses a cancellable Web Worker where supported and a cooperative
main-thread fallback otherwise. It stops computing when the frame is done;
there is no continuous animation or background render loop.

![Screenshot of Collatz Map Visualisation in Complex Plane](screenshot.png)

## Change the code and parameters

Open `index.html` in a text editor and search for **`EXPLORER_CONFIG`**, near
the start of its `<script>` block. Edit, save, and reload the browser page.
Remove the `#...` fragment from the address before reloading if you want new
defaults to replace a bookmarked view or its settings.

| Configuration field | What to change |
|---|---|
| `defaultView` | Starting real/imaginary center (`cx`, `cy`) and horizontal width (`span`). |
| `rendering` | Initial iteration budget, slider bounds, excursion threshold, pixel density, and color mode. |
| `presets` | Named views behind the preset buttons; a preset can also select `map: "F"` or `map: "G"`. |
| `numerics.nearTolerance`, `nearSamples` | Proximity threshold and number of consecutive samples used to label an orbit near a listed attractor. |
| `numerics.maxImaginaryArgument`, `maxRealArgument` | Limits before a trigonometric evaluation is attempted. Raising these does not add precision. |
| `numerics.nonintegerCycle`, `negativeCyclePoints` | The listed real attractors used by the proximity detector. |
| `numerics.basinColors` | RGB colors indexed by attractor class. |
| `zoom` | Minimum/maximum viewport width and the relative precision floor. |

For example, change `rendering.iterations` to `300`, `defaultView.span` to
`1.02`, and `defaultView.cx` to `1.31` for a more detailed initial view near
the positive basin boundaries. The page controls can change these settings
without editing the file.

The mathematical implementation is in the short **`createKernel(cfg)`**
function immediately below the configuration:

- `step(x, y, map)` computes one complex iterate. Change the formulas here.
  Its first line handles real integers exactly using shortcut Collatz;
  change that line too if experimenting with a map that changes integer
  values.
- `near(x, y, map)` assigns a known-attractor label. Update it and the
  visible legend when introducing a new attractor or a new map.
- `orbit(...)` applies the iteration budget and stopping conditions.
- `color(...)` controls threshold bands, shading, and colors for unresolved
  or numerically limited points.

Keep the kernel self-contained: put new numerical parameters in
`EXPLORER_CONFIG.numerics` and read them through `cfg`. The same function
and configuration are used by the renderer's worker, its fallback, and the
point inspector. There is no build step or package installation.

## The two maps

The shortcut convention is `T(n)=n/2` for even integers and
`T(n)=(3n+1)/2` for odd integers.

\[
F(z)=z+\frac14-\left(\frac z2+\frac14\right)\cos(\pi z),
\]

\[
G(z)=F(z)+\frac{(\frac12-\cos(\pi z))\sin(\pi z)}{\pi}.
\]

`F` is Chamberland's cosine interpolation. `G` is the specific
Letherman-Schleicher-Wood interpolation displayed in Schleicher's
Question 8.12. Both agree with shortcut Collatz at every integer, but
their complex dynamics differ. For `F`, the multiplier of `1 <-> 2`
is `3/4`; for `G`, every integer is critical and this multiplier is zero.

The primary references below give the constructions and their mathematical
context. This directory can be used independently of the repository's
research notes.

## What the colors mean

| Color | Finite numerical classification |
|---|---|
| Green | Five successive iterates within `1e-7` of zero. |
| Blue | Five successive iterates within `1e-7` of `{1,2}`. |
| Purple, for `F` | Five successive iterates within `1e-7` of the real cycle approximately `{1.1925319070466402,2.1386563355167056}`. |
| Amber, for `G` | Five successive iterates near a known negative cycle: `{-1}`, `{-5,-7,-10}`, or the 11-cycle through `-17`. |
| Blue-orange bands | First crossing of the selected modulus threshold. |
| Dark/gray | Iteration budget exhausted or numerical limit reached. |

These detections are numerical evidence, not certified basins or a complete
classification of the plane. The known attractor lists need not be exhaustive.
An excursion beyond the threshold is **not** a proof of permanent escape.
Dark pixels are **not** a certified Julia set.

There is no universal escape radius: arbitrarily large powers of two return
to the integer cycle. More strongly, for `F`, every

\[
2k\pm i\frac{\operatorname{arcosh}2}{\pi},\quad k\in\mathbb Z,
\]

maps exactly to `-1/4` and then converges to zero. The explorer includes this
example in its presets and point shortcuts.

JavaScript uses double precision. The implementation stops before evaluating
trigonometric expressions at `|Im z|>100` or `|Re z|>1e12`, and limits zoom
according to the viewport scale. These are numerical safeguards, not
mathematical escape criteria. Local browser behavior and deeper zooms can
change thin boundary details.

## Verification

The formula kernel was compared with independent 70-digit `mpmath`
calculations at 90 complex samples across both maps. The largest scaled
error was approximately `9.42e-16`; the largest absolute error was about
`2.20e-13`. The integer shortcut was checked at all 201 integers from
`-100` through `100`, for both maps. The exact nonreal preimage example
and the zero derivatives of `G` at integers were also checked.

The actual page JavaScript was exercised with a small DOM/canvas test
harness for navigation, orbit inspection, cancellation, saved-view settings,
and export consistency. This is not a substitute for a browser rendering
test. A browser preview was unavailable in the authoring environment:
the local browser executable was missing, its official download was blocked,
and the cloud browser's URL policy disallowed local `file:` pages.
No successful browser screenshot or visual-layout test is claimed.

The default fractal raster was also inspected independently of the page
layout. See [VALIDATION.md](VALIDATION.md) for the completed checks,
configuration propagation checks, and their limits.

## Primary references

- M. Chamberland (1996), *A Continuous Extension of the 3x+1 Problem to
  the Real Line*: [author PDF](https://chamberland.math.grinnell.edu/papers/3x_1996.pdf).
- S. Letherman, D. Schleicher, R. Wood (1999), *The 3n+1-Problem and
  Holomorphic Dynamics*: [DOI](https://doi.org/10.1080/10586458.1999.10504402).
- D. Schleicher (2010), *Dynamics of Entire Functions*, Question 8.12 and
  Remark 8.13, pp. 333-334:
  [author survey](https://www.math.stonybrook.edu/~bishop/classes/math627.S13/DynamicsEntireOverview.pdf).

External reference links require a connection. The HTML itself performs
no external fetches, loads no third-party scripts, and contains no telemetry.
