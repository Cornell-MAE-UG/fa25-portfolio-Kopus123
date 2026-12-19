---
layout: project
title: Satellite Control Modeling (MAE 3260)
description: Modeling and control of a geosynchronous satellite's velocity, attitude, and ground tracking (MAE 3260 group project).
permalink: /projects/satellite-control/
image: /assets/images/SatelliteControl/satellite.jpg
hide_header_image: true
technologies: [MAE 3260 System Dynamics]
coursework_date: 2026-12-11
fig_column: true
math: true
---

<div style="clear: both;"></div>

<h2 class="page-subtitle">Catching Jensen Huang Lacking</h2>
<p>By: Rishabh Dholakia, Wasif Atcha, Ahmed Arif, Harrison Cai</p>

<div class="sim-launch">
  <a href="{{ '/sims/satellite-control.html' | relative_url }}" class="sim-launch-img">
    <img src="{{ '/assets/images/SatelliteControl/sim_preview.jpg' | relative_url }}" alt="Interactive satellite attitude control simulation">
  </a>
  <div class="sim-launch-body">
    <p class="sim-launch-title">Interactive simulation</p>
    <p>The attitude loop from this report, simulated live in the browser: our ODEs, the solar radiation disturbance torque, and the pole-placement gains, integrated with RK4. Change the gains, the target, or the disturbance and watch the satellite and reaction wheel respond.</p>
    <a class="sim-launch-btn" href="{{ '/sims/satellite-control.html' | relative_url }}">Launch the simulation &rarr;</a>
  </div>
</div>

<p><strong>Topic Of Interest: Satellite</strong></p>
<p><strong>List of MAE 3260 concepts or skills used in this group work:</strong></p>
<ul>
<li>ODE modeling from force and moment balances (translation and rotation)</li>
<li>Laplace transforms and transfer functions</li>
<li>Block diagrams with disturbance inputs</li>
<li>PI and PID control, including internal feedback</li>
<li>Steady-state error and disturbance rejection</li>
<li>Second-order response metrics (overshoot, settling time, etc.)</li>
<li>Pole placement and dominant-pole approximation</li>
<li>State-space representation</li>
</ul>

<p><strong>Abstract:</strong> System Dynamics allows us to analyze the control of various systems. Satellites are one such system, which require control systems in order to maintain attitude, altitude, and velocity. We can use such a system to theoretically track Jensen Huang on the Earth so long as he walks on the 2D line seen by our geosynchronous (equatorial) orbit and our planar assumptions. We will analyze increasingly complex control systems of the satellite, starting with velocity control, attitude control, and then ground tracking. Closed-feedback systems are essential for satellites because of the presence of external disturbances, including radiation, atmospheric drag, and perturbations in altitude.</p>

<hr>

### System Overview and Mathematical Model

<p>This system is a satellite in orbit where the goal is to track (a person) on earth. We choose to have the satellite in geosynchronous orbit, meaning a point (said person’s house) is always right under the satellite. We want the satellite to point towards some reference angle (which is calculated from the position on earth). We need to control our angle response to point in the right direction, and our velocity to stay in the same geosynchronous orbit.</p>

<p>We make some assumptions for our formulation:</p>
<ul>
<li>Circular orbit at \(h = 35{,}786\) km</li>
<li>The translational and rotational velocities are decoupled</li>
<li>2D single-axis rotation</li>
</ul>

<div style="margin: 18px 0;"><img src="{{ '/assets/images/SatelliteControl/report_01.jpeg' | relative_url }}" alt="Report figure 1" style="width: 100%; max-width: 100%; height: auto; display: block; margin: 0 auto; cursor: zoom-in;"></div>
<p class="fig-caption">Figure 1: Pointing geometry, showing the satellite angle \(\theta\), the target angle \(\theta_{ref}\), and the error \(\theta_e\).</p>

<p><strong>Relevant Parameters:</strong></p>
<p><strong>Orbit and Geometry:</strong><br>
\(h\) - geosynchronous altitude above Earth’s surface (35,786 km)<br>
\(R_E\) - Earth radius (6371 km)<br>
\(r\) - Orbit radius \((R_E + h)\) = (42,164 km)<br>
\(v_{ref}\) - Necessary velocity to stay in geosynchronous orbit (3.075 km/s)</p>
<p>\(\theta\) = angle of satellite<br>
\(\theta_{ref}\) = angle corresponding to target<br>
\(\theta_e\) = difference/error in angle between satellite and target</p>

