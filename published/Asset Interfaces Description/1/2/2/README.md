## Asset Interfaces Description bug-fix version 1.2.2

This folder contains a bug-fix release of the submodel template artifacts.
It builds on version 1.2.1, whose artifacts are unchanged.
The AASX packages are generated from the template JSON (tools/build_aasx.py).

### Artifacts in this directory

- JSON: IDTA 02017_Template_Asset Interfaces Description.json
- AASX: IDTA 02017_Example_Asset Interfaces Description.aasx (no JSON source; copied unchanged)
- AASX: IDTA 02017_Template_Asset Interfaces Description.aasx (AAS metamodel V3.1)
- PDF: [IDTA 02017_Submodel_Asset Interfaces Description.pdf](../IDTA%2002017_Submodel_Asset%20Interfaces%20Description.pdf) (unchanged, not copied)

### Corrections

- SubmodelElementList `enum` restored in all 8 interface templates (32 places, as in version 1.1), together with its ConceptDescription `https://www.w3.org/2019/wot/json-schema#enum` (#354)
- `bacv_hasValueMap` (2 places): cardinality spelling corrected from `ZerotoOne` to `ZeroToOne`; the ValueMap entry cardinality changed from `ZerotoMany` to `OneToMany`, so a present ValueMap holds at least one entry (#353)
- `bacv_hasLogicalVal` (2 places): qualifier type `data type` renamed to `DataType`

### Issues fixed in this release

- [#353](https://github.com/admin-shell-io/submodel-templates/issues/353)
- [#354](https://github.com/admin-shell-io/submodel-templates/issues/354)
