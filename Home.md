# REVREBEL Email Signature
(Outlining differences from upstream)

> This project is a **fork** of the upstream repository.  
> We maintain additional features and workflow improvements that are **not (yet) merged upstream**.  
> Use this Wiki to track fork-only changes, migration notes, and developer workflows.

---

## At a Glance

- **Upstream repo:** (https://github.com/REVREBEL/email-signature)
- **Fork repo:** (https://github.com/antonreshetov/mysigmail)
- **Status:** Actively maintained; upstream changes synced periodically  
- **License:** This project is licensed under the [AGPL-3.0](https://github.com/antonreshetov/mysigmail/blob/master/LICENSE) for non-commercial use.

---

## Contents

- [What’s in this Fork?](#whats-in-this-fork)
- [Getting Started](#getting-started)
- [Keeping Up with Upstream](#keeping-up-with-upstream)
- [Added Feature Index](Added-Feature-Index)
- [Developer Guide](#developer-guide)
- [Conventions](#conventions)
- [CI / Automation](#ci--automation)
- [FAQ](#faq)
- [Support](#support)

---

## What’s in this Fork?

Key additions unique to this fork (high-level; details live in **Fork Diffs**):

- **Customizable field text colors** (default / main / secondary) with UI controls.
- **Configurable label separators** across signature templates.
- **`hyperlink` field type** (title, underline, label-based link display).
- **Custom social icons** via `SocialLinkInput` (default set or custom URLs).
- **Template10**: a new signature template, registered for preview.
- **Email-safe HTML output** for icons (`<img>` with inline styles).
- **JSON state loader/downloader** (`useSignatureData`) for quicker setup.
- **Docs & Community**: CONTRIBUTING/CODE_OF_CONDUCT, PR/issue templates.
- **CI**: bots for `need reproduction` auto-comments, stale issue cleanup.

See: **[Added-Feature-Index](Added-Feature-Index)** for page-by-page breakdowns.

---

## Getting Started

### Prerequisites
- Node.js LTS (via `nvm` recommended)
- pnpm or npm (team default: <ADD CHOICE>)

### Install & Run
```bash
# clone fork
git clone https://github.com/<your-org>/<repo>.git
cd <repo>

# node version
nvm use || nvm install

# install deps
pnpm install    # or: npm ci

# dev
pnpm dev        # or: npm run dev

