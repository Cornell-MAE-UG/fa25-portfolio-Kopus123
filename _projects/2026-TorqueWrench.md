---
layout: project
title: Torque Wrench Design
description: Design of a 3/8" drive, 600 in-lbf horizontally indicating torque wrench using hand calculations, CAD, and FEA (MAE 3270).
permalink: /projects/torque-wrench/
image: /assets/images/TorqueWrench/render.png
image_fit: contain
image_bg: "#b2b2b2"
hide_header_image: true
technologies: [Python (NumPy), Ansys Granta, Mechanics of Materials]
---

<div style="clear: both;"></div>

<div class="summary-box">
  <h4>At a Glance</h4>
  <ul>
    <li><strong>Goal:</strong> design a non-ratcheting, 3/8" drive, horizontally indicating torque wrench rated for 600 in-lbf that deflects as much as possible at the rated torque</li>
    <li><strong>What I did:</strong> wrote a Python script that sweeps handle length and cross-section, keeps only the designs that meet every requirement, and picks the one with the smallest volume</li>
    <li><strong>Result:</strong> an aluminum 6061-T6 handle (L = 29.5 in, 0.75 × 0.5 in cross-section) that meets all four requirements by hand calculation, with 1.025 in of deflection at 600 in-lbf (1.290 in in ANSYS)</li>
    <li><strong>Course:</strong> MAE 3270, Fall 2026</li>
  </ul>
</div>

### Design Requirements
<div class="table-wrap">
<table class="spec-table">
  <tr><th>Requirement</th><th>Target</th></tr>
  <tr><td>Load point deflection at 600 in-lbf</td><td>≥ 1 in</td></tr>
  <tr><td>Static (yield or brittle) safety factor, X<sub>o</sub></td><td>≥ 2</td></tr>
  <tr><td>Crack growth safety factor, X<sub>K</sub> (0.04 in initial crack)</td><td>≥ 2</td></tr>
  <tr><td>Fatigue safety factor, X<sub>S</sub> (±600 in-lbf, 10<sup>5</sup> cycles)</td><td>≥ 1.5</td></tr>
</table>
</div>
<p>Secondary goals: low cost, good machinability, low weight, recyclable, and corrosion resistant.</p>

---

### 1. Baseline Design

<div class="row mt-3 mb-4 justify-content-center">
  <div class="col-md-10 col-12 mb-4 text-center">
      <img src="{{ '/assets/images/TorqueWrench/baseline_cad.png' | relative_url }}" class="img-fluid border rounded" style="width: 100%; height: auto; display: block; cursor: zoom-in;" alt="Baseline CAD model with dimensions">
    <p style="text-align: center; font-size: 0.9rem; padding: 10px; margin: 0; background: #f9f9f9;">Baseline design: L = 16 in, h = 0.45 in, b = 0.5 in</p>
  </div>
</div>

<p>Baseline inputs (given):</p>
<div class="table-wrap">
<table class="spec-table">
  <tr><th>Parameter</th><th>Value</th></tr>
  <tr><td>Material</td><td>M42 steel</td></tr>
  <tr><td>Rated torque, M</td><td>600 in-lbf</td></tr>
  <tr><td>Length from drive to load, L</td><td>16 in</td></tr>
  <tr><td>Width, h</td><td>0.45 in</td></tr>
  <tr><td>Thickness, b</td><td>0.5 in</td></tr>
  <tr><td>Young's modulus, E</td><td>32 × 10<sup>6</sup> psi</td></tr>
  <tr><td>Poisson's ratio, ν</td><td>0.29</td></tr>
  <tr><td>Tensile strength</td><td>370 ksi</td></tr>
  <tr><td>Fracture toughness, K<sub>IC</sub></td><td>15 ksi√in</td></tr>
  <tr><td>Fatigue strength (10<sup>5</sup> cycles, R = −1)</td><td>150 ksi</td></tr>
</table>
</div>

#### 1.1 Results
<div class="table-wrap">
<table class="spec-table">
  <tr><th></th><th>Hand calculation</th><th>FEA (ANSYS)</th></tr>
  <tr><td>Maximum normal stress</td><td>35.56 ksi</td><td>1,873.7 MPa (271.8 ksi)*</td></tr>
  <tr><td>Load point deflection</td><td>0.421 in</td><td>11.54 mm (0.4545 in)</td></tr>
