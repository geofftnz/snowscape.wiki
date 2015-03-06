* AO calculates proportion of sky dome visible to sample.
* Calculate sky hemisphere texture - Rayleigh only, no Mie spot for sun (or make spot really broad).
* Smooth above in 2 steps
* Blend between textures for rough-smooth surfaces
* Lookup vector should skew towards vertical (thus tend darker/bluer) for greater occlusion amounts.