<p><strong>Satellite:</strong><br>
\(m\) - Satellite mass<br>
\(J\) - Moment of inertia about the pointing axis<br>
\(J_w\) - Wheel inertia</p>
<p>\(F_d\) = Disturbance force applied on satellite<br>
\(\tau_d\) = Disturbance torque applied on satellite</p>

<p><strong>Models (Open Loop):</strong></p>
<p>Using basic force and moment balances with Newton’s second law, we formulate the open loop ODEs for both the translational velocity and angular position:</p>

<p>Translation:</p>
<div class="eqn" data-n="(1)" style="margin: 18px 0;"><img src="{{ '/assets/images/SatelliteControl/report_02.jpeg' | relative_url }}" alt="Report figure 2" style="width: 48%; max-width: 100%; height: auto; display: block; margin: 0 auto; cursor: zoom-in;"></div>
<p>Rotation:</p>
<div class="eqn" data-n="(2)" style="margin: 18px 0;"><img src="{{ '/assets/images/SatelliteControl/report_03.jpeg' | relative_url }}" alt="Report figure 3" style="width: 46%; max-width: 100%; height: auto; display: block; margin: 0 auto; cursor: zoom-in;"></div>

<p><strong>Models (Closed Loop):</strong></p>
<p>For translation, we pick a PI control. We add integral control to remove the steady state error, since it is important for us to be mostly at our reference velocity so we stay in geosynchronous orbit. We don’t add derivative control because our velocity is a first order system so there’s no overshoot to damp.</p>
<div class="eqn" data-n="(3)" style="margin: 18px 0;"><img src="{{ '/assets/images/SatelliteControl/report_04.jpeg' | relative_url }}" alt="Report figure 4" style="width: 100%; max-width: 100%; height: auto; display: block; margin: 0 auto; cursor: zoom-in;"></div>
<p>For rotation, we pick a PID control. We need the integral control to remove the steady state error that would be induced by the disturbances. We also need derivative control because this is a second order system, and so we need \(K_d\) to induce “damping” and prevent large overshoot and forever unstable oscillations.</p>
<div class="eqn" data-n="(4)" style="margin: 18px 0;"><img src="{{ '/assets/images/SatelliteControl/report_05.jpeg' | relative_url }}" alt="Report figure 5" style="width: 100%; max-width: 100%; height: auto; display: block; margin: 0 auto; cursor: zoom-in;"></div>

<hr>

### Determining Reference Values and Justification of Internal Feedback Control