</table>
</div>
<p style="font-size: 0.9rem;"><em>*As in my design, this peak sits at the corner where the fixed support on the drive meets the handle, a stress singularity, so the peak value is not a physical stress.</em></p>

<div class="row mt-3 mb-4 justify-content-center">
  <div class="col-md-6 col-12 mb-4 text-center">
      <img src="{{ '/assets/images/TorqueWrench/baseline_max_principal.png' | relative_url }}" class="img-fluid border rounded" style="width: 100%; height: auto; display: block; cursor: zoom-in;" alt="Baseline: maximum principal (normal) stress">
    <p style="text-align: center; font-size: 0.9rem; padding: 10px; margin: 0; background: #f9f9f9;">Baseline: maximum principal (normal) stress</p>
  </div>
  <div class="col-md-6 col-12 mb-4 text-center">
      <img src="{{ '/assets/images/TorqueWrench/baseline_total_deformation.png' | relative_url }}" class="img-fluid border rounded" style="width: 100%; height: auto; display: block; cursor: zoom-in;" alt="Baseline: total deformation, maximum at the load point">
    <p style="text-align: center; font-size: 0.9rem; padding: 10px; margin: 0; background: #f9f9f9;">Baseline: total deformation, maximum at the load point</p>
  </div>
</div>

<details class="deep-dive">
<summary>Additional baseline FEA results (von Mises stress and safety factor)</summary>
<div class="row mt-3 mb-4 justify-content-center">
  <div class="col-md-6 col-12 mb-4 text-center">
      <img src="{{ '/assets/images/TorqueWrench/baseline_von_mises.png' | relative_url }}" class="img-fluid border rounded" style="width: 100%; height: auto; display: block; cursor: zoom-in;" alt="Baseline: equivalent (von Mises) stress near the drive">
    <p style="text-align: center; font-size: 0.9rem; padding: 10px; margin: 0; background: #f9f9f9;">Baseline: equivalent (von Mises) stress near the drive</p>
  </div>
  <div class="col-md-6 col-12 mb-4 text-center">
      <img src="{{ '/assets/images/TorqueWrench/baseline_safety_factor.png' | relative_url }}" class="img-fluid border rounded" style="width: 100%; height: auto; display: block; cursor: zoom-in;" alt="Baseline: safety factor based on yield">
    <p style="text-align: center; font-size: 0.9rem; padding: 10px; margin: 0; background: #f9f9f9;">Baseline: safety factor based on yield</p>
  </div>
</div>
</details>

#### 1.2 Questions
<p><strong>1. How do the FEA and hand-calculated maximum normal stresses compare? If they differ significantly, why?</strong></p>
<p>The hand-calculated max stresses are significantly lower than the max FEA-computed stresses. This is because there is a singularity where the fixed boundary condition meets the free part of the wrench (starting at the fillet), so the line in which that transition occurs, and therefore the mesh cells that go through it, has a significantly higher stress that depends mostly on how refined the mesh is. My model uses well over 300k cells, so the cells are very small and therefore report a much higher stress there than what actually exists, so in this case the hand calcs have a more reasonable max stress.</p>

<p><strong>2. How do the FEA and hand-calculated displacements compare? If they differ, why?</strong></p>
<p>The FEA analysis displays a .011544 m max deflection, or .45 in. This is slightly higher than the calculated .421 in from beam theory. The FEA results in a higher deflection because of the FEA incorporating both fewer assumptions and the actual geometry, both of which hand calculations do not capture. More specifically, the hand calculations assume that the end of the torque wrench is rigidly clamped to a wall (i.e., no clamped drive), so more area is clamped and at a different orientation than the drive. The FEA eliminates the error caused by these assumptions.</p>

---

### 2. My Design

#### 2.1 Results

