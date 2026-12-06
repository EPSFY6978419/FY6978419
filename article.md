<!--[# **Powering Spacecraft: How Advanced Battery Technology Could Transform Small Satellites**]: #
[# **Powering Spacecraft: Analysis of Advanced Battery Technologies for Small Satellites**]: # 
# **Powering Spacecraft: Batteries that may potentially be used in future small satellites**
---
### Abstract: {#abstract}
Small satellites face severe thermal swings and strict mass and volume limits [(Madey and Bazlmann, 1969)](#reference-list), whilst still using traditional liquid lithium-ion batteries [(Knap, Vestergaard and Stroe, 2020)](#reference-list). Lithium-ions travel through a liquid electrolyte when charging and discharging, see figure 1 [(Finkelstein et al., 2024)](#reference-list). This article discusses potentially new approaches to power small satellites using Solid State, Sodium-Ion and Lithium-Sulfur batteries. Solid-State Lithium-Ion Batteries are safer than lithium-ion batteries, using solid non-flammable electrolytes instead of flammable liquid electrolytes [(Mikolajczak et al., 2011)](#reference-list), but remain vulnerable to mechanical stress [(Bucci et al., 2018)](#reference-list). Sodium-Ion Batteries offer stronger thermal stability and safety [(Iwan et al., 2025)](#reference-list), though they suffer from lower capacity or energy density compared to lithium-ion cells [(Bača et al., 2025)](#reference-list). Lithium-Sulfur batteries are the most promising with higher theoretical capacity, reducing mass and launch costs  [(Li et al., 2024)](#reference-list). Though rapid degradation limits its lifespan [(Sawangphruk, 2025)](#reference-list). --->

### Introduction: {#introduction}
At a simple level lithium-ion batteries release or store charge through a chemical process of moving lithium-ions back and forth through a liquid electrolyte. When a lithium atom gets released from the anode so does an electron. Electrons can't pass through the electrolyte so they are forced through a wire to reach the cathode. The lithium ion passes through the electrolyte to the cathode terminal and regains that electron, see Figure 1. The reverse happens when charging. [(Finkelstein et al., 2024)](#reference-list)

<figure>
    <img src="fig1.png"
         alt="Figure 1"
         width="auto" height="400">
    <figcaption style="font-size: 10pt;"><strong>Figure 1.</strong> Schematic of a discharging lithium-ion battery (Finkelstein et al., 2024).</figcaption>
</figure>



#### Disadvantages to lithium-ion batteries:

Lithium-ion batteries may catch fire or potentially explode under extreme circumstances, such as being exposed to excessive heat, short-circuited, overcharged or physically damaged [(Mikolajczak et al., 2011)](#reference-list). Being outside its operating temperature could also shorten its lifespan [(Arsad et al., 2025)](#reference-list). Under normal use Lithium-ion batteries also have a limited lifespan [(Arsad et al., 2025)](#reference-list).

#### Challenges Small Satellites face in low earth orbit

<figure>
    <img src="fig2.webp"
         alt="Figure 1"
         width="auto" height="400">
    <figcaption style="font-size: 10pt;"><strong>Figure 2.</strong> Composition of Earth's atmosphere (GeeksforGeeks, 2022).</figcaption>
</figure>



Small satellites tend to orbit in low Earth orbit (LEO) which is 180 - 2000km (see Figure 2) [(Riebeek, H. and Simmon, R., 2009)](#reference-list). This part of the orbital environment can have temperature swings **on satellites** from -150°C to 150°C [(Esha and Hausmann, 2023)](#reference-list). Satellites must use robust thermal management to keep the electronics and batteries within operating temperatures to prevent abnormal behaviour and damage. Using alternative batteries could widen thermal operating margins, reducing the effects of temperature swings on battery capacity and improving overall satellite reliability.

### Potential Battery Alternatives {#potential-battery-alternatives}

This section examines the pros and cons of each battery to determine if it has the potential to replace standard lithium-ion batteries for small satellites.

- **Solid-State Lithium-Ion Batteries**
- **Sodium-Ion Batteries**
- **Lithium-Sulfur Batteries**

<div style="background-color:rgb(230, 230, 255);padding:12px;">
    <h4 id="solid-state-lithium-ion-batteries">Solid State Lithium-Ion Batteries</h4>
    <p>Unlike traditional lithium-ion batteries which rely on a flammable liquid electrolyte <a href="#reference-list">(Finkelstein et al., 2024)</a>, Solid state lithium-ion batteries rely on Solid Garnet-Type Oxides <a href="#reference-list">(Takada, 2013)</a>, this material is non-flammable and self-extinguishing <a href="#reference-list">(Mikolajczak et al., 2011)</a>, meaning when punctured, this battery will not catch on fire. This battery can handle temperatures from −40°C to 120°C <a href="#reference-list">(Fuse et al., 2025)</a>, giving it a wider operating temperature range compared to standard lithium-ion batteries.
    </p>
    <h5>
    Disadvantages:
    </h5>
    <p>
    This solid garnet-type oxide material is extremely thin and brittle, so small vibrations or physical impacts may limit the battery's ability to hold charge <a href="#reference-list">(Bucci et al., 2018)</a>. Using a solid oxide also means ions face higher resistance when flowing through it, as solid electrolytes have 10 to 100 times lower ionic conductivity than liquid electrolytes <a href="#reference-list"> (Yim et al., 2023)</a>, which makes the battery less efficient than standard lithium-ion cells, wasting energy as heat.
    </p>
    <h5>
    Conclusions:
    </h5>
    <p>
    Solid-state batteries provide improved safety <a href="#reference-list">(Mikolajczak et al., 2011)</a>, but their brittle nature and lower efficiency make them unlikely to be used in small satellites within a few years, as spacecraft must meet strict thermal and reliability requirements, and an overheated battery may damage nearby electronics.
    </p>
</div>

#### Sodium-Ion Batteries {#sodium-ion-batteries}
Sodium-Ion batteries work on the same principles as lithium-ion batteries, moving ions back and forth between the opposite sides of the battery. The difference is the ion used: lithium-ion batteries use lithium ions, whilst sodium-ion batteries use sodium ions [(Bača et al., 2025)](#reference-list). Sodium-ion batteries retain their capacity better at sub-0°C, whilst traditional lithium-ion batteries suffer significant loss in capacity in cold temperatures [(Bača et al., 2025)](#reference-list). They are also more stable in harsh temperatures [(Iwan et al., 2025)](#reference-list), less likely to get damaged or degrade quickly, and can be safely discharged to 0V [(Iwan et al., 2025)](#reference-list). Lithium-ion batteries start to degrade quickly if exposed to temperatures outside their operating range [(Mikolajczak et al., 2011)](#reference-list).
##### Disadvantages:
Sodium atoms are much bigger than lithium atoms [(Bača et al., 2025)](#reference-list), therefore the amount of energy stored per unit mass, also known as energy density, is reduced by 20-30% compared to standard lithium-ion cells [(Bača et al., 2025)](#reference-list), meaning a larger, heavier battery would be needed to store the same amount of energy. Every extra gram adds to launch cost, therefore using this battery can potentially increase the overall cost.
##### Conclusions:
Sodium-ion batteries could be useful for satellites where reliability is prioritised rather than cost, size or weight: the wider temperature tolerance and ability to be fully discharged to 0V [(Iwan et al., 2025)](#reference-list) give a greater safety margin, creating a more reliable satellite.

<div style="background-color:rgb(230, 230, 255);padding:12px;">
    <h4 id="lithium-sulfur-batteries">Lithium-Sulfur Batteries</h4>
    <p>
    Lithium-sulfur batteries work differently from traditional lithium-ion or sodium-ion batteries. Instead of moving ions back and forth through a liquid electrolyte, lithium-sulfur batteries use a chemical reaction between lithium ions and sulfur when discharging to produce electricity. This allows a battery with a significantly higher energy density to be created, which also significantly reduces the weight of the battery and reduces launch costs <a href="#reference-list">(Li et al., 2024)</a>.
    </p>
    <h5>
    Disadvantages:
    </h5>
    <p>
    Lithium-sulfur batteries store energy differently from lithium-ion batteries, which introduces different problems. The main problem is faster degradation: during discharge, some of the sulfur dissolves into the liquid electrolyte inside the battery and moves to the other side, so material is lost and the battery's maximum capacity is reduced more quickly than a lithium-ion cell <a href="#reference-list">(Sawangphruk, 2025)</a>.
    </p>
    <h5>
    Conclusions:
    </h5>
    <p>
    This battery has the potential to change small satellites: weight reduction allows the satellite to carry more advanced sensors for different missions. As this is a relatively new approach to storing charge, the current problems, such as faster degradation, need to be fixed before this battery technology can be used in commercial small satellites.
    </p>
</div>

<!--<div style="background-color:rgb(230, 230, 255);padding:12px;">
    <h4 id="lithium-sulfur-batteries">Lithium-Sulfur Batteries</h4>
    <p>
    Lithium-sulfur batteries work differently from traditional lithium-ion or sodium-ion batteries. Instead of moving ions back and forth through a liquid electrolyte, lithium sulfur batteries use a chemical reaction between lithium-ions and sulfur when distarging to produce electricity (Li et al., 2024), this creates a battery with a significally higher energy to volume, also know as energy density, this also significantly reduces the weight of the battery which also reduced launch costs. 
    </p>
    <h5>
    Disadvantages:
    </h5>
    <p>
    This battery uses a different method compared to lithium-ion batteries to store energy, this introduces different problems, due to the way this battery works, there is faster battery degrading, meaning the battery loses the maxiuming charge it can store.
    </p>
    <h5>
    Conclusions:
    </h5>
    <p>
    This battery definitely has the potenuial to change small satillies, weight reduction allows the sattilite to carry more advanced sensors for different missions, the reducion in size also allows the satellite to be physically smaller. As this is a relativity new approach to storing charge, the current problems such as faster degrading need to be fixed before we can see this battery technology being used in comersial small satellites.
    </p>
</div>-->

 ### Conclusion {#conclusion}

 Overall, lithium-sulfur batteries are the most promising for the future: they could completely change the standard for small satellites, but fast degradation means they are not ready yet. As of today, sodium-ion batteries are the better option. Their lower energy density is outweighed by their wider temperature tolerance and ability to be safely discharged to 0V [(Iwan et al., 2025)](#reference-list), making them reliable. Solid-state batteries are unlikely to be used within a few years, as their brittle nature and lower efficiency make them unsuitable where reliability matters most.
<!--

v1
 Overall, lithium-sulfur batteries are the most promising, with their high energy density have the possibility to change the standard in future, but currenly faces the challenge of fast degradation. sodium-ion batteries are currently the most reasonable choice for small satellites. Their lower energy density is outweighed by their wider temperature tolerance and ability to be safely discharged to 0V [(Iwan et al., 2025)](#reference-list), making them reliable. Solid-state batteries are unlikely to be used within a few years, as their brittle nature and lower efficiency make them unsuitable where reliability matters most.
v2
Overall, sodium-ion batteries are currently the most reasonable choice for small satellites. Their lower energy density is outweighed by their wider temperature tolerance and ability to be safely discharged to 0V [(Iwan et al., 2025)](#reference-list), making them reliable. Solid-state batteries are unlikely to be used within a few years, as their brittle nature and lower efficiency make them unsuitable where reliability matters most. Lithium-sulfur batteries with their high energy density have the possibility to change the standard in future, if the fast degradation can be fixed.
-->
<!--
 ### Reference list: {#reference-list}
 ---
 Riebeek, H. and Simmon, R., 2009. Catalog of earth satellite orbits. NASA Earth Observatory, 4.

 Finkelstein, S.H. et al. (2024) “How lithium-ion batteries work conceptually: Thermodynamics of Li bonding in idealized electrodes,” Physical Chemistry Chemical Physics, 26(36), pp. 24157–24171. Available at: https://doi.org/10.1039/d4cp00818a.

 Mikolajczak, C., Kahn, M., White, K. and Long, R.T. (2011). Lithium-ion batteries hazard and use assessment. SpringerBriefs in Fire. Boston, MA: Springer US. doi:10.1007/978-1-4614-3486-3.

 Arsad, S.R. et al. (2025) “Longevity of lithium-ion batteries in EV applications: Techno-economic and environmental impact considerations toward sustainability,” Journal of Energy Storage, 131, p. 117551. Available at: https://doi.org/10.1016/j.est.2025.117551.

Takada, K. (2013). Progress and prospective of solid-state lithium batteries. The Diamond Jubilee Issue, [online] 61(3), pp.759–770. doi:10.1016/j.actamat.2012.10.034.

ESA (2026). Temperatures on the space station. [online] ESA. Available at: https://www.esa.int/media/temperatures-on-the-space-station [Accessed 25 Nov. 2026].

Bucci, G., Talamini, B.L., Renuka Balakrishna, A., Chiang, Y.-M. and Craig, C.W. (2018). Mechanical instability of electrode-electrolyte interfaces in solid-state batteries. [online] Mit.edu. Available at: http://hdl.handle.net/1721.1/118851 [Accessed 25 Nov. 2026].

Iwan, A. et al. (2025) “The safety engineering of sodium-ion batteries used as an energy storage system for the military,” Energies, 18(4), p. 978. Available at: https://doi.org/10.3390/en18040978.

Bača, P. et al. (2025) “Sodium-ion batteries: Applications and properties,” Batteries, 11(2), p. 61. Available at: https://doi.org/10.3390/batteries11020061.

Li, X.-Y. et al. (2024) “Kinetic evaluation on lithium polysulfide in weakly solvating electrolyte toward practical lithium–sulfur batteries,” Journal American Chemical Society, 146(21), pp. 14754–14764. Available at: https://doi.org/10.1021/jacs.4c02603.

Sawangphruk, M. (2025) “New materials for lithium–sulfur batteries: Challenges and future directions,” Chemical Communications, 61(43), pp. 7770–7794. Available at: https://doi.org/10.1039/d5cc01150g.

Knap, V., Vestergaard, L.K. and Stroe, D.-I. (2020) “A review of battery technology in CubeSats and small satellite solutions,” Energies, 13(16), p. 4097. Available at: https://doi.org/10.3390/en13164097.

GeeksforGeeks (2022). Composition of Earth’s Atmosphere. [online] GeeksforGeeks. Available at: https://www.geeksforgeeks.org/social-science/composition-of-earths-atmosphere/ [Accessed 1 Dec. 2026].

Esha and Hausmann, J. (2023) Material Characterization Required for Designing Satellites from Fiber-Reinforced Polymers. Journal of Composites Science, 7(12), p. 515. Available at: https://doi.org/10.3390/jcs7120515 [Accessed 2 Dec 2026].

Madey, J.M. and Baumann, R.C. (1969) Design techniques for small scientific satellite structures. NASA Technical Note TN D-4988. Washington, DC: National Aeronautics and Space Administration. Available at: https://ntrs.nasa.gov/api/citations/19690023854/downloads/19690023854.pdf [Accessed 1 Dec 2026].

Fuse, T. et al. (2025) Space Demonstration of All-Solid-State Lithium-Ion Batteries Aboard the International Space Station. Aerospace, 12(6), p. 514. Available at: https://doi.org/10.3390/aerospace12060514 [Accessed 4 Dec 2026].

Yim, C-H., Houache, M.S.E., Baranova, E.A. and Abu-Lebdeh, Y. (2023) Understanding key limiting factors for the development of all-solid-state batteries. Chemical Engineering Journal Advances, 13, p. 100436. Available at: https://doi.org/10.1016/j.ceja.2022.100436 [Accessed 4 Dec 2026].


---

Arsad, S.R. et al. (2025) “Longevity of lithium-ion batteries in EV applications: Techno-economic and environmental impact considerations toward sustainability,” Journal of Energy Storage, 131, p. 117551. Available at: https://doi.org/10.1016/j.est.2025.117551.

Bača, P. et al. (2025) “Sodium-ion batteries: Applications and properties,” Batteries, 11(2), p. 61. Available at: https://doi.org/10.3390/batteries11020061.

Bucci, G., Talamini, B.L., Renuka Balakrishna, A., Chiang, Y.-M. and Craig, C.W. (2018). Mechanical instability of electrode-electrolyte interfaces in solid-state batteries. [online] Mit.edu. Available at: http://hdl.handle.net/1721.1/118851 [Accessed 25 Nov. 2026].

ESA (2026). Temperatures on the space station. [online] ESA. Available at: https://www.esa.int/media/temperatures-on-the-space-station [Accessed 25 Nov. 2026].

Esha and Hausmann, J. (2023) Material Characterization Required for Designing Satellites from Fiber-Reinforced Polymers. Journal of Composites Science, 7(12), p. 515. Available at: https://doi.org/10.3390/jcs7120515 [Accessed 2 Dec 2026].

Finkelstein, S.H. et al. (2024) “How lithium-ion batteries work conceptually: Thermodynamics of Li bonding in idealized electrodes,” Physical Chemistry Chemical Physics, 26(36), pp. 24157–24171. Available at: https://doi.org/10.1039/d4cp00818a.

Fuse, T. et al. (2025) Space Demonstration of All-Solid-State Lithium-Ion Batteries Aboard the International Space Station. Aerospace, 12(6), p. 514. Available at: https://doi.org/10.3390/aerospace12060514 [Accessed 4 Dec 2026].

GeeksforGeeks (2022). Composition of Earth’s Atmosphere. [online] GeeksforGeeks. Available at: https://www.geeksforgeeks.org/social-science/composition-of-earths-atmosphere/ [Accessed 1 Dec. 2026].

Iwan, A. et al. (2025) “The safety engineering of sodium-ion batteries used as an energy storage system for the military,” Energies, 18(4), p. 978. Available at: https://doi.org/10.3390/en18040978.

Knap, V., Vestergaard, L.K. and Stroe, D.-I. (2020) “A review of battery technology in CubeSats and small satellite solutions,” Energies, 13(16), p. 4097. Available at: https://doi.org/10.3390/en13164097.

Li, X.-Y. et al. (2024) “Kinetic evaluation on lithium polysulfide in weakly solvating electrolyte toward practical lithium–sulfur batteries,” Journal American Chemical Society, 146(21), pp. 14754–14764. Available at: https://doi.org/10.1021/jacs.4c02603.

Madey, J.M. and Baumann, R.C. (1969) Design techniques for small scientific satellite structures. NASA Technical Note TN D-4988. Washington, DC: National Aeronautics and Space Administration. Available at: https://ntrs.nasa.gov/api/citations/19690023854/downloads/19690023854.pdf [Accessed 1 Dec 2026].

Mikolajczak, C., Kahn, M., White, K. and Long, R.T. (2011). Lithium-ion batteries hazard and use assessment. SpringerBriefs in Fire. Boston, MA: Springer US. doi:10.1007/978-1-4614-3486-3.

Riebeek, H. and Simmon, R., 2009. Catalog of earth satellite orbits. NASA Earth Observatory, 4.

Sawangphruk, M. (2025) “New materials for lithium–sulfur batteries: Challenges and future directions,” Chemical Communications, 61(43), pp. 7770–7794. Available at: https://doi.org/10.1039/d5cc01150g.

Takada, K. (2013). Progress and prospective of solid-state lithium batteries. The Diamond Jubilee Issue, [online] 61(3), pp.759–770. doi:10.1016/j.actamat.2012.10.034.

Yim, C-H., Houache, M.S.E., Baranova, E.A. and Abu-Lebdeh, Y. (2023) Understanding key limiting factors for the development of all-solid-state batteries. Chemical Engineering Journal Advances, 13, p. 100436. Available at: https://doi.org/10.1016/j.ceja.2022.100436 [Accessed 4 Dec 2026].

-->