_(note: this documentation is in the process of being further expanded and is an actively updating document.)_

## Table of Reference

#### [General Overview](#general-overview)

***

## General Overview

The SHR CIMPL (**C**linical **I**nformation **M**odeling **P**rofiling **L**anguage) is a domain specific language for defining clinical information models. It was designed to be simple and compact, while coming with tools to produce CIMCORE (the SHR computable representation) and FHIR profiles. 

***

## Data Element

#### `Element` or `EntryElement` (_string_)
Element declaration.

#### `Concept` (_string_)

Concept encodes the data element meaning 

#### `fqn` (_string_)

The full identifier of an element, as a combination of its name and namespace, e.g. `shr.oncology.TNMStage`. 

#### `description` (_string_)

