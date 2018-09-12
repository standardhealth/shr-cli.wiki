# Declarations

## Element

```
Element: Altitude
```

Declares a new element as a well-defined building block. It makes no sense as a stand-alone item in a health record.

## EntryElement

```
EntryElement: RespiratoryRate
```

Declares a new element that can serve as a stand-alone item in a health record or can be used as a building block.

## Abstract Element

```
Abstract Element: Role
```

Declares a new element than cannot be instantiated, but instead should be used as a base class for other elements.

_NOTE: The grammar style is inconsistent in that `EntryElement` has no space, but `Abstract Element` does._