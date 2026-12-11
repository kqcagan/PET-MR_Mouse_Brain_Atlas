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
| ANTs / ANTsPy | Preliminary computational interoperability demonstrated | Experimental implementation 
| Open-format NIfTI | Experimental multilayer representation | Release pending |

## DEVELOPMENT STATUS 

This resource is under active development as part of graduate research at Stanford University. Preliminary atlas packages are intended for research use and are provided as-is.

Comprehensive technical documentation and anatomical and quantitative validation are ongoing. Users should independently assess registration accuracy, anatomical correspondence, and the suitability of individual ROIs for their imaging resolution and intended application.

## DEVELOPER 

**Ky Cagan**

Stanford University  
Department of Comparative Medicine

## CITATION AND ACKNOWLEDGEMENTS 

The PET–MR Mouse Brain Atlas is a derivative anatomical resource based on the Allen Mouse Brain Common Coordinate Framework (CCFv3), developed by the Allen Institute for Brain Science.

Modifications include hierarchical ROI implementation, literature-informed stereotaxic parcellation of the caudoputamen, and platform-specific adaptations for quantitative preclinical neuroimaging.

## ORIGINAL ATLAS AND SOURCE DATA 
Allen Institute for Brain Science. Allen Mouse Brain Common Coordinate Framework (CCFv3) (RRID:SCR_020999).

- [Allen Brain Map](https://brain-map.org/)
- [Adult Mouse Brain Reference Atlas](https://brain-map.org/support/documentation/adult-mouse-brain-reference-atlas)
- [CCFv3 Source Data](https://download.alleninstitute.org/informatics-archive/current-release/mouse_ccf/)

## PRIMARY REFERENCE 

Wang, Q., et al. (2020). The Allen Mouse Brain Common Coordinate Framework: A 3D Reference Atlas. *Cell*, 181(4), 936–953.e20.

https://doi.org/10.1016/j.cell.2020.04.007

A formal methods manuscript describing the atlas architecture, customized anatomical parcellations, software implementations, and validation procedures is planned.

## CITATION OF THIS RESOURCE 

A methods manuscript describing the customized atlas architecture, anatomical parcellations, software implementations, and validation procedures is in preparation.

## ATTRIBUTION POLICY  
Use of the underlying Allen Institute resources is subject to the [Allen Institute Citation Policy](https://alleninstitute.org/legal/citation-policy).

## LICENSING AND TERMS OF USE 


This resource incorporates and modifies anatomical data from the Allen Mouse Brain Common Coordinate Framework (CCFv3).

The underlying Allen Institute content and derivative atlas packages are subject to the applicable Allen Institute Terms of Use and Citation Policy, including restrictions on commercial redistribution.

- [Allen Institute Terms of Use](https://alleninstitute.org/legal/terms-of-use)
- [Allen Institute Citation Policy](https://alleninstitute.org/legal/citation-policy)

The atlas is intended for noncommercial research use and is provided as-is, without warranty.

This resource was independently developed and is not an official Allen Institute product.
