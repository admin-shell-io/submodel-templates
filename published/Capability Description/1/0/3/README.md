## Capability Description bug-fix version 1.0.3

This folder contains a bug-fix release of the submodel template artifacts.
It builds on version 1.0.2, whose artifacts are unchanged.
The AASX package is generated from the template JSON (tools/build_aasx.py).

### Artifacts in this directory

- JSON: IDTA 02020_Template_Capability_Description.json
- AASX: IDTA 02020_Template_Capability_Description.aasx (AAS metamodel V3.1)
- PDF: IDTA 02020_Submodel_Capability_Description.pdf (version 1.0.3, December 2026)

### Corrections in the submodel template

- the relationship element PropertyRealizedBy, already named in Section 1.8.2 of the specification, is added to the PropertyContainer with its ConceptDescription
- SameProperty gets the EditIdShort qualifier, like PropertyRealizedBy
- the semanticId of PropertyRange is corrected to https://admin-shell.io/idta/CapabilityPropertyType/Range/1/0, as in the specification; the unused ConceptDescription https://admin-shell.io/idta/CapabilityPropertyEnumType/Range/1/0 is removed
- the four alternative elements inside PropertySubmodelList are removed, because a SubmodelElementList may not mix element types (AASd-108, AASd-109, AASd-114); the allowed element types are defined in Table 12 of the specification
- the Recursion qualifier of PropertySubmodelList has the type SMT/Recursion instead of a second SMT/Cardinality (AASd-021)
- values that must be empty in templates are removed: first and second of all relationship elements, the value of OperationConstraint and the contentType of OCLConstraint
- all ConceptDescriptions have a displayName and a description

### Corrections in the specification

- PropertyRealizedBy is added to Table 10 and Figure 4
- missing table headings and figure captions are added
- the table of contents, list of figures and list of tables are updated
- the outdated statement on IDTA 02001 (Module Type Package) is removed from Section 1.8.4
- typos are corrected
