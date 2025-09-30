A solution is defined using the Binary struct in rust and these definitions are inside the `binary_definitions.rs` file. A lot of parametrisations depending on temperature and composition are required to fully define a solution however in practise you'll rarely need the breadth of conditions for a simple simulation.

Tips: If using existing polynomial fits, use the in built method `polynomial`. It needs a slice (a list with a & in front) of the coefficients in descending degree order followed by the value.

For example:

0.5 x^2 + 2 x + 4

would be expressed as: `polynomial(&[0.5,2.0,4.0],x)`

Binary solutions require definitions for the following:
1. The diffusion coefficient of the solvent (volatile) component in the solution as a function of its mass fraction and temperature. If unknown, 2e-9 is a safe value.
2. The same for the solute (non_volatile) component. Note that the name non_volatile is a misnomer due to the fact that it can be defined as volatile. The name is there to imply that the component is not present in the gas phase, any mass that evaporates is immediately forgotten about.
3. The activity of the solvent as a function of mass fraction of solute and temperature.
4. The solution density as a function of the mass fraction of solute. If using a large temperature range, I recommend using different solution definitions.
5. The viscosity of the droplet as a function of the mass fraction of solute and the temperature. Only used for nanoparticle transport, using `water_viscosity(temperature)` is sufficient when outside that use case.
6. A conversion function between the concentration of solute and the mass fraction of solute. You can use the fact that for binary solutions the concentration is the product of the solution density and the mass fraction of solute.
7. A definition of the volatile component. If using water, use `water()` otherwise look at how this is defined in `water.rs`.
8. A fit for the solute vapour pressure as a function of the solute mass fraction and the temperature. If you have an equation for the vapour pressure of the pure solute, multiply this by the solute activity.
9. A temperature dependent latent heat of evaporation. Use a negative value here with units J / kg.
10. The solute's molar mass (easy one)
11. The binary vapour diffusion coefficient of the solute in air as a function of temperature.  


 