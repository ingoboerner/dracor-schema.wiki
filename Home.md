Welcome to the dracor-schema wiki!

## ODD Some How Tos and Tasks 
(Move this to a new page maybe!)

### TEI Oxygen Framework ODD
Go to settings, Document Type Association; on project level (maybe) deactivate all BUT "TEI ODD"

<img width="1074" alt="Bildschirmfoto 2024-04-04 um 08 38 04" src="https://github.com/ingoboerner/dracor-schema/assets/12182347/4a41b08c-384e-4d1d-af65-4b473cd371f6">

The pane "Transformation Scenarios" should now include the typical transformations, e.g. ODD to XHTML, ..

<img width="285" alt="Bildschirmfoto 2024-04-04 um 09 14 05" src="https://github.com/ingoboerner/dracor-schema/assets/12182347/14a90803-e54f-4fff-aecf-92850ff1d2da">

### Examples

```
<exemplum source="#ger000389">
  <egXML xmlns="http://www.tei-c.org/ns/Examples">
    <keywords>
      <term type="genreTitle">Tragedy</term>
    </keywords>
  </egXML>
  <ab>Keywords used to classify genre of the play <ref target="https://dracor.org/id/ger000389">Laube: Struensee</ref>.</ab>
</exemplum>
```

* `<exemplum>` SHOULD have an attribute `@source` which contains the unique identifier of a DraCor play (as a data pointer, therefore `#`!)
[Maybe later define prefix in `<prefixDef>` to have abbreviated URLs...])
* the XML fragment from the DraCor file MUST be contained in `<egXML>` with explicit TEI Examples namespace `@xmlns`
* After the code snippet there SHOULD be a short comment in the block element `<ab>`
* In this comment there SHOULD be an explicit link to the play containing author and title; the explicit link MUST be included in the attribute `@target` of the element `<ref>`.


**TASKS**:
* Add real world examples from DraCor corpora to all elements `<elementSpec>`; find things to fix with xPath `//elementSpec[not(exemplum)]`
* identify examples `<exemplum>` that are not explicitly linked to a play by attribute `@source`: xPath `//exemplum[not(@source)]`