<p><strong>Hand-calculated dimensions</strong></p>
<p>My script swept L from 1 to 29.5 in, b from 0.25 to 4.75 in, and h from 0.75 to 9.75 in. It kept every combination that met all four requirements and selected the minimum-volume design:</p>
<div class="table-wrap">
<table class="spec-table">
  <tr><th>Dimension</th><th>Value</th></tr>
  <tr><td>Length from drive to load, L</td><td>29.5 in</td></tr>
  <tr><td>Width (bending direction), h</td><td>0.75 in</td></tr>
  <tr><td>Thickness, b</td><td>0.5 in</td></tr>
  <tr><td>Handle volume (L × h × b)</td><td>11.06 in<sup>3</sup></td></tr>
  <tr><td>Force at L for 600 in-lbf</td><td>20.3 lbf (90.5 N)</td></tr>
</table>
</div>

<details class="deep-dive">
<summary>Design script (Python)</summary>
<pre><code class="language-python">import numpy as np
#design inputs
T = 600 #in*lbf
Xo = 2
Xk = 2
Xs = 1.5
E = 9.66e6 #psi
tensilestr = 42100 #psi
#delta = 1 #inch
KIC = 27300 #fracture toughness in psi
a = .04 #inch
N = 1e5
# sa =  20200 #stress amplitude in psi from granta
#spf = 92100 #sigma prime f, psi geminiing it instead of Zehnding it
#b = -.1034 #ty gemini
N1,S1 = 100000,20500#(100000,20500), (1e7,14900)
N2,S2 = 1e7, 14900
b = np.log(S1/S2)/np.log(N1/N2)
spf = S1/((2*N1))**b #now we Zehndin it
sf7 = 16200 #psi
sy = 34800 #psi
#try a bunch of lengths:
def granta_sa(N, su=tensilestr, sy=sy, elong=10, E=E, Sf7=sf7, R=-1):
    """
    Granta estimated stress amplitude at N cycles.
    params:
    N: number of cycles
    su, sy, Sf7 : tensile, yield, fatigue strength at 1e7 (same stress units)
    elong       : elongation in %
    E           : Young's modulus in the SAME units as the stresses
    R           : stress ratio (-1 = fully reversed) DON'T CHANGE
    """
    e = elong/100
    sfB = su*(1 + e)                       # true fracture strength estimate
    plastic = (sfB - sy)/(np.log(1 + e) - sy/E) * np.log(1 + e) * (2*N)**-0.6
    bG = np.log10(Sf7/sfB)/np.log10(2e7)   # elastic slope, anchored at 1e7
    elastic = sfB*(2*N)**bG
    sar = plastic + elastic                # fully reversed amplitude
    return su/((1 + R)/(1 - R) + su/sar)

dims = []
for l in np.arange(1,30,.5):
    L = l
    for bb in np.arange(.25,5,.25):
        bw = bb
        for hh in np.arange(.75,10,.25):
            h = hh
            P = T/L
            I = (bw*h**3)/12
            deltareal = (P*L**3)/(3*E*I)
            smax = (T*h)/(2*I)
            sa = (T*h)/(2*I)
            Nf = .5*(np.sqrt(smax*sa)/spf)**(1/b)
            alph = a/h
            F = (1.99-alph*(1-alph)*(2.15-3.93*alph+2.7*alph**2))/(np.sqrt(np.pi)*(1+2*alph)*(1-alph)**(3/2)) #holy formula
            sb = (T*h)/(2*I)
            KI = F*sb*np.sqrt(np.pi*a)
            if sb &lt; sy/Xo and int(Nf) &gt; Xs*N and deltareal &gt; 1 and KI &lt;= (KIC/Xk):
                dims.append([L,h,bw,L*h*bw])
print(f"Available dimensions: {dims}")
if len(dims) == 1:
    print("Bro got the one in 14000605")
vols = []
for i in dims:
    vol = i[3]
    vols.append(vol)
try:
    minimum = min(vols)
except:
    print("No dimensions satisfy the requirements, so ur cooked")
