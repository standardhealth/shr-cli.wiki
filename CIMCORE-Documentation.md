_(note: this documentation is in the process of being further expanded, and is an actively updating document.)_

## Table of Reference

#### [General Overview](#general-overview)

#### [Data Elements](#data-element)
* [name](#name) (_string_)
* [namespace](#namespace) (_string_)
* [fqn](#fqn) (_string_)
* [description](#description) (_string_)
* [isEntry](#isEntry) (_boolean_)
* [isAbstract](#isAbstract) (_boolean_)
* [basedOn](#basedOn) (_string_)
* [hierarchy](#hierarchy) (_array_)
* [concepts](#concepts) (_array_)
* [value](#value) (_dictionary_)
  * [valueType](#valueType) (_string_)
  * [card](#card) (_dictionary_)
  	* [min](#cardmin) (_integer_)
	* [max](#cardmax) (_integer_)
	* [history](#cardhistory) (_array_)
  * [constraints](#constraints) (_array_)
    * [valueSet](#cstvalueSet) (_dictionary_)
    * [type](#csttype) (_dictionary_)
    * [includesType](#cstincludesType) (_array_)
    * [includesCode](#cstincludesCode) (_array_)
    * [fixedValue](#cstfixedValue) (_dictionary_)
    * [subpaths](#cstsubpaths) (_dictionary_)
  * [inheritance](#inheritance) (_array_)
    * [status](#status) (_string_)
    * [from](#from) (_string_)
* [fields](#fields) (_array_)

#### [Value Sets](#value-set)
* [name](#VSname) (_string_)
* [namespace](#VSnamespace) (_string_)
* [fqn](#VSfqn) (_string_)
* [description](#VSdescription) (_string_)
* [concepts](#VSconcepts) (_array_)
* [url](#VSurl) (_url_)
* [values](#VSvalues) (_array_)
* [rules](#VSrules) (_dictionary_)
  * [includesDescendants](#VSincludesDescendants) (_array_)
  * [includesFromCode](#VSincludesFromCode) (_array_)
  * [includesFromCodeSystem](#VSincludesFromCodeSystem) (_array_)
  * [excludesDescendants](#VSexcludesDescendants) (_array_)

#### [Mappings](#mapping)
* [name]($MAPname) (_string_)
* [namespace]($MAPnamespace) (_string_)
* [fqn]($MAPfqn) (_string_)
* [targetSpec]($MAPtargetSpec) (_string_)
* [targetItem]($MAPtargetItem) (_url_)
* [mappings]($MAPmappings) (_dictionary_)
  * [fieldMapping](#MAPfieldMapping) (_array_)
  * [cardMapping](#MAPcardMapping) (_array_)
  * [fixedValueMapping](#MAPfixedValueMapping) (_array_)

***

## General Overview

The SHR CIMCORE (**C**linical **I**nformation **M**odeling **Co**mputable **Re**presentation) is easily computable health care modeling representation, designed to be comprehensive and intelligently structured, as well as **simple** enough to easily store model information for parsing and cross language interoperability.

The architecture of it has three clinical information modeling and profile components: `DataElements`, `ValueSets`, and Profile `Mappings`, with each separate definition generated into a discrete file. These files are organized into folders on the namespace level. Additionally, there should be project level and namespace level meta data files. The structures of these files are defined below.

***

## Data Element

#### `name`

The name of the element.

#### `namespace`

The namespace to which the element belongs. It is good practice to prefix the namespace with an organization identifier, e.g. `shr.oncology`.

#### `fqn`

The full identifier of an element, as a combination of its name and namespace, e.g. `shr.oncology.TNMStage`. 

#### `description`

The textual description of the element.

#### `isEntry`

The status of the element as an health record entry.

#### `isAbstract`

The status of the element as an abstract element.

#### `concepts`

An array of the element's corresponding concept codes. Each concept in the array is represented by a dictionary object with the following fields:

* ###### `system` (_uri_)

  The uri of the concept code's code system. 

* ###### `code` (_string_)

  The concept code.

* ###### `display` (_string_)

  An optional external display name for this concept.

#### `value` 

This is, in essence, what the element _is_. This generally takes the form of a `primitive`, a more advanced concept such as a `Coding` or a `CodeableConcept`, or an entirely separate element altogether (e.g. `Finding`, `ObservationComponent`, etc.)

The `value` field takes the form of a dictionary object with following properties:

* ##### `valueType` (_string_)

  An attribute for the type of the value. A value can be one of three separate types:
  1. `IdentifiableValue`: A value that can be properly identified as a compositional element or primitive.
  2. `ChoiceValue`: A list of individual `value` options.
  3. `RefValue`: A reference to a preexisting value, (as opposed to a new instance).

  A value of type `ChoiceValue` has a additional field `options` that is an array of `values`s.


* ##### `card` (_dictionary_)
  The final cardinality of element after all cardinality constraints have been applied, in essence, how _many_ instances of the value are to be expected.

  * ###### `min` (_integer_)

   The minimum number of instances to be expected. 

  * ###### `max` (_integer_)

   The maximum number of instances to be expected.

  * ###### `history` (_array_)
   The history of value's cardinality constraints through each of the element's base elements, tracing it from its original definition. (TBD: expand documentation on history dictionary objects in array)

* ##### `constraints` 
    The collection of constraints applied to the value and its subfields (see: [subpaths](######subpaths) for the subfield constraints). This includes both constraints defined on the element level, and constraints inherited from the element's base elements. 
    
    The structure of the `constraints` field divides the constraints into _types_ of constraint. Each type of constraint is either a single value in the form of a dictionary object, or it is an array of multiple dictionary objects, as defined below. 
    
    Additionally, each constraint contains `lastModifiedBy` information detailing where in the element's hierarchy the constraint was latest defined or modified, identified in the form of a fully qualified name (FQN).
    1. ###### `valueSet` (_dictionary_)
        A constraint that fixes a value to be from a specific value set, with different levels of requirement. The value set constraint object has the following fields:
        * `uri`: The uri reference of the value set. 
        * `bindingStrength`: The level of requirement for this constraint. The binding strength can have the following strengths:
            1. `REQUIRED`
            2. `EXTENSIBLE`
            3. `PREFERRED`
            4. `EXAMPLE`
        * `lastModifiedBy`
    2. ###### `type` (_dictionary_)
        A constraint that further defines a value to be a more specific _type_ of the value, for example `Animal is type Dog`. (This is akin to casting to a subclass). The type constraint object has the following fields:
        * `fqn`: The fully qualified name that identifies the specific target type, e.g. `shr.finding.QuestionAnswer`.
        * `onValue`: A boolean that determines whether the value object itself is being constrained, or if the _value object's value_ is receiving the constraint. (TBD: refine documentation that explains `onValue`)
        * `lastModifiedBy`
    3. ###### `includesType` (_array_)
        For a value that is a list of objects, this constraint specifies the specific quantity of particular types of objects within the value. The `includesType` field is an array that contains constraint objects of the following form:
        * `fqn`: The fully qualified name that identifies the included type, e.g. `shr.finding.QuestionAnswer`.
        * `card`: The final quantity of the included type of object, in essence, how _many_ instances of the object are to be expected. Contains a range of minimum and maximum expected quantity. 
           * `min`
           * `max`
        * `isOnValue`: (TBD: this may be taken out of CIMCORE, documentation will be shortly updated to reflect decision)
        * `lastModifiedBy`
    4.  ###### `includesCode` (_array_)
        A constraint that specifies specific codes to be included in the value. The `includesCode` field is an array that contains constraint objects of the following form:
        * `system`: See [system](######system)
        * `code`: See [code](######code)
        * `lastModifiedBy`
    5. ###### `fixedValue` (_dictionary_)
       A constraint that fixes the value to a specifc `code` or `boolean` value. The fixed value constraint object takes the following form: 
       * `type`: The type of the fixed value, either `code` or `boolean` (TBD: potentially expanding to other primitives, confirm for documentation) 
       * `value`: 
          In the case of `boolean`, `value` is simply a `true` or `false` boolean.
          In the case of `code`, the `value` field is an object of the following form:
          * `system`: See [system](######system)
          * `code`: See [code](######code)
       * `lastModifiedBy`

    6. ####### `subpaths` (_dictionary_)

* ##### Inheritance 
 *  status (_string_)
 *  from (_string_)

#### fields (_array_)

***

## Value Sets

#### Name

The name of the value set.

#### Namespace

The namespace to which the value set belongs. It is good practice to prefix the namespace with an organization identifier, e.g. `shr.oncology`.

#### FQN

The full identifier of a value set, as a combination of its name and namespace, e.g. `shr.oncology.BrcaReceptorStatusVS`. 

#### Description

The textual description of the value set.

***

## Mappings

#### Name

The name of the element being mapped.

#### Namespace

The namespace to which the element and mapping belongs. It is good practice to prefix the namespace with an organization identifier, e.g. `shr.oncology`.

#### FQN

The full identifier of the element being mapped, as a combination of its name and namespace, e.g. `shr.oncology.TNMStage`. 


***

## Project Meta Data