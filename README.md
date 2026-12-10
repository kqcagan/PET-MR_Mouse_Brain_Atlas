# PET-MR_Mouse_Brain_Atlas
*An anatomical resource for quantitative preclinical neuroimaging*

## OVERVIEW 
The PET–MR Mouse Brain Atlas is a customized 3D mouse brain atlas derived from the Allen Mouse Brain Common Coordinate Framework (CCFv3) for quantitative preclinical MRI and PET neuroimaging.

The atlas features hierarchical anatomical ROI organization and literature-informed stereotaxic subdivisions of the caudoputamen into dorsomedial, dorsolateral, and transitional territories, supporting both whole-brain and targeted ROI analyses.

Platform-specific implementations have been developed for PMOD and VivoQuant, with the latter comprising 818 ROI definitions across eight anatomical layers. Interoperability with open-source neuroimaging workflows remains to be evaluated.

## FEATURES
- Allen CCFv3-derived 3D anatomical framework
- Multiscale anatomical parcellation with hierarchical ROI organization
- 818 ROI definitions across eight anatomical layers in the VivoQuant implementation
- Literature-informed stereotaxic parcellation of the caudoputamen into dorsomedial (DMS), dorsolateral (DLS), and transitional territories
- Whole-brain and targeted regional quantification
- Platform-specific implementations for PMOD and VivoQuant
- Designed for MRI-guided anatomical registration and quantitative molecular imaging

## PACKAGE AVAILABILITY 
| Platform | Development Status | Availability |
| --- | --- | --- |
| PMOD | Preliminary implementation | Public release forthcoming |
| VivoQuant | Ongoing development and validation | Release pending |
| ANTs | Interoperability not yet verified | Not yet available |

## DEVELOPMENT STATUS 

This resource is under active development as part of graduate research at Stanford University. Preliminary atlas packages are intended for research use and are provided as-is.

Comprehensive technical documentation and anatomical and quantitative validation are ongoing. Users should independently assess registration accuracy, anatomical correspondence, and the suitability of individual ROIs for their imaging resolution and intended application.

## DEVELOPER 

**Ky Cagan**
Stanford University  
Department of Comparative Medicine

## CITATION AND ACKNOWLEDGEMENTS 

This atlas builds upon the Allen Mouse Brain Common Coordinate Framework developed by the Allen Institute for Brain Science.

Wang, Q., et al. (2020). The Allen Mouse Brain Common Coordinate Framework: A 3D Reference Atlas. *Cell*, 181(4), 936–953.e20.

https://doi.org/10.1016/j.cell.2020.04.007

A formal methods manuscript describing the atlas architecture, customized anatomical parcellations, software implementations, and validation procedures is planned.

## LICENSING 
Distribution and use of atlas packages are subject to applicable source atlas licensing and attribution requirements. Package-specific licensing information will be provided upon release.