results = []
if vols:
    for i in range(len(vols)):
        if vols[i] == minimum:
            results.append(dims[i])
    #idx = vols.index(min(vols))
    print(f"dimensions that satisfy conditions with the minimum volume: {results[0]}  [L,h,bw,volume]")
    print(f"resulting force: {T/results[0][0]} lbf or {4.44822*T/results[0][0]} Newtons")
    #print(dims[idx])
    for i in range(5):
        n = i + 3
        NN = 10**n
        sigmaa = granta_sa(NN)
        sigmaa2 = spf*(2*NN)**b
        print(f"Stress amplitude for AL at 10^{n} cycles: {int(sigmaa)} psi granta (upper bound), {int(sigmaa2)} psi lower")</code></pre>
</details>

<p><strong>CAD model</strong></p>
<div class="row mt-3 mb-4 justify-content-center">
  <div class="col-md-10 col-12 mb-4 text-center">
      <img src="{{ '/assets/images/TorqueWrench/my_design_cad.png' | relative_url }}" class="img-fluid border rounded" style="width: 100%; height: auto; display: block; cursor: zoom-in;" alt="My design CAD model with dimensions">
    <p style="text-align: center; font-size: 0.9rem; padding: 10px; margin: 0; background: #f9f9f9;">My design: L = 29.5 in, h = 0.75 in, b = 0.5 in</p>
  </div>
</div>

<p><strong>Material</strong></p>
<p>Material: aluminum 6061-T6. Why I chose it: It is light, cheap, corrosion resistant, recyclable, and I've worked with it a lot.</p>
<div class="table-wrap">
<table class="spec-table">
  <tr><th>Property</th><th>Value</th></tr>
  <tr><td>Young's modulus, E</td><td>9.66 × 10<sup>6</sup> psi</td></tr>
  <tr><td>Poisson's ratio, ν</td><td>0.33</td></tr>
  <tr><td>Yield strength</td><td>34.8 ksi</td></tr>
  <tr><td>Tensile strength</td><td>42.1 ksi</td></tr>
  <tr><td>Elongation</td><td>10%</td></tr>
  <tr><td>Fracture toughness, K<sub>IC</sub></td><td>27.3 ksi√in</td></tr>
  <tr><td>Fatigue strength (10<sup>5</sup> cycles, R = −1)</td><td>20.5 ksi</td></tr>
  <tr><td>Fatigue strength (10<sup>7</sup> cycles, R = −1)</td><td>14.9–16.2 ksi</td></tr>
  <tr><td>Density</td><td>2700 kg/m<sup>3</sup> (0.0975 lb/in<sup>3</sup>)</td></tr>
</table>
</div>

<p>Fatigue strength (stress amplitude, R = −1) at different lives. The upper bound is Granta's estimate; the lower bound is a Basquin fit through Granta's data at 10<sup>5</sup> and 10<sup>7</sup> cycles. I designed to the lower bound.</p>
<div class="table-wrap">
<table class="spec-table">
  <tr><th>Cycles</th><th>Granta estimate (upper)</th><th>Basquin fit (lower)</th></tr>
  <tr><td>10<sup>3</sup></td><td>28.9 ksi</td><td>28.2 ksi</td></tr>
  <tr><td>10<sup>4</sup></td><td>25.0 ksi</td><td>24.0 ksi</td></tr>
  <tr><td>10<sup>5</sup></td><td>21.6 ksi</td><td>20.5 ksi</td></tr>
  <tr><td>10<sup>6</sup></td><td>18.7 ksi</td><td>17.5 ksi</td></tr>
  <tr><td>10<sup>7</sup></td><td>16.2 ksi</td><td>14.9 ksi</td></tr>
</table>
</div>

<p><strong>Loads and boundary conditions</strong></p>
<div class="row mt-3 mb-4 justify-content-center">
  <div class="col-md-6 col-12 mb-4 text-center">
      <img src="{{ '/assets/images/TorqueWrench/fixed_support.png' | relative_url }}" class="img-fluid border rounded" style="width: 100%; height: auto; display: block; cursor: zoom-in;" alt="Fixed support on the faces of the square drive">
    <p style="text-align: center; font-size: 0.9rem; padding: 10px; margin: 0; background: #f9f9f9;">Fixed support on the faces of the square drive</p>
  </div>
  <div class="col-md-6 col-12 mb-4 text-center">
      <img src="{{ '/assets/images/TorqueWrench/force.png' | relative_url }}" class="img-fluid border rounded" style="width: 100%; height: auto; display: block; cursor: zoom-in;" alt="90.472 N force on the end of the handle (600 in-lbf about the drive)">
    <p style="text-align: center; font-size: 0.9rem; padding: 10px; margin: 0; background: #f9f9f9;">90.472 N force on the end of the handle (600 in-lbf about the drive)</p>
  </div>
