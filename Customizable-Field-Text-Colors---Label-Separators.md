<br>

<img align="right"
src="https://img.shields.io/badge/Sep%2019%2C%202025-163666?style=for-the-badge" />
# Customizable Field Text Colors and Label Separators

<br>

## Overview
Add support for customizable field text colors and label separators with corresponding UI controls and template updates

<br>

## New Features:
* Add color attribute to BasicTool and UI controls for selecting default, main, or secondary text colors in form fields
* Introduce label separator selection in options and apply customizable separators in signature templates

## Enhancements:
* Refactor initialization logic with watchEffect for default field properties
* Compute dynamic text color in Field and JobFields components based on selected color options
* Update getAnchorAttrs to accept a color and analytics options object and unify href assignment

## Documentation:
* Add labelSeparator options to attributes data for configuring label separators

## Chores:
* Expanded useSignatures availability list to include SignatureTemplate10

<br>
<br>

# Reviewer's Guide

Introduces configurable label color and custom label separators across form components and templates, refactors link attribute logic into a unified options-based handler, and extends supporting types and settings accordingly.

#### Entity relationship diagram for updated BasicTool and OptionsTool types

```mermaid
erDiagram
  BasicTool {
    string type
    string value
    string title
    string color "main | secondary | default"
    boolean underline
  }
  OptionsTool {
    string fontFamily
    number fontSize
    string jobSeparator
    string labelSeparator
    string mainColor
    string secondaryColor
    number column1Width
  }
```

#### Class diagram for updated getAnchorAttrs and AnchorAttrsOptions

```mermaid
classDiagram
  class AnchorAttrsOptions {
    string color
    boolean enableAnalytics
    string analyticTag
  }
  class getAnchorAttrs {
    +getAnchorAttrs(tool: BasicTool, options: AnchorAttrsOptions): AnchorHTMLAttributes
  }
  getAnchorAttrs --> AnchorAttrsOptions
```

#### Class diagram for updated BasicTool and OptionsTool interfaces

```mermaid
classDiagram
  class BasicTool {
    type: Basic
    value: string
    title: string
    color: "main | secondary | default"
    underline: boolean
  }
  class OptionsTool {
    fontFamily: string
    fontSize: number
    jobSeparator: string
    labelSeparator: string
    mainColor: string
    secondaryColor: string
    column1Width: number
  }
```

### File-Level Changes

| Change | Details | Files |
| ------ | ------- | ----- |
| Default field color and improved form UI implementations | <ul><li>Initialized default color for new and reset fields</li><li>Replaced type-specific watch with watchEffect for reactive defaults</li><li>Standardized checkbox markup with explicit id/label pairing</li><li>Added color selection via UiSelect for non-hyperlink fields</li></ul> | `src/components/basic/FormItem.vue`<br/>`src/components/basic/AddNewField.vue` |
| Unified anchor attribute generation | <ul><li>Changed getAnchorAttrs signature to accept an options object</li><li>Consolidated style.color assignment and href logic for link, email, phone</li><li>Returned a single attrs object instead of separate code paths</li></ul> | `src/components/templates/components/utils/index.ts` |
| Dynamic text color and customizable label separators in templates | <ul><li>Added computedTextColor based on model.color and theme options</li><li>Rendered labelSeparator from options in Field.vue and JobFields.vue</li><li>Updated getAnchorAttrs bindings and inline underline/textColor styles</li></ul> | `src/components/templates/components/main/Field.vue`<br/>`src/components/templates/components/main/JobFields.vue` |
| Extended options form with label separator setting | <ul><li>Added labelSeparator computed prop to options form</li><li>Inserted UiSelect field for label separator in Form.vue</li><li>Defined labelSeparator options in attributes.ts</li></ul> | `src/components/options/Form.vue`<br/>`src/data/attributes.ts` |
| Type definitions and template availability updated | <ul><li>Added optional color to BasicTool interface</li><li>Added optional labelSeparator to OptionsTool interface</li><li>Included new template in useSignatures availability list</li></ul> | `src/composables/signatures/types/index.ts`<br/>`src/composables/signatures/useSignatures.ts` |

