---
layout: project
title: Wind Turbine FEA
permalink: /analysis/WindTurbineFEA/
description: "Structural analysis of turbine blade loads."
technologies: [ANSYS Mechanical]
---

<div class="summary-box">
  <strong>Objective:</strong> To validate the structural integrity of the wind turbine using the results obtained from the <a href="{{ '/analysis/WindTurbineCFD/' | relative_url }}">wind turbine CFD analysis</a>
</div>
### 1. Engineering Data
**Materials:** A custom named material (named homogenous orthotropic; custom inputted youngs modulus and shear modulus) that represents the real material for a wind turbine blade.

<hr>

### 2. Geometry
The geometry is the wind turbine blade itself, and does not contain the fluid that surrounds the blade like the CFD analysis did.

<div class="figure-center">
<img src="{{ '/assets/images/BladeGeom.jpg' | relative_url }}" alt="Blade geometry" class="img-fluid border rounded">
</div>

<hr>

### 3. Model & Mesh
This mesh, due to the shape of the blade, was able to be made much more uniform with the majority of the elements conforming to a skewness of less than 10%. In order to obtain such a uniform mesh, a face meshing was utilized on the blade surface, as well as a custom mesh size of .2 m.
<div class="figure-center">
<img src="{{ '/assets/images/BladeMesh.jpg' | relative_url }}" alt="Blade mesh" class="img-fluid border rounded">
</div>

<hr>

### 4. Results
I used ANSYS to solve the mathematical model to find the deformation and stress in the wind turbine as a result of the pressures and forces as a result of the fluid the blade encounters. I found that the deformation was in the proper direction, so the FEA served as a confirmation that my CFD analysis was correct. Below, the results for the deformation and the Von-Mises Stress are shown. As illustrated, the maximum deformation occurs at the end of the blade (~.4 m) and the highest area of stress occurs at roughly 1/4 and 3/4 of the length of the blade.
<div class="row mt-4">

  <div class="col-md-6 mb-3">
    <img 
      src="{{ '/assets/images/WTDef.jpg' | relative_url }}" 
      class="img-fluid border rounded" 
      style="aspect-ratio: 16/9; width: 100%; object-fit: cover; object-position: center;"
      alt="Inlets">
    <p class="fig-caption"><i>Deformation</i></p>
  </div>

  <div class="col-md-6 mb-3">
    <img 
      src="{{ '/assets/images/WTDefProbe.jpg' | relative_url }}" 
      class="img-fluid border rounded" 
      style="aspect-ratio: 16/9; width: 100%; object-fit: cover; object-position: center;"
      alt="Walls">
    <p class="fig-caption"><i>Deformation with probed values</i></p>
  </div>

  <div class="col-md-6 mb-3">
    <img 
      src="{{ '/assets/images/WTStress.jpg' | relative_url }}" 
      class="img-fluid border rounded" 
      style="aspect-ratio: 16/9; width: 100%; object-fit: cover; object-position: center;"
      alt="Inlets">
    <p class="fig-caption"><i>Von-Mises stress</i></p>
  </div>

  <div class="col-md-6 mb-3">
    <img 
      src="{{ '/assets/images/WTStressProbe.jpg' | relative_url }}" 
      class="img-fluid border rounded" 
      style="aspect-ratio: 16/9; width: 100%; object-fit: cover; object-position: center;"
      alt="Walls">
    <p class="fig-caption"><i>Von-Mises Stress with probed values</i></p>
  </div>
</div>
