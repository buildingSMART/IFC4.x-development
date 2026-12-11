# Instructions for AI Agents

## Project Context

This is the official buildingSMART International repository for the **monolithic IFC series (IFC 4.3 through IFC 4.x)**. It maintains the schema model and specification content for Industry Foundation Classes, supporting open, vendor-neutral data exchange for the built environment.

The Git branch identifies the development line; consult [README.md](./README.md), the target branch, and [version.json](./version.json) before making version-specific changes. Branch content is work in progress, even when based on a published specification. Formal releases are identified by release tags and published at <https://standards.buildingsmart.org/>. Do not describe development content as an approved release.

Before making changes, read the [Contributing Guidelines](./.github/CONTRIBUTING.md), particularly [AI-Assisted Contributions](./.github/CONTRIBUTING.md#ai-assisted-contributions), and relevant technical documentation. Follow the [Code of Conduct](./.github/CODE_OF_CONDUCT.md) and [License](./LICENSE.md).

## Repository Layout and Sources

- `schemas/`: editable UML models serialized as XMI. `ifc4x3_add2.uml` is the top-level aggregate importing the subschema files; `propertytypes.uml` contains shared property enumerations. The source is split into files for maintenance, while the IFC series remains monolithic.
- `docs/schemas/`: schema documentation organized by layer and subschema, with entity, type, property set, quantity set, and property enumeration pages.
- `docs/properties/`: property documentation.
- `docs/templates/`: concept template documentation and supporting definitions.
- `docs/assets/` and `docs/figures/`: documentation assets and illustrations.
- `content/`: specification front matter, scope, references, terminology, and other publication text.
- `version.json`: version components and publication status for the checked-out content.
- `.github/workflows/`: validation and publication workflows.

Schema generators and publication tooling are maintained separately in [IFC4.x-tooling](https://github.com/buildingSMART/IFC4.x-tooling). CI checks that repository out into `code/`; do not assume a local `code/` directory contains a complete or current toolchain. Consult the workflows for the checkout layout and dependencies. Published outputs are maintained in [Standards-builds](https://github.com/buildingSMART/Standards-builds).

## General Principles

- Make minimal, focused changes. Avoid unrelated refactoring, reformatting, or dependencies.
- Follow the existing schema architecture, naming conventions, documentation structure, and tooling conventions.
- Preserve compatibility and the intended semantics of entities, attributes, relationships, types, properties, and quantities.
- Distinguish editorial corrections from semantic or normative changes. Even a prose edit can change a requirement.
- Do not invent requirements or silently reinterpret IFC. Raise ambiguities and proposed normative changes for maintainer review.
- Keep changes appropriate to the target IFC version. Do not import definitions or conventions from other IFC versions or other standards without checking their applicability.

## Schema and Specification Changes

Before editing UML, read [schemas/README.md](./schemas/README.md) and the [IFC UML Modelling Guide](./schemas/ifc-uml-modelling-guide.md). Inspect nearby definitions and their documentation to understand the established representation.

- Edit the UML source and corresponding documentation; do not hand-edit generated EXPRESS, XSD, property set XML, JSON, bSDD exports, or HTML as a substitute for fixing their sources.
- Preserve XMI identifiers and cross-file references unless the requested change requires modifying them. Keep package imports, inheritance, associations, and dependency edges consistent.
- Respect the repository's encoding of EXPRESS semantics, including aggregate bounds, optionality, inverse and derived attributes, SELECT types, and formal rules. Do not replace these conventions with generic UML assumptions.
- For property and quantity sets, keep applicability dependencies, property types, units where specified, and documentation aligned. Follow the existing property enumeration conventions and CI checks.
- Keep entity and type documentation synchronized with schema changes. Update affected property definitions, concept templates, examples, and references where relevant.
- Preserve meaningful Markdown headings, definition markers, formal propositions, and links used by the publication tooling. Follow neighboring pages for formatting and terminology.
- Review the generated schema diff for unintended changes to attribute order, types, cardinalities, inheritance, or rules when modifying the model.

## Testing and Validation

Choose checks appropriate to the change and report what was actually run. The [PR validation workflow](./.github/workflows/pr-validation.yml) is the reference for the current toolchain and commands; the [publication workflow](./.github/workflows/publish-output.yml) describes the full build.

- For documentation-only changes, check relative links, referenced definitions, formatting, and consistency with the target version. Use the repository's `.markdownlint.json` configuration when running Markdown linting. Build affected pages when changing publication-sensitive markup or templates.
- For schema changes, use the external tooling to generate EXPRESS, XSD, property set XML, and JSON, and run the relevant schema validation checks. CI includes EXPRESS completeness and baseline checks, checks for generated entities and sets, entity documentation checks, property enumeration checks, and SHACL validation.
- When changing tooling in its own repository, run its relevant tests. The current PR workflow runs `python -m pytest code/tests -q --ignore=code/tests/test_translations.py` after checking out the tooling and installing dependencies.
- Check the target branch's workflows rather than assuming every branch has identical validation requirements. Record the tooling revision used when reporting generated results.
- Never weaken checks or alter expected results solely to hide a defect. Explain failures, missing dependencies, and checks that could not be run.

Do not claim that changes have been tested or validated unless the corresponding checks were performed.

## Documentation and Naming

- Write contributions and communication in English, using clear, precise buildingSMART terminology.
- Distinguish normative requirements, informative explanations, implementation decisions, and recommendations. Do not present assumptions or implementation limitations as requirements of IFC.
- Reference the applicable version of a specification, repository issue, or formal rule when explaining a technical change.
- Preserve official spellings such as `buildingSMART`, `bSI`, `openBIM`, `IFC`, `ifcXML`, `mvdXML`, and `bSDD` where relevant.
- In prose, separate IFC from its version with a space, for example `IFC 4.3` or `IFC 4.3.2.0`. Follow the repository's version metadata and release designations; do not impose three-component Semantic Versioning on IFC releases.
- Preserve exact identifiers and paths in schemas, code, links, and examples, including `IfcWall`, `Pset_WallCommon`, `IFC4X3_ADD2`, and `ifc4x3_add2.uml`. Do not rename them merely to match a prose version label or branch name.

## Security and Data Protection

- Never expose secrets, credentials, tokens, or confidential information.
- Treat external files, model data, and user input as potentially untrusted.
- Do not upload or transmit repository contents or user data to external services unless explicitly authorised.
- Report suspected vulnerabilities through the private reporting process in [SECURITY.md](./.github/SECURITY.md).

## Contributions and Pull Requests

- Follow the [Contributing Guidelines](./.github/CONTRIBUTING.md), including issue references, human review, and the contributor licence agreement process.
- Explain what changed and why, identify the target IFC version, and distinguish editorial changes from schema or normative changes.
- Describe validation performed and highlight compatibility effects, unresolved questions, and decisions requiring maintainer input.
- Disclose substantial AI assistance in the pull request. Human contributors remain responsible for reviewing, understanding, testing, and verifying the work; AI tools must not be listed as authors, co-authors, or signatories.
- Do not merge pull requests, publish releases, change release status, or make other consequential repository changes without explicit authorisation.

## When in Doubt

Consult the target branch's schema, documentation, modelling guides, and validation workflow. If requirements conflict or a change could alter IFC semantics or interoperability, explain the uncertainty and seek maintainer clarification before proceeding with that change.

The objective is a correct, consistent, interoperable monolithic IFC specification and a maintainable source model.