</div>

<p><strong>FEA results</strong></p>
<div class="row mt-3 mb-4 justify-content-center">
  <div class="col-md-10 col-12 mb-4 text-center">
      <img src="{{ '/assets/images/TorqueWrench/max_principal.png' | relative_url }}" class="img-fluid border rounded" style="width: 100%; height: auto; display: block; cursor: zoom-in;" alt="Maximum principal (normal) stress contour">
    <p style="text-align: center; font-size: 0.9rem; padding: 10px; margin: 0; background: #f9f9f9;">Maximum principal (normal) stress contour</p>
  </div>
</div>

<div class="row mt-3 mb-4 justify-content-center">
  <div class="col-md-10 col-12 mb-4 text-center">
      <img src="{{ '/assets/images/TorqueWrench/total_deformation.png' | relative_url }}" class="img-fluid border rounded" style="width: 100%; height: auto; display: block; cursor: zoom-in;" alt="Total deformation, maximum at the load point">
    <p style="text-align: center; font-size: 0.9rem; padding: 10px; margin: 0; background: #f9f9f9;">Total deformation, maximum at the load point</p>
  </div>
</div>

<details class="deep-dive">
<summary>Additional FEA results (von Mises stress and safety factor)</summary>
<div class="row mt-3 mb-4 justify-content-center">
  <div class="col-md-6 col-12 mb-4 text-center">
      <img src="{{ '/assets/images/TorqueWrench/von_mises.png' | relative_url }}" class="img-fluid border rounded" style="width: 100%; height: auto; display: block; cursor: zoom-in;" alt="Equivalent (von Mises) stress near the drive">
    <p style="text-align: center; font-size: 0.9rem; padding: 10px; margin: 0; background: #f9f9f9;">Equivalent (von Mises) stress near the drive</p>
  </div>
  <div class="col-md-6 col-12 mb-4 text-center">
      <img src="{{ '/assets/images/TorqueWrench/safety_factor.png' | relative_url }}" class="img-fluid border rounded" style="width: 100%; height: auto; display: block; cursor: zoom-in;" alt="Safety factor based on yield">
    <p style="text-align: center; font-size: 0.9rem; padding: 10px; margin: 0; background: #f9f9f9;">Safety factor based on yield</p>
  </div>
</div>
</details>
<div class="table-wrap">
<table class="spec-table">
  <tr><th></th><th>Hand calculation</th><th>FEA (ANSYS)</th></tr>
  <tr><td>Maximum normal stress</td><td>12.8 ksi</td><td>1,225.5 MPa (177.7 ksi)*</td></tr>
  <tr><td>Load point deflection</td><td>1.025 in</td><td>32.77 mm (1.290 in)</td></tr>
</table>
</div>
<p style="font-size: 0.9rem;"><em>*This peak sits at the corner where the fixed support on the drive meets the handle. That sharp corner at the edge of a fixed boundary is a stress singularity: the computed stress keeps rising as the mesh is refined, so the peak value is not a physical stress.</em></p>

<p><strong>Requirement check</strong></p>
<div class="table-wrap">
<table class="spec-table">
  <tr><th>Requirement</th><th>Target</th><th>My design (hand calc)</th></tr>
  <tr><td>Load point deflection</td><td>≥ 1 in</td><td>1.025 in (FEA: 1.290 in)</td></tr>
  <tr><td>Static safety factor, X<sub>o</sub></td><td>≥ 2</td><td>2.72</td></tr>
  <tr><td>Crack growth safety factor, X<sub>K</sub></td><td>≥ 2</td><td>5.75</td></tr>
  <tr><td>Fatigue safety factor, X<sub>S</sub></td><td>≥ 1.5</td><td>1.60</td></tr>