<p>The design of our closed-loop control system largely depends on the operational requirements of our satellite. Our satellite is designed for Earth surface tracking from a geosynchronous orbit. This simplifies velocity control in our two-dimensional model, as the reference orbital velocity remains constant at approximately 3.07 km/s. As established in the governing equations, we utilize proportional-integral (PI) control for orbital velocity regulation in the presence of external disturbances.</p>
<p>Unlike the orbital velocity reference, the attitude reference is not necessarily constant and can vary with time as the observation target moves along Earth's surface. Determining the reference attitude is therefore a guidance problem rather than a control problem. The desired attitude is supplied by a separate guidance subsystem that utilizes available positional information, while onboard sensors provide measurements for estimating the satellite's actual attitude and angular velocity.</p>
<p>For the purposes of designing our feedback control system, we assume that both the satellite's orbital position and the position of the observation target on Earth's surface are known. We utilize the Earth Surface Tracking attitude reference mode described by Pereira and Fialho [1, Sec. IV-B] to determine the desired satellite orientation relative to the observation target. Since our two-dimensional model restricts motion to the equatorial plane, only the relative longitude of the observation target is required, allowing us to determine the reference attitude using simple trigonometric relationships.</p>
<div style="margin: 18px 0;"><img src="{{ '/assets/images/SatelliteControl/report_06.png' | relative_url }}" alt="Report figure 6" style="width: 75%; max-width: 100%; height: auto; display: block; margin: 0 auto; cursor: zoom-in;"></div>
<p class="fig-caption">Figure 2: Reference attitude computed from the target’s position on Earth.</p>
<p>We implement proportional-integral-derivative (PID) control with internal feedback for attitude regulation and conventional PI control for orbital velocity regulation. For the PID controller, the internal feedback formulation applies proportional and derivative control directly to the system outputs and their derivatives, while integral control acts on the accumulated tracking error.</p>
<p>The primary motivation for incorporating internal feedback for attitude control is to eliminate finite zeros from the reference-to-output transfer functions of both subsystems without altering their characteristic equations. Since zeros can significantly influence transient response characteristics, their elimination allows for more accurate predictions of settling time and overshoot based on pole locations. This facilitates controller design through dominant pole placement, particularly for the third-order closed-loop attitude subsystem, which can be approximated as a second-order system through appropriate placement of its non-dominant pole. Internal feedback also avoids abrupt proportional and derivative control responses to sudden changes in the reference attitude.</p>
<p>Although PID control is commonly employed in regulation problems involving fixed reference values, it can also be implemented for time-varying references, provided that the reference changes sufficiently slowly relative to the dominant time constant of the closed-loop system. Given the large orbital altitude of a geosynchronous satellite, we assume that the motion of the observation target produces relatively slow variations in the desired attitude. Under this assumption, fixed-gain PID control with internal feedback is considered appropriate for our preliminary model. However, its tracking performance must be verified through numerical simulation, as eliminating finite zeros does not inherently improve time-varying reference tracking. More advanced tracking techniques may be considered for demanding tracking requirements but are beyond the scope of this course.</p>

<hr>

### State-Space Representation

<p>The governing equations of motion and previously defined feedback control laws are combined into a closed-loop state-space representation. The original physical system consists of three states corresponding to angular position, angular velocity, and orbital velocity. The implementation of integral control in both subsystems introduces two additional states representing the accumulated attitude and velocity tracking errors, resulting in a fifth-order closed-loop system.</p>
<p>The distinction between internal feedback for attitude control and conventional PI control for orbital velocity is reflected in the structure of the state-space matrices. The proportional and derivative feedback terms are incorporated into the state matrix. While the reference attitude influences the system exclusively through its integral state, the reference velocity influences the system through both proportional and integral control, introducing an additional nonzero entry in the input matrix. External disturbance forces and torques enter through the translational and rotational equations of motion, respectively.</p>
<p>Under the assumptions of planar motion, constant satellite mass and moment of inertia, and a fixed orbital radius, the rotational and translational dynamics are modeled independently. Although the reference attitude may vary with time, the governing state-space matrices remain constant, allowing the system to be classified as linear time-invariant (LTI).</p>
<p>The state-space representation allows for the analysis of closed-loop stability, reference tracking, disturbance rejection, and transient response. Furthermore, the decoupled structure of the system allows the controller gains for each subsystem to be determined independently through pole placement. The elimination of finite zeros through internal feedback further simplifies this design process by allowing the reference-to-output transient response to be characterized primarily by the closed-loop pole locations</p>
<div class="eqn" data-n="(5)" style="margin: 18px 0;"><img src="{{ '/assets/images/SatelliteControl/report_07.png' | relative_url }}" alt="Report figure 7" style="width: 88%; max-width: 100%; height: auto; display: block; margin: 0 auto; cursor: zoom-in;"></div>
<div class="eqn" data-n="(6)" style="margin: 18px 0;"><img src="{{ '/assets/images/SatelliteControl/report_08.png' | relative_url }}" alt="Report figure 8" style="width: 71%; max-width: 100%; height: auto; display: block; margin: 0 auto; cursor: zoom-in;"></div>

<hr>

### Vehicle Dynamics and Satellite Disturbance

