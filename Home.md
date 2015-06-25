<style TYPE="text/css">
code.has-jax {font: inherit; font-size: 100%; background: inherit; border: inherit;}
</style>
<script type="text/x-mathjax-config">
MathJax.Hub.Config({
    tex2jax: {
        inlineMath: [['$','$'], ['\\(','\\)']],
        skipTags: ['script', 'noscript', 'style', 'textarea', 'pre'] // removed 'code' entry
    }
});
MathJax.Hub.Queue(function() {
    var all = MathJax.Hub.getAllJax(), i;
    for(i = 0; i < all.length; i += 1) {
        all[i].SourceElement().parentNode.className += ' has-jax';
    }
});
</script>
<script type="text/javascript" src="http://cdn.mathjax.org/mathjax/latest/MathJax.js?config=TeX-AMS-MML_HTMLorMML"></script>




# Gmacs User Guide

Welcome to the **Gmacs** Wiki!

Gmacs is a generalized modelling framework for developing size-structured stock assessment models. Gmacs is an open source program developed using AD Model Builder ([ADMB](http://www.admb-project.org/)). Gmacs source files will therefore build on any computer that can run ADMB. ADMB is free, open source, and available for Windows, Linux, MacOS, and Sun/SPARC.

$y = \int m x + b$

There are four major components to the gmacs project:
* The **Gmacs** assessment model
* The R package `gmr`
* The code repository (https://github.com/seacode/gmacs)
* Documentation
  * API (http://seacode.github.io/gmacs/)
  * [General model description](https://github.com/seacode/gmacs/blob/develop/docs/developer/ModelDescription.pdf)
  * The software manual (this Wiki)
  * [Model comparisons](https://github.com/seacode/gmacs/blob/develop/docs/bbrkc/bbrkc.pdf)

This Wiki is designed as a software manual and developer guide: it describes how Gmacs can be used to develop size-based stock assessment models and provides details about the source code so that interested users can contribute to development.
