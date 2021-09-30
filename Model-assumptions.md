# Model physics
* The starting point of the model is the overdensity probability distribution function (PDF) of the interstellar medium (ISM). This PDF describes the distribution of density contrasts with respect to the mean density in a turbulent ISM.
* The overdensity PDF is written as a function of galaxy properties (gas surface density, angular velocity, and Toomre Q) by assuming that star formation occurs in a gas disc that obeys hydrostatic equilibrium (see below). For the local description of the CFE (as a function of the local gas volume density, gas velocity dispersion, and the sound speed), this assumption is not made.
* At each density the local star formation efficiency is calculated by using the fraction of the gas that is converted into stars per free-fall time. Star formation is taken to continue until pressure equilibrium is reached between the turbulent ISM and feedback (default is supernovae, but radiative feedback can also be selected).
* The local star formation efficiency is related to the local fraction of stars that remains bound upon instantaneous gas expulsion using a numerical simulation of star formation in a turbulent ISM. This then provides the naturally bound fraction of star formation at each density.

* Following the Spitzer formalism for tidal shocks, the model includes tidal perturbations by density peaks in the star-forming environment (the cruel cradle effect), which destroy stellar structure below a certain environmentally dependent, critical density.
* The CFE is obtained by integration of the naturally bound fraction of star formation over the density range of the PDF where structure survives the cruel cradle effect, and dividing it by the integral of the star formation efficiency over the entire density range of the PDF.

# Model assumptions
* The ISM overdensity PDF follows a log-normal with median and dispersion set by the Mach number.
* Star formation occurs in (part of) a gas disc that obeys hydrostatic equilibrium.
* The fraction of the gas that is converted into stars per free-fall time is approximately constant.
* Star formation is halted by gas exhaustion or supernova (or radiative) feedback. If neither, it is still ongoing at the moment of evaluating the CFE.
* Bound stellar clusters are not unbound by protostellar outflows.
* Following a numerical simulation of star formation, the local fraction of stars that remains bound upon gas removal is approximately equal to the local star formation efficiency.
* The intrinsic stochasticity of tidal perturbations in star-forming regions can be treated analytically using a critical density required for survival.

# Model caveats
* Magnetic fields are not included, but a first-order treatment using the magnetic-to-thermal pressure ratio can be used by specifying an optional parameter. This changes the dispersion of the log-normal overdensity PDF (e.g. Padoan & Nordlund 2011; Federrath & Klessen 2012). Note that the default form of this PDF is already consistent with weak magnetic fields.
* Because the assumption is made that star formation occurs in a gas disc that obeys hydrostatic equilibrium, the model may not be applicable to galaxies with different morphologies. However, the energy dissipation that is required to cool gas and form stars also drives the formation of a disc, and hence the spatial distribution of star-forming regions in a starburst should be expected to follow a disc-like morphology (see e.g. Hopkins et al. 2009).
* Star formation in intermediate-density regions is halted by supernova (or alternatively radiative) feedback, which may not be appropriate. The efficiency of different feedback mechanisms has been extensively discussed in the literature, and likely varies with spatial scale or density. The description of feedback in this model satisfies its main purpose of truncating star formation on a timescale that is broadly consistent with observations (see e.g. Longmore et al. 2014; Kruijssen et al. 2019; Chevance et al. 2020, 2021; Haydon et al. 2020).
* The inclusion of the cruel cradle effect does not account for the density increase of regions during the star formation process, and hence could overestimate the disruptive effect of tidal perturbations. In the paper, it is argued that the correction for this is negligible.