<p>Satellite dynamics is rather complex, as three dimensions requires a lot of bookkeeping and equations. Since we make a 2D assumption for our satellite dynamics, the ODEs can be vastly simplified.</p>
<p>To begin, we first define our reference frame. In “Attitude Determination and Control System Simulation for Low Earth Orbit CubeSats” by Vinícius Álvares Pereira and Fabio de Oliveira Fialho, we take the Earth surface tracking reference frame, which the authors argue is the optimal reference frame to use for a satellite that is tracking objects (or in our case, a human) on the Earth’s surface. It is illustrated as follows from the paper:</p>
<div style="margin: 18px 0;"><img src="{{ '/assets/images/SatelliteControl/report_09.png' | relative_url }}" alt="Report figure 9" style="width: 63%; max-width: 100%; height: auto; display: block; margin: 0 auto; cursor: zoom-in;"></div>
<p class="fig-caption">Figure 3: Earth surface tracking reference frame (Pereira and Fialho [1]).</p>
<p>We take the XY plane as the plane in which our satellite orbits the Earth in geosynchronous orbit. We then apply the Euler equations in 3 dimensions to this reference frame:</p>
<div class="eqn" data-n="(7)" style="margin: 18px 0;"><img src="{{ '/assets/images/SatelliteControl/report_10.png' | relative_url }}" alt="Report figure 10" style="width: 44%; max-width: 100%; height: auto; display: block; margin: 0 auto; cursor: zoom-in;"></div>
<p>Ordinarily, these equations would introduce many terms to account for the control. However, in the 2D approximation, many of the terms go to zero, and we are left with only one ordinary differential equation to govern our satellite:</p>
<div class="eqn" data-n="(8)" style="margin: 18px 0;"><img src="{{ '/assets/images/SatelliteControl/report_11.png' | relative_url }}" alt="Report figure 11" style="width: 100%; max-width: 100%; height: auto; display: block; margin: 0 auto; cursor: zoom-in;"></div>
<p>As shown above, we are now left with the ODE of \(T_z = J_z \frac{d\omega}{dt}\), where \(J_z\) is the moment of inertia matrix of the satellite about the z axis, and \(\frac{d\omega}{dt}\) is the angular acceleration of the satellite about the z axis.</p>
<p>In order to rotate the satellite to perform tracking operations on the earth, we model a reaction wheel inside the satellite. The 3D equation for a reaction wheel is below:</p>
<div class="eqn" data-n="(9)" style="margin: 18px 0;"><img src="{{ '/assets/images/SatelliteControl/report_12.png' | relative_url }}" alt="Report figure 12" style="width: 64%; max-width: 100%; height: auto; display: block; margin: 0 auto; cursor: zoom-in;"></div>
<p>This again, introduces many terms into our model, which we then simplify as follows:</p>
<div class="eqn" data-n="(10)" style="margin: 18px 0;"><img src="{{ '/assets/images/SatelliteControl/report_13.png' | relative_url }}" alt="Report figure 13" style="width: 100%; max-width: 100%; height: auto; display: block; margin: 0 auto; cursor: zoom-in;"></div>
<p>Where \(h\) is the angular momentum, the subscripts \(s\) and \(w\) represent the satellite and reaction wheel respectively, \(T_d\) the disturbance torque, and \(T_w\) the reaction wheel torque. The \(J_w \frac{d\omega_w}{dt}\) term equals the \(T_c\) term from the proportional control section of this paper. The final result combines the first ODE with the reaction wheel ODE, so we still only have one differential equation to model the satellite.</p>
<p>The next step is to determine what the disturbance torque \(T_{dz}\) is. The true formulation for disturbance forces and torques in space are quite complex, so we make a few assumptions to simplify our model:</p>
<ol>
<li>Light that is reflected off the solar panels does not diffuse (does not scatter randomly)</li>
<li>Satellite panels absorb 85% of light and reflect 15%</li>
<li>Satellite distance from the sun is always 1 AU = 149,597,893 km</li>
<li>Tangential (drag) force from solar radiation is negligible</li>
<li>Planar 2D (XY plane)</li>
<li>Rigid body with constant inertia</li>
<li>Solar radiation is the only disturbance; gravitational waves, magnetic torques, and all other forms of disturbance (including sensor noise) are negligible</li>
<li>Constant solar flux</li>
<li>No eclipses (never behind Earth’s shadow)</li>
<li>Only the front face of the satellite is lit (so no forces on the backside of solar panels)</li>
<li>Force acts at a single center of pressure</li>
<li>Incidence angle (rays hitting the solar panels) depends only on orbital position of the satellite</li>
</ol>
<p>We again start by acquiring the equations from a research paper, then simplifying the model using the above assumptions to make it match our model. We use “Mathematical Model of the Solar Radiation Force and Torques Acting on the Components of a Spacecraft” from NASA written by R.M. Georgevic to acquire our initial model of the disturbance torque due to solar radiation.</p>
<p>The first equations we use are the following:</p>
<div class="eqn" data-n="(11)" style="display: flex; justify-content: center; align-items: flex-end; gap: 12px; margin: 18px 0;"><div style="flex: 0 0 24%; max-width: 48%;"><img src="{{ '/assets/images/SatelliteControl/report_14.png' | relative_url }}" alt="Report figure 14" style="width: 100%; height: auto; display: block; cursor: zoom-in;"></div><div style="flex: 0 0 25%; max-width: 48%;"><img src="{{ '/assets/images/SatelliteControl/report_15.png' | relative_url }}" alt="Report figure 15" style="width: 100%; height: auto; display: block; cursor: zoom-in;"></div></div>
<div class="eqn" data-n="(12)" style="margin: 18px 0;"><img src="{{ '/assets/images/SatelliteControl/report_16.png' | relative_url }}" alt="Report figure 16" style="width: 53%; max-width: 100%; height: auto; display: block; margin: 0 auto; cursor: zoom-in;"></div>
<p>These equations assume both a perpendicular and tangential direction of solar radiation on the satellite. However, as per our assumptions above, we ignore the tangential component and the equation simplifies to:</p>
<div class="eqn" data-n="(13)" style="display: flex; justify-content: center; align-items: flex-end; gap: 12px; margin: 18px 0;"><div style="flex: 0 0 44%; max-width: 48%;"><img src="{{ '/assets/images/SatelliteControl/report_17.png' | relative_url }}" alt="Report figure 17" style="width: 100%; height: auto; display: block; cursor: zoom-in;"></div><div style="flex: 0 0 32%; max-width: 48%;"><img src="{{ '/assets/images/SatelliteControl/report_18.png' | relative_url }}" alt="Report figure 18" style="width: 100%; height: auto; display: block; cursor: zoom-in;"></div></div>
<div class="eqn" data-n="(14)" style="margin: 18px 0;"><img src="{{ '/assets/images/SatelliteControl/report_19.png' | relative_url }}" alt="Report figure 19" style="width: 39%; max-width: 100%; height: auto; display: block; margin: 0 auto; cursor: zoom-in;"></div>
<p>The total perpendicular force is:</p>
<div class="eqn" data-n="(15)" style="margin: 18px 0;"><img src="{{ '/assets/images/SatelliteControl/report_20.png' | relative_url }}" alt="Report figure 20" style="width: 33%; max-width: 100%; height: auto; display: block; margin: 0 auto; cursor: zoom-in;"></div>
<p>Substituting the proper variables into the above equation yields:</p>
<div class="eqn" data-n="(16)" style="margin: 18px 0;"><img src="{{ '/assets/images/SatelliteControl/report_21.png' | relative_url }}" alt="Report figure 21" style="width: 100%; max-width: 100%; height: auto; display: block; margin: 0 auto; cursor: zoom-in;"></div>
<p>\(\tau\) (on the right) represents the torque from the perpendicular solar radiation force \(P_N\), \(\beta\) the portion specularly (non-diffusively) reflected photons, which as per our first assumption in the aforementioned list, is equal to 1. \(\gamma\) is the portion of photons reflected off the satellite, which, as per the second assumption in the aforementioned list, is equal to 0.15. Lastly, \(\theta\) is the angle of the solar rays onto the satellite.</p>
<p>After substituting our assumed values into the equation, we approach a much simpler equation:</p>
<div class="eqn" data-n="(17)" style="margin: 18px 0;"><img src="{{ '/assets/images/SatelliteControl/report_22.png' | relative_url }}" alt="Report figure 22" style="width: 43%; max-width: 100%; height: auto; display: block; margin: 0 auto; cursor: zoom-in;"></div>
<p>We use \(\psi\) here instead of \(\theta\) as in the previous paragraph in order to prevent confusion with our previously defined \(\theta\) in the equations of motion. \(F_N\) from the above image is:</p>
<div class="eqn" data-n="(18)" style="margin: 18px 0;"><img src="{{ '/assets/images/SatelliteControl/report_23.png' | relative_url }}" alt="Report figure 23" style="width: 59%; max-width: 100%; height: auto; display: block; margin: 0 auto; cursor: zoom-in;"></div>
<p>Where \(S\) is the surface area of the satellite affected by solar radiation.</p>
<p>In the above equation, \(\psi\) is not defined. Therefore, we employ the final assumption in our list to obtain an equation for \(\psi\):</p>
<div class="eqn" data-n="(19)" style="margin: 18px 0;"><img src="{{ '/assets/images/SatelliteControl/report_24.png' | relative_url }}" alt="Report figure 24" style="width: 35%; max-width: 100%; height: auto; display: block; margin: 0 auto; cursor: zoom-in;"></div>
<p>Where \(\omega_o\) is the orbital angular velocity of the satellite (equal to approximately \(7.29\times10^{-5}\) radians/second), and \(\psi_o\) is the initial orbital angle of the satellite. After substituting this definition into the equation for the disturbance torque, we finally achieve the equation:</p>
<div class="eqn" data-n="(20)" style="margin: 18px 0;"><img src="{{ '/assets/images/SatelliteControl/report_25.png' | relative_url }}" alt="Report figure 25" style="width: 100%; max-width: 100%; height: auto; display: block; margin: 0 auto; cursor: zoom-in;"></div>
<p>Which we can then substitute into our ODE for the satellite:</p>
<div class="eqn" data-n="(21)" style="margin: 18px 0;"><img src="{{ '/assets/images/SatelliteControl/report_26.png' | relative_url }}" alt="Report figure 26" style="width: 100%; max-width: 100%; height: auto; display: block; margin: 0 auto; cursor: zoom-in;"></div>
<p>Where \(r\) is the distance from the center of mass to the center of pressure. This value can actually be 0 if the center of pressure and mass are at the same location. However, this is one of the assumptions that we do not make.</p>
<p>One of the largely unrealistic effects that the assumptions make, particularly the assumption that only one side of the solar panels is lit, is that the radiation torque accumulates over the course of an orbit instead of demonstrating a cyclic behavior. This would cause the satellite to theoretically eventually spin out of control after the reaction wheel can no longer keep up with the disturbance. That would in turn cause the satellite to eventually fall apart or explode due to high centripetal forces.</p>

