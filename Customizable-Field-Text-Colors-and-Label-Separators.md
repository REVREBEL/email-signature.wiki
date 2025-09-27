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

---

<details>
<summary>Tips and commands</summary>

#### Interacting with Sourcery

- **Trigger a new review:** Comment `@sourcery-ai review` on the pull request.
- **Continue discussions:** Reply directly to Sourcery's review comments.
- **Generate a GitHub issue from a review comment:** Ask Sourcery to create an
  issue from a review comment by replying to it. You can also reply to a
  review comment with `@sourcery-ai issue` to create an issue from it.
- **Generate a pull request title:** Write `@sourcery-ai` anywhere in the pull
  request title to generate a title at any time. You can also comment
  `@sourcery-ai title` on the pull request to (re-)generate the title at any time.
- **Generate a pull request summary:** Write `@sourcery-ai summary` anywhere in
  the pull request body to generate a PR summary at any time exactly where you
  want it. You can also comment `@sourcery-ai summary` on the pull request to
  (re-)generate the summary at any time.
- **Generate reviewer's guide:** Comment `@sourcery-ai guide` on the pull
  request to (re-)generate the reviewer's guide at any time.
- **Resolve all Sourcery comments:** Comment `@sourcery-ai resolve` on the
  pull request to resolve all Sourcery comments. Useful if you've already
  addressed all the comments and don't want to see them anymore.
- **Dismiss all Sourcery reviews:** Comment `@sourcery-ai dismiss` on the pull
  request to dismiss all existing Sourcery reviews. Especially useful if you
  want to start fresh with a new review - don't forget to comment
  `@sourcery-ai review` to trigger a new review!
  
#### Customizing Your Experience

Access your [dashboard](https://app.sourcery.ai) to:
- Enable or disable review features such as the Sourcery-generated pull request
  summary, the reviewer's guide, and others.
- Change the review language.
- Add, remove or edit custom review instructions.
- Adjust other review settings.

#### Getting Help

- [Contact our support team](mailto:support@sourcery.ai) for questions or feedback.
- Visit our [documentation](https://docs.sourcery.ai) for detailed guides and information.
- Keep in touch with the Sourcery team by following us on [X/Twitter](https://x.com/SourceryAI), [LinkedIn](https://www.linkedin.com/company/sourcery-ai/) or [GitHub](https://github.com/sourcery-ai).

</details>