</table>
</div>

<p><strong>Weight, cost, and sustainability</strong></p>
<div class="table-wrap">
<table class="spec-table">
  <tr><th>Factor</th><th>My design</th></tr>
  <tr><td>Weight (handle, L × h × b)</td><td>1.08 lb</td></tr>
  <tr><td>Material cost</td><td>$3.50 to $5 per kg</td></tr>
  <tr><td>Recyclable</td><td>Yes</td></tr>
  <tr><td>Machinability</td><td>Easy machinability</td></tr>
  <tr><td>Corrosion resistance (fresh water)</td><td>Yes</td></tr>
</table>
</div>

#### 2.2 Reflection
<p><strong>1. What other environmental, economic, safety, or aesthetic factors would you consider in a design that you were going to manufacture and sell?</strong></p>
<p>The edges need to be deburred or rounded to prevent the user from being cut during use. There should also be a rubber (or similar material) handle so that it is relatively comfortable to use. Normally, a design would be iterated on, which for the purposes of this assignment is not the case. During the final iterations, I would try to make the wrench shorter so it is more aesthetic. There also needs to be a gauge on it to read the deflection during use, which is the entire use of a torque wrench. Finally, if this were to become a product, it would need to be mass-producible and therefore as cheap as possible without violating any of the design criteria.</p>

<p><strong>2. What additional information, knowledge, and skills would you need to fully design, cost, and manufacture such a torque wrench?</strong></p>
<p>I think there would need to be more design criteria, such as who this is being marketed to, and what new problem this solves, as there are many torque wrenches that already exist. Then the product could be unique in that regard. Though I give a range for the aluminum, there is a good chance that the price is different, so that needs additional information from vendors. The next is the method of manufacturing. If it is made in house (for whatever company I am a part of), then it would be much cheaper than outsourcing. If made in house, I would need to have and know how to use the proper machinery required to manufacture it. I would also need knowledge of the proper tolerance allowances for the various different parts.</p>

<p><strong>3. Beyond Google searching and AI queries, and if your job depended on it, how would you acquire the requisite knowledge and skills, and where might you find the needed information?</strong></p>
<p>If I were doing this for a job, chances are there are many different people of different disciplines to help me with this design. If there are design questions, I could ask a more experienced engineer. For machining, I would ask one of the employees that work in that department for insight. For cost and vendor-related questions, I could ask supply chain engineers/managers, as that is what they are heavily experienced in. Finally, for mass production, I could ask systems or industrial engineers for insight. Outside of people, there are likely many research papers available publicly to help support my design. Throughout the design process, I anticipate that I would also look at many existing designs to help as well.</p>

<p><strong>4. Why is lifelong learning essential for engineers, and how do you envision approaching continuous learning throughout your career?</strong></p>
<p>Without lifelong learning, an individual cannot meaningfully progress, even if tools such as AI do increasingly complex work, as the credibility of the engineer would become weaker as AI advances and they don't, as they cannot reliably check the generated information with certainty. Additionally, if many engineers do not learn continuously throughout their lives, then eventually I think society will reach a stagnation point in which we cannot advance anymore, because too few people have the proper experience to advance society.</p>
<p>I anticipate continuous learning throughout my life by not only stopping at my college life, but also learning greatly from the jobs that I will take in the future. I once heard from the COO of a certain company that it is good to switch jobs every 5 or so years so that you may get new experiences and so that you do not stagnate your advancement as an engineer and as a person. I believe that is a good approach to have when experiencing technical stagnation. If life allows, I might also get a master's degree in either engineering management or mechanical/aerospace engineering to further my theoretical and designing knowledge. As per AI, I am also making more of an effort to try to ask it fewer questions that I could answer or figure out myself after some time of work or thinking, as I think that will overall help me in achieving depth in certain specific disciplines that I find interest in, such as mechanical design and CFD. I only would like to use AI as a tool to aid my work, not to figure it out for me.</p>

<div id="imageModal" class="modal">
  <span class="close-btn">&times;</span>
  <img class="modal-content" id="modalImg" onclick="event.stopPropagation()">
  <div id="caption"></div>
</div>