<hr>

### Controller Design and Transfer functions

<p>The system is decoupled into two independent closed-control loops for speed and attitude control: an PID controller for attitude and a PI controller for speed. A PID controller is used for the attitude controller as this measurement needs to be more precise and stable as small errors in attitude result in large deviations in distance based on the height of the satellite.</p>
<ul>
<li><strong>Attitude (PID).</strong> The integral acts on the error and the P and D terms act on the measured angle.</li>
<li><strong>Velocity (PI).</strong> Both terms act on the error.</li>
<li><strong>Disturbances.</strong> Disturbances are accounted for in the system (\(\tau_d\) &amp; \(F_d\)), these would be a result of effects of solar radiation.</li>
<li><strong>Transfer Functions (\(G\) and \(H\)).</strong> These map the input torques/forces into their respective accelerations</li>
</ul>
<p>Block Diagrams can be seen below for each of these controllers.</p>
<div style="margin: 18px 0;"><img src="{{ '/assets/images/SatelliteControl/report_27.jpeg' | relative_url }}" alt="Report figure 27" style="width: 63%; max-width: 100%; height: auto; display: block; margin: 0 auto; cursor: zoom-in;"></div>
<p class="fig-caption">Figure 4: Attitude control block diagram (PID with internal feedback).</p>
<div style="margin: 18px 0;"><img src="{{ '/assets/images/SatelliteControl/report_28.jpeg' | relative_url }}" alt="Report figure 28" style="width: 63%; max-width: 100%; height: auto; display: block; margin: 0 auto; cursor: zoom-in;"></div>
<p class="fig-caption">Figure 5: Velocity control block diagram (PI).</p>
<div class="eqn" data-n="(22)" style="margin: 18px 0;"><img src="{{ '/assets/images/SatelliteControl/report_29.jpeg' | relative_url }}" alt="Report figure 29" style="width: 34%; max-width: 100%; height: auto; display: block; margin: 0 auto; cursor: zoom-in;"></div>

