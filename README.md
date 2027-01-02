# Testing Ordered Distributions under Local Privacy

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/private-kolmogorov-smirnov-testing.html) | [DOI](https://doi.org/10.5281/zenodo.25832074) | [alphaXiv](https://www.alphaxiv.org/abs/2701.ordered-distribution-local-privacy-testing)

Two unknown distributions on m ordered sites are either equal or differ by a constant on some prefix. With local privacy budget α ≤ 1, we prove that testing requires and suffices with order (log m)^(2/3)/α² users per distribution under interaction, compared to (log m)²/α² with fixed channels. The lower bound permits repeated visits. Four batches of one-bit reports suffice. For every separation 0 < ε ≤ 1/8 the interactive complexity is of order ((log m)^(2/3)+log²(2 min{m,1/ε}))/(αε)². The algorithm recovers a tree of heavy prefixes without their addresses, then selectively decodes digits where mass leaves a dominant branch. For the converse a hidden cut separates two harmonic tails. Privacy limits how much of the cut a protocol can learn, and an exponential tail inequality converts that limit into a bound on how well the protocol can distinguish the two sides. This yields a separation between interactive agnostic refutation and learning of thresholds. At constant accuracy learning requires order (log m)/α² users even with improper output.

Research question: Does interaction help two-sample Kolmogorov–Smirnov (KS) testing under local differential privacy? For a constant separation, four batches reduce the dependence on domain size from a squared logarithm to a logarithm raised to the two-thirds power.

Keywords: distribution testing, Kolmogorov distance, two-sample testing, local differential privacy, interactive inference
