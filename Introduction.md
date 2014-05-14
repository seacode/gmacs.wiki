**Gmacs** is a statistical size-structured population modeling framework designed to be flexible, scalable, and useful for both data-limited and data-rich situations. Gmacs can incorporate multiple data types from a variety of sources by combing all data in the form of an integrated analysis ([Maunder and Punt, 2013](http://dx.doi.org/10.1016/j.fishres.2012.07.025); [Punt et al., 2013](http://dx.doi.org/10.1093/icesjms/fss185)). Integrated analysis allows various kinds of data with different (and sometimes incomplete) collection histories to provide complementary information about fished stocks. Gmacs thus permits the use of data that exists in short blocks or incomplete time-series, making it useful for a wide variety of fisheries.

The population sub-model of Gmacs is typical of the population dynamics represented in most statistical size-structured models (e.g. [Punt et al., 2013](http://dx.doi.org/10.1093/icesjms/fss185)). However, the observation sub-model is designed to utilise the wide variety of data types typical of Alaskan crab stocks. 
Observation data that can be used in Gmacs include: fishery indices of abundance or effort; survey indices of abundance; discard data; size-composition and weight-at-size data; and tag-recapture data. The current framework allows for the specification of time-varying biological parameters such as natural mortality, growth, and molting probability, and for time-varying fishery selectivity, retention, and survey selectivity and catchability.

Gmacs is coded using Auto-Differentiation Model Builder (ADMB, [Fournier et. al., 2012](http://dx.doi.org/10.1080/10556788.2011.597854)), so inherits its capability to efficiently estimate hundreds of parameters using maximum likelihood methods. The Gmacs code should be famuiliar in structure to users of ADMB and is written in a manner that should encourage contributions from multiple developers. It is heavily commented and formally structured, allowing for easy expansion. 

Many of the population dynamics functions, and other generic statistical functions used in Gmacs, are inherited from user-contributed libraries to ADMB, including the ‘Cstar’ library of functions, currently under development ([Cstar, 2013](https://github.com/awhitten/cstar)). Gmacs output processing can be handled through a purpose-built R package, also currently under development.  The Gmacs model code, example model files, and associated R code is publicly available at https://github.com/awhitten/gmacs.

**TODO:**
- [x] Write introduction to Gmacs.
- [ ] Describe the quick start download procedure.
- [ ] Describe the basic set up of files, the executable program, and how to build from source. 
- [ ] Describe the basic structure of the `gmacs.tpl` file and how to edit code and contribute to the project.
- [ ] Write user guide for each section of the model: `starter.gm`, `data.gm`, `control.gm` and `forecast.gm`.
- [ ] Explain use of the model and associate tools (with clean, run, get files etc.) 
- [ ] Describe interpretation of outputs, including how to download, install, and use the R package. 