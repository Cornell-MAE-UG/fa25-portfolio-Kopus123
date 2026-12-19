---
layout: project
title: Rocket Engine Integration/Assembly
permalink: /projects/2026-Rocket-Engine/full-assembly/
technologies: [Autodesk Fusion 360, Ansys Fluent, Ansys Fluent Meshing, SpaceClaim, Research Papers (Sp-125, sp8089, etc.), Google Sheets]
image: /assets/images/RocketEngine/Inj&CC.png
current: true
cover: true
---

<div class="page-hint">
  <em>Click to enlarge images</em>
</div>

<div style="clear: both;"></div>

<h2 class="page-subtitle">Full Systems Integration & Assembly</h2>

<div>

  <h3>Interactive 3D Model</h3>
  <div style="position: relative; width: 100%; aspect-ratio: 16 / 10; margin: 1rem 0 0.5rem; border: 1px solid var(--line); border-radius: var(--radius); overflow: hidden; background: #e9eef0;">
    <iframe src="https://cornell5062.autodesk360.com/shares/public/SH0b002QT4f665d759cfb447339472049309?mode=embed" title="Rocket engine full assembly, interactive 3D model" style="position: absolute; inset: 0; width: 100%; height: 100%; border: 0;" allowfullscreen loading="lazy"></iframe>
  </div>
  <p class="fig-caption">Drag to orbit, scroll to zoom. Viewer by Autodesk Fusion.</p>

  <hr>

  <h3>1. Mechanical Fastening & Sealing Architecture</h3>
  <p>
    The integration of the combustion chamber and the injector was designed to safely contain operating inlet pressures exceeding 500 psi while preventing the premature mixing of cryogenic LOX and ambient RP-1.
  </p>
  <ul style="margin-bottom: 30px;">
    <li><strong>Structural Interface:</strong> The injector body mates to the combustion chamber via a primary flanged connection, secured by a 12-bolt M6 circular pattern to ensure even pre-load distribution against the internal pressure.</li>
    <li><strong>Exterior Sealing:</strong> A high-pressure radial O-ring is utilized on the outer manifold boundaries to prevent RP-1 leakage into the ambient environment.</li>
    <li><strong>Pending Design Revision (Manifold Isolation):</strong> During a recent design review of the cross-section, a spatial conflict was identified where insufficient radial clearance exists for an isolation O-ring between the internal LOX and RP-1 manifolds. To eliminate the risk of catastrophic internal propellant mixing, the injector faceplate and manifold walls are currently undergoing a minor geometric revision to accommodate a dedicated inter-propellant seal, if needed.</li>
  </ul>

  <div class="row mt-3 mb-5 justify-content-center">
    <div class="col-md-6 col-12 mb-4 text-center">
      <img src="{{ '/assets/images/RocketEngine/bolts.png' | relative_url }}" class="img-fluid border rounded" style="width: 100%; aspect-ratio: 1/1; object-fit: contain; background: #98a5aa; display: block; cursor: zoom-in;" alt="Cross Section">
      <p class="fig-caption">Full Assembly</p>
    </div>
    <div class="col-md-6 col-12 mb-4 text-center">
      <img src="{{ '/assets/images/RocketEngine/exploded.png' | relative_url }}" class="img-fluid border rounded" style="width: 100%; aspect-ratio: 1/1; object-fit: contain; background: #ffffff; display: block; cursor: zoom-in;" alt="Exploded View">
      <p class="fig-caption">Exploded View / Fluid Routing</p>
    </div>
  </div>
  <div class="row mt-3 mb-5 justify-content-center">
    <div class="col-md-6 col-12 mb-4 text-center">
      <img src="{{ '/assets/images/RocketEngine/bolt-cs.png' | relative_url }}" class="img-fluid border rounded" style="width: 100%; aspect-ratio: 1/1; object-fit: contain; background: #ffffff; display: block; cursor: zoom-in;" alt="Cross Section">
      <p class="fig-caption">Top Assembly Cross-Section</p>
    </div>
    <div class="col-md-6 col-12 mb-4 text-center">
      <img src="{{ '/assets/images/RocketEngine/ThrustChamber.png' | relative_url }}" class="img-fluid border rounded" style="width: 100%; aspect-ratio: 1/1; object-fit: contain; background: #b5bec1; display: block; cursor: zoom-in;" alt="Exploded View">
      <p class="fig-caption">Full Assembly Cross-Section</p>
    </div>
  </div>

  <hr>

  <h3>2. Regenerative Cooling</h3>
  <p>
    The RP-1 fueled regenerative cooling ensures the chamber remains cool enough during the specified burn duration.
  </p>
  <ul style="margin-bottom: 30px;">
    <li><strong>Counter-Flow Path:</strong> The RP-1 is injected at its highest pressure at the end of the converging-diverging nozzle. As it absorbs heat and expands through the counter-flow regenerative channels, the natural pressure gradient forces the fuel upward directly into the injector RP-1 manifold, priming it for entrance into the impingement orifices.</li>
  </ul>

  <hr>

  <h3>3. Phase II Integration (Ignition & Mounting)</h3>
  <p>
    When the primary thermodynamic and fluid routing architectures are completed, the design focus will shift toward the ignition system and test stand integration.
  </p>
  <ul style="margin-bottom: 50px;">
    <li><strong>Ignition method:</strong> An Augmented Spark Igniter (ASI) has been selected for engine startup. The ASI housing has been included in the injector, but the ASI itself is still undergoing design</li>
    <li><strong>Test Stand Hardpoints & Instrumentation:</strong> The next design will introduce structural revisions to allow for test stand mounting, alongside dedicated instrumentation taps (static pressure transducers and thermocouples) along the chamber walls.</li>
    <li>The plumbing system and specific pressurant tanks must also be finalized</li>
  </ul>

</div>
