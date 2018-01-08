## Table of Reference

#### [General Overview](#general-overview)

#### [Data Elements](#data-element)
* [name](#name) (_string_)
* [namespace](#DEnamespace) (_string_)
* [fqn](#DEfqn) (_string_)
* [description](#DEdescription) (_string_)
* [isEntry](#DEisEntry) (_boolean_)
* [isAbstract](#DEisAbstract) (_boolean_)
* [basedOn](#DEbasedOn) (_string_)
* [hierarchy](#DEhierarchy) (_array_)
* [concepts](#DEconcepts) (_array_)
* [value](#DEvalue) (_dictionary_)
  * [valueType](#DEvalueType) (_string_)
  * [card](#DEcard) (_dictionary_)
  	* [min](#DEcardmin) (_integer_)
	* [max](#DEcardmax) (_integer_)
	* [history](#DEcardhistory) (_array_)
  * [constraints](#DEconstraints) (_array_)
    * [valueSet](#DEcstvalueSet) (_dictionary_)
    * [type](#DEcsttype) (_dictionary_)
    * [includesType](#DEcstincludesType) (_array_)
    * [includesCode](#DEcstincludesCode) (_array_)
    * [fixedValue](#DEcstfixedValue) (_dictionary_)
    * [subpaths](#DEcstsubpaths) (_dictionary_)
  * [inheritance](#DEinheritance) (_array_)
    * [status](#DEstatus) (_string_)
    * [from](#DEfrom) (_string_)
* [fields](#DEfields) (_array_)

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

#### Name

The name of the element.

#### Namespace

The namespace to which the element belongs. It is good practice to prefix the namespace with an organization identifier, e.g. `shr.oncology`.

#### FQN

The full identifier of an element, as a combination of its name and namespace, e.g. `shr.oncology.TNMStage`. 

#### Description

The textual description of the element.

#### IsEntry

The status of the element as an health record entry.

#### IsAbstract

The status of the element as an abstract element.

#### Concepts

An array of the element's corresponding concept codes. Each concept in the array is represented by a dictionary object with the following fields:

* system (_uri_)

  The uri of the concept code's code system. 

* code (_string_)

  The concept code.

* display (_string_)

  An optional external display name for this concept.

#### Value 

This is, in essence, what the element _is_. This generally takes the form of a `primitive`, a more advanced concept such as a `Coding` or a `CodeableConcept`, or an entirely separate element altogether (e.g. `Finding`, `ObservationComponent`, etc.)

The `value` field takes the form of a dictionary object with following properties:

* valueType (_string_)

  An attribute for the type of the value. A value can be one of three separate types:
  1. `IdentifiableValue`: A value that can be properly identified as a compositional element or primitive.
  2. `ChoiceValue`: A list of individual `value` options.
  3. `RefValue`: A reference to a preexisting value, (as opposed to a new instance).

  A value of type `ChoiceValue` has a additional field `options` that is an array of `values`s.


* card (_dictionary_)
  The final cardinality of element after all cardinality constraints have been applied, in essence, how _many_ instances of the value are to be expected.

  * min (_integer_)

   The minimum number of instances to be expected. 

  * max (_integer_)

   The maximum number of instances to be expected.

  * history (_array_)
   The history of value's cardinality constraints through each of the element's base elements, tracing it from its original definition. (TBD: expand documentation on history dictionary objects in array)

#### Constraints 
*  valueSet (_dictionary_)
*  type (_dictionary_)
*  includesType (_array_)
*  includesCode (_array_)
*  fixedValue (_dictionary_)
*  subpaths (_dictionary_)

#### Inheritance 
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