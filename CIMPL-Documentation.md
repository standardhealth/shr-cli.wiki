_(note: this documentation is in the process of being further expanded and is an actively updating document.)_

_This is a comprehensive guide to CIMPL syntax.  If you're looking for a quick introduction to CIMPL and `shr-cli` environment setup, try the [Hello World](https://github.com/standardhealth/shr-cli/wiki/Hello-World). If you're looking for a more in-depth introduction, try the [Tutorial](https://github.com/standardhealth/shr-cli/wiki/Tutorial)._

## Table of Reference

#### [1 General Overview](#general-overview)
* [1.1 Conventions and Constraints](#conventions-and-constraints)
  * [1.1.1 Whitespace](#whitespace)
  * [1.1.2 Naming Conventions](#naming-conventions)
  * [1.1.3 Ordinality](#ordinality)
  * [1.1.3 Naming Collisions](#naming-collisions)
#### [2 Namespace](#namespace)
* [2.1 Grammar](#grammar)
* [2.2 Declaration](#declaration)
* [2.3 Description](#description)
* [2.4 Uses](#uses)
* [2.5 Url Shorthands](#url-shorthands)
* [2.6 Codesystems](#codesystems)
#### [3. Data Element](#data-element)
* [3.1 Required](#required)
  * [3.1.1 Declaration](#declaration-1)
  * [3.1.2 Concept Code](#concept-code)
  * [3.1.3 Inheritance](#inheritance)
  * [3.1.4 Description](#description-1)
* [3.2 Fields](#fields)
  * [3.2.1 Value](#value)
  * [3.2.2 Field](#field)
  * [3.2.3 Inherited Field](#inherited-field)
* [3.3 Field Constraints](#field-constraints)
  * [3.3.1 No Constraint](#no-constraint)
  * [3.3.2 Includes Code](#includes-code)
  * [3.3.3 Type](#type)
  * [3.3.1 Includes Type](#includes-type)
  * [3.3.2 Cardinal](#cardinal)
  * [3.3.3 Fixed Type](#fixed-type)
  * [3.3.3 Value Set](#value-set)
#### [4. Mappings](#mappings)
* [4.1 Sample Mapping](#sample-mapping)
* [4.2 Grammar](#grammar-1)
* [4.3 Namespace](#namespace-1)
* [4.4 Element Mapping](#element-mapping)
* [4.5 Field Mapping](#field-mapping)
#### [5. Value Sets](#value-sets)
* [5.1 Sample Value Set](#sample-value-set)
* [5.2 Grammar](#grammar-2)
* [5.3 Namespace](#namespace-2)
* [5.4 Codesystems](#codesystems-1)
* [5.5 Declaration](#declaration-2)
* [5.6 Description](#description-2)
* [5.7 Code-Value Declaration](#code-value-declaration)
#### [6. Future Architectural Considerations](#future-architectural-considerations)


***

## General Overview

The SHR CIMPL (**C**linical **I**nformation **M**odeling **P**rofiling **L**anguage) is a domain specific language for defining clinical information models. It was designed to be simple and compact, while coming with tools to produce CIMCORE (the SHR computable representation) and FHIR profiles. 

### Conventions and Constraints

#### Whitespace
Repeated whitespace is generally not meaningful within CIMPL files. So this:
```
Grammar: DataElement 5.0
Namespace: poplin.ps
```
...is equivalent to this:
```
Grammar:        DataElement 5.0

  Namespace:    poplin.ps
```
#### Naming Conventions
##### File names
* Data Element files: `namespace.txt`
* Value Set files: `namespace_vs.txt`
* Mapping files: `namespace_map.txt`

_Note: any periods in the `namespace` should be replaced by underscores_

##### Namespaces: 
A namespace conventionally is denominated by the authoring organization and the broad category of elements the namespace defines, delineated by a period. For example:
```
Namespace: shr.oncology
```
_Note: The organization name is recommended, but not required,_ ```Namespace: oncology``` _is also allowed._

##### Elements
Elements are conventionally defined in [Pascal Casing](http://wiki.c2.com/?PascalCase). For example: 
```
Element: GeologicalLocation
```
_Note: Letters, numbers, and `-`'s are allowed. However, it is required that an element name begins with an uppercase letter._

##### Value Sets
Value Sets are conventionally defined in [Pascal Casing](http://wiki.c2.com/?PascalCase), with an additional "VS" suffix. For example:
```
ValueSet: HomeEnvironmentRiskVS
```
_Note: It is required that an Value Set name begins with an uppercase letter._

##### Code Sets
Within a custom value set, the individual codes are conventionally written in underscored [Snake Casing](https://en.wikipedia.org/wiki/Snake_case). For example:
```
ValueSet:          HomeEnvironmentRiskVS
#smoke_detectors   "No Smoke Detectors"
#radiation         "Radon or other radiation source"
#swimming_pool     "Swimming Pool"
```

#### Ordinality
CIMPL does not enforce or require ordinality in any of its definitions, i.e. an element defined at the bottom of the file can be used as field on an element defined at the top.

There is, however, a requirement for a file's header information to be at the top of the file, before any definitions.
See: [Namespace](#namespace) and [Sample Namespace And Data Element](#sample-namespace-and-data-element)

#### Naming Collisions
TODO: What happens when two elements in the same namespace have the same name?  What happens when two elements in a different namespace (but one is called in `Uses`) have the same name?

***

## Sample Namespace and Data Element
```
Grammar:        DataElement 4.1
Namespace:      shr.environment
Description:    "The SHR Environment domain contains definitions related to 
                surroundings experienced by the person of record."
Uses:           shr.core, shr.base, shr.allergy, shr.observation, shr.medication
Codesystem:     LNC = http://loinc.org

EntryElement:   FinancialSituation
Concept:        MTH#C0516918
Based on:       Panel
Description:    "Measures of the ability of the subject to obtain and pay for the
                necessities of life."
Value:          CodeableConcept is MTH#C0516918
        PanelCode is LNC#83335-0
0..1            AnnualIncome
0..*            IncomeSource
```

## Namespace

#### Grammar
Defines the grammar version.

| Keywords | Example |
|----------|---------|
| `Grammar` | `Grammar: DataElement 4.1` |

TODO: Allowable values
TODO: Versioning information

#### Declaration
Defines the name of the namespace.

| Keywords | Example |
|----------|---------|
| `Namespace` | `Namespace: shr.environment` |

TODO: Allowable Values
TODO: Best practice
TODO: Conflicts

#### Description
Provides a desription of the namespace.

| Keywords | Example |
|----------|---------|
| `Description` | `Description: "The SHR Environment domain contains definitions related to surroundings experienced by the person of record."` |

TODO: Null description
TODO: Best practice:
TODO: Allowable text
TODO: Unique

#### Uses
Provides a list of the namespaces used within the current namespace.

| Keywords | Example |
|----------|---------|
| `Uses` | `Uses: shr.core, shr.base, shr.allergy, shr.observation, shr.medication` |

TODO: What is necessary
TODO: Explain namespace inheritance
TODO: Namespace collision 
TODO: Ordinality

#### Url Shorthands
Allows for abbreviations of long urls.

| Keywords | Example |
|----------|---------|
| `Path` | `Path: FHIR = http://hl7.org/fhir/ValueSet` |

TODO: Necessary? Why?
TODO: Explain parts

#### Codesystems
Allows for abbrevations of codesystems.

| Keywords | Example |
|----------|---------|
| `Codesystem` | `Codesystem: LNC = http://loinc.org` |

TODO: Necessary? Why?
TODO: Explain parts (ALL CAPS)

## Data Element

### Required

#### Declaration
The name of the element.

| Keywords | Example |
|----------|---------|
| `Element` | `Element: Observation` |
| `EntryElement` | `EntryElement: FinancialSituation` |

* TODO: `Abstract Element` example
* TODO: Explain spacing discrepancy
* TODO: What is the difference between `Element`, `Abstract Element`, and `EntryElement`?

#### Concept Code
Provides the concept code for the element.

| Keywords | Example |
|----------|---------|
| `Concept` | `Concept: MTH#C0516918` |

* TODO: Explain what concept is
* TODO: Explain where it goes
* TODO: Explain why it is or isn't needed

#### Inheritance
Provides the parent element from which the properties are inherited.

| Keywords | Example |
|----------|---------|
| `Based on` | `Based on: Panel` |

* TODO: Explain: Multiple inheritance / Alternatives
* TODO: Explain Selective inheritance

#### Description
The textual description of the element.

| Keywords | Example |
|----------|---------|
 `Description` | `Description: "Measures of the ability of the..."` |

* TODO: Why description / uniqueness / ibid

### Fields

#### Value
Defines what the element is.

| Keywords | Example |
|----------|---------|
| `Value` | `Value: CodeableConcept from QualitativeLikelihoodVS` |

* TODO: Explain what value is
* TODO: Explain what you can do with a value element side
* TODO: Explain what you can do with a value mapping side
* TODO: Explain value quirkiness

#### Field
Object properties on the element.

| Keywords | Example |
|----------|---------|
|| `0..1  AnnualIncome` |

* TODO: Allowable cardinalities
* TODO: How to refer to fields (naming collisions)
* TODO: explain ref()

#### Inherited Field
Object properties on the element inherited from the parent or other elements.

| Keywords | Example |
|----------|---------|
|| `PanelCode is LNC#83335-0` |

* TODO: Weirdness with right hand of constraints

### Field Constraints

* TODO: Beef up explanations

#### No Constraint
A field without constraints.

| Keywords | Example |
|----------|---------|
|| `0..1 GeopoliticalLocation` |
|| `CodeableConcept` |
| `or` | `Value: unsignedInt or positiveInt` |

#### Includes Code
Specifies specific codes to be included in the value.

| Keywords | Example |
|----------|---------|
| `includes` | `ProblemCategory includes #adverse_reaction` |
| `includes` | `Category includes LNC#54511-1 "Behavior"` |

#### Type
Further defines a value to be a more specific type of the value.

| Keywords | Example |
|----------|---------|
| `is type` | `Quantity is type DollarAmount` |

#### Includes Type
Specifies the specific quantity of particular types of objects within the value.

| Keywords | Example |
|----------|---------|
| `includes` | `includes 0..1	PhysicalActivityLevel` |

#### Cardinal
How many instances of the value are to be expected.

| Keywords | Example |
|----------|---------|
|| `0..* LanguageUsed` |
|| `1..2 GovernmentIssuedID` |

#### Fixed Type
Fixes the value to a specifc code or boolean value.

| Keywords | Example |
|----------|---------|
| `is` | `ObservationCode is LNC#82810-3` |

#### Value Set
Fixes a value to be from a specific value set, with different levels of requirement.

| Keywords | Example |
|----------|---------|
| `from` | | `Substance from SubstanceOfAbuseVS` |
| `should be` | `1..1 Status should be from http://hl7.org/fhir/ValueSet/event-status` |
| `must be` | `Priority must be from http://hl7.org/fhir/ValueSet/request-priority` |
| `could be` | `CodeableConcept could be from http://hl7.org/fhir/ValueSet/medication-as-needed-reason` |
| `if covered`| `Category from http://hl7.org/fhir/ValueSet/goal-category if covered` |

***

## Mappings

* TODO: Rewrite

By default, new elements will appear as FHIR extensions unless the element is mapped to an existing FHIR element. These mapping allow for simpler slicing and fixed values.

### Sample Mapping

```
Grammar:	Map 5.0
Namespace:	shr.allergy
Target:		FHIR_STU_3


AllergyIntolerance maps to http://hl7.org/fhir/us/core/StructureDefinition/us-core-allergyintolerance:
    Informant maps to asserter
    Author maps to recorder
    Value maps to code
    ClinicalStatus maps to clinicalStatus
    Entry.CreationTime maps to assertedDate
    Subject maps to patient
    Type maps to type
```

#### Grammar
Defines the grammar version.

| Keywords | Example |
|----------|---------|
| `Grammar` | `Grammar: Map 5.0` |

#### Namespace
Defines the name of the namespace.

| Keywords | Example |
|----------|---------|
| `Namespace` | `Namespace:	shr.allergy` |

### Element Mapping
Maps a cimpl element to a FHIR element.

| Keywords | Example |
|----------|---------|
| `maps to` | `FinancialSituation maps to DiagnosticResult:` |
|| `FinancialSituation:` |

TODO: Explain top level grammar
TODO: Explain left and right grammar convention and exceptions.

### Field Mapping
Maps an shr element field to a FHIR field.

| Keywords | Example |
|----------|---------|
| `maps to` | `AdverseReaction.AllergenIrritant maps to reaction.substance` |
| `slice on` | `Laterality maps to qualifier (slice on = coding.code)` |

* TODO: Introduction to slicing and discriminators
* TODO: `slice at`
* TODO: `slice on`
* TODO: `slice strategy`

***

## Value Sets
The value set files are used to define custom value sets and codes when existing sources like [HL7 v3](https://www.hl7.org/fhir/terminologies-v3.html), [FHIR](https://www.hl7.org/fhir/terminologies-systems.html), [VSAC](https://vsac.nlm.nih.gov/), or [PHIN VADS](https://phinvads.cdc.gov/) are insufficient.

### Sample Value Set
```
Grammar:        ValueSet 5.0
Namespace:      shr.base

ValueSet:       ProposedStatusVS
Description:    "The status of a proposal."
#proposed       "The proposal has been proposed, but not accepted or rejected."
#accepted       "The proposal was accepted."
#rejected       "The proposal was rejected"
```

#### Grammar
Defines the grammar version.

| Keywords | Example |
|----------|---------|
| `Grammar` | `Grammar: ValueSet 5.0` |

#### Namespace
Defines the name of the namespace.

| Keywords | Example |
|----------|---------|
| `Namespace` | `Namespace:	shr.base` |

#### Codesystems
Allows for abbrevations of codesystems.

| Keywords | Example |
|----------|---------|
| `Codesystem` | `Codesystem: LNC = http://loinc.org` |

#### Declaration
Defines the name of the value set.

| Keywords | Example |
|----------|---------|
| `ValueSet` | `ValueSet: ProposedStatusVS` |

#### Description
Defines the name of the value set.

| Keywords | Example |
|----------|---------|
| `Description` | `Description: "The status of a proposal."` |

#### Code-Value Declaration
Define the code or value.

| Keywords | Example |
|----------|---------|
|| `#proposed "The proposal has been proposed, but not accepted or rejected.""` |
|| `CAP#29915		"None/Negative"`|

TODO: Includes/excludes

## Future Architectural Considerations
* To what extent is the `shr-cli` tool specific to SHR versus a general purpose modeling tool (e.g., for [Death Reporting](https://github.com/nightingaleproject/fhir-death-record) or Poplin)?  Should it be re-branded to `cimpl-cli`, complete with `cimpl.core` and `cimpl.base` as key components that are distinct from the SHR?
* Are there any plans to support output of [Open API Specification](https://github.com/OAI/OpenAPI-Specification) files?
* Inclusive output generation, for people that only care about generating FHIR profiles and don't want to wait for other docs to generate