<hr>

### Gain selection

<p>Based on our closed loop system, we can write the closed loop transfer functions to determine the behavior of the system as shown below. Some noteworthy behaviors are listed below:</p>
<ul>
<li>Zero-steady state error</li>
<li>The attitude controller is a 3rd order loop.</li>
</ul>
<div class="eqn" data-n="(23)" style="margin: 18px 0;"><img src="{{ '/assets/images/SatelliteControl/report_30.jpeg' | relative_url }}" alt="Report figure 30" style="width: 54%; max-width: 100%; height: auto; display: block; margin: 0 auto; cursor: zoom-in;"></div>
<div class="eqn" data-n="(24)" style="margin: 18px 0;"><img src="{{ '/assets/images/SatelliteControl/report_31.jpeg' | relative_url }}" alt="Report figure 31" style="width: 62%; max-width: 100%; height: auto; display: block; margin: 0 auto; cursor: zoom-in;"></div>
<p>Using these Laplace Equations we can determine the poles for this given system given the mass and polar moment of inertia of some given satellite with constraints on the system. The velocity control is not too important with the requirements being low settling time just to get to the target geosynchronous velocity quickly so we'll focus more on tuning the attitude control.</p>
<p>For tracking a small target, we need a very small overshoot \(\sim 3\%\), \(0.7\text{–}0.95\) damping ratio to lock on Jensen Huang quickly, and a small settling time \(\sim 5\text{–}15\) s. We should prioritize a very small overshoot as a small overshoot in angle is a very large difference in distance over the earth and would create messy data for the first few seconds. From these conditions, we can adjust the poles by tuning our controller constants to meet these constraints. Based on the conditions, we would just want to move the poles to the left and keep the imaginary component of the solution small.</p>
<p>Since the attitude controller has 1st order and 2nd order metrics, we can approximate it as a 2nd order system by picking a small enough 1st order settling time through picking a pole (real pole) and choosing \(\omega_n\) and \(\zeta\) to fulfill the following condition:</p>
<div class="eqn" data-n="(25)" style="margin: 18px 0;">\[ \frac{5}{p} &lt; \frac{1}{\zeta \omega_n} \]</div>
<p>A solution to this system is outlined below to find estimates of the gains. (Note that for this example I am aiming for \(&lt;3\%\) overshoot and \(&lt;10\) s settling time)</p>
<div style="margin: 18px 0;"><img src="{{ '/assets/images/SatelliteControl/report_32.png' | relative_url }}" alt="Report figure 32" style="width: 70%; max-width: 100%; height: auto; display: block; margin: 0 auto; cursor: zoom-in;"></div>
<p class="fig-caption">Figure 6: Gain selection by dominant-pole placement.</p>
<p>Note that this does not take into account saturation torque of the satellite, usually quite small for most satellites, or the magnitude of the step. For a 10 kilometer sweep, this translates to a 0.016 degree step, and based on the Webapp from previous group works and the assumption that max torque scales linearly with step size, the max torque is below \(1\ \text{N}\) for a satellite assumed to have \(J = 5000\ \text{kg}\cdot\text{m}^2\).</p>

<hr>

### References:

<p>V. Á. Pereira and F. de O. Fialho, "Attitude determination and control system simulation for low Earth orbit CubeSats: An implementation of reference generation, control strategies, and data management layers," engrXiv preprint 8500, n.d. [Online]. Available: <a href="https://engrxiv.org/preprint/view/8500/13796">https://engrxiv.org/preprint/view/8500/13796</a>. [Accessed: Dec. 7, 2026].</p>
<p>R. M. Georgevic, "Mathematical model of the solar radiation force and torques acting on the components of a spacecraft," Jet Propulsion Laboratory, California Institute of Technology, Pasadena, CA, USA, Tech. Memo. 33-494, Oct. 1971.</p>
