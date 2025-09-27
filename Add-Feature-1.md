<br>

<img align="right"
src="https://img.shields.io/badge/Sep%2019%2C%202025-163666?style=for-the-badge" />
# Custom Icons + Hyperlink Type Feature
 
<br>

## Overview  

<br>

### Custom Icons
Added ability for user to add custom icons. 
Added new type "Hyperlink" that allows the signature to display a label with an embedded hyperlink.

### Hyperlink Type
Added customizable hyperlink fields and social icons to the signature builder, introduce a new template, and refactor form and component handling for cleaner state management

<br>

## New Features:
- Add 'hyperlink' field type with configurable title, underline option, and label-based hyperlink display in signatures
- Enable custom social icons via a new SocialLinkInput component allowing users to choose default or supply custom icon URLs
- Introduce a tenth signature template (Template10) and register it for preview
- Provide a HTML generator for embedding both default and custom icons as email-safe <img> tags
- Add JSON state loader and downloader with a reactive signature store using useSignatureData

## Enhancements:
- Refactor FormItem to use a computed item and streamline basic tool updates
- Replace SocialUrlInput in social lists with the new SocialLinkInput component
- Add a reusable shadcn-based Checkbox component

## Build:
- Update tsconfig.json to target ESNext with proper module resolution and include patterns
- Add a base tailwind.config.js file
 
<br>

# Reviewer's Guide

This PR refactors basic field binding to use computed items and adds a new “hyperlink” type with title/underline support, integrates custom social icon uploads via a SocialLinkInput component and state, introduces Template10 and related preview integration, adds utilities for HTML generation and JSON state handling, and updates TypeScript and Tailwind configurations.

### File-Level Changes

| Change | Details | Files |
| ------ | ------- | ----- |
| Refactor FormItem to use computed items and add hyperlink support | <ul><li>Replace localValue ref with a computed item based on props.index</li><li>Watch item.type to initialize title and underline for hyperlinks</li><li>Update UI bindings (label, type, value) to use item</li><li>Render hyperlink-specific inputs (link title, underline checkbox)</li><li>Fix remove logic to use itemIndex</li></ul> | `src/components/basic/FormItem.vue` |
| Enhance AddNewField component with hyperlink fields and naming fixes | <ul><li>Rename firstFiled to firstField</li><li>Initialize underline on new field and watch type to set default</li><li>Conditionally render URL placeholder, title input, and underline checkbox for hyperlink</li></ul> | `src/components/basic/AddNewField.vue` |
| Refactor social list to use SocialLinkInput and clean up imports | <ul><li>Switch List.vue item template to SocialLinkInput plus handle icon ordering</li><li>Fix import paths for socialData and add SocialLinkInput import</li></ul> | `src/components/social/list/List.vue` |
| Support hyperlink rendering and dynamic styling in template fields | <ul><li>Hide labels for hyperlinks and adjust anchor content to show label or value appropriately</li><li>Apply dynamic textDecoration and title attributes based on underline and title</li><li>Use fallback colors when textColor prop is undefined</li></ul> | `src/components/templates/components/main/Field.vue`<br/>`src/components/templates/components/main/JobFields.vue` |
| Add Template10 and integrate into signature preview | <ul><li>Define new SignatureTemplate10 in data/templates.ts</li><li>Create Template10.vue with full layout</li><li>Import Template10 and register in Signature.vue</li></ul> | `src/data/templates.ts`<br/>`src/components/preview/Signature.vue`<br/>`src/components/templates/Template10.vue` |
| Implement customSocialIcons state and SocialLinkInput component | <ul><li>Add customSocialIcons computed getter/setter in useSignatures</li><li>Create SocialLinkInput.vue for default vs custom icon URL selection</li><li>Update store signatureState to include customSocialIcons</li><li>Use customSocialIcons in Social.vue to override default icons and backgrounds</li></ul> | `src/composables/signatures/useSignatures.ts`<br/>`src/components/templates/components/main/Social.vue`<br/>`src/components/forms/SocialLinkInput.vue`<br/>`src/store/signature.ts` |
| Add HTML generator and JSON import/export utilities | <ul><li>Create useHtmlGenerator.ts to convert icon placeholders to inline img tags</li><li>Create useSignatureData.ts for download/upload JSON state</li></ul> | `useHtmlGenerator.ts`<br/>`useSignatureData.ts` |
| Update types and configurations | <ul><li>Extend Basic type union and BasicTool interface with 'hyperlink', title, underline</li><li>Adjust tsconfig.json for ESNext, strict, include/exclude, module resolution</li><li>Add tailwind.config.js</li></ul> | `src/composables/signatures/types/index.ts`<br/>`tsconfig.json`<br/>`tailwind.config.js` |
| Add and export Checkbox component for reka-ui integration | <ul><li>Create Checkbox.vue wrapping reka-ui CheckboxRoot with reactiveOmit and class utility</li><li>Export Checkbox component in index.ts</li></ul> | `src/components/ui/shadcn/checkbox/Checkbox.vue`<br/>`src/components/ui/shadcn/checkbox/index.ts` |