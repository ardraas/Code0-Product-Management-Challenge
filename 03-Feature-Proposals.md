# Three Feature Proposals

## Proposal 1: Guided Graph Investigation *(Selected for Full PRD)*
- **Problem Statement:** Developers struggle to isolate relevant relationships in large, dense code graphs.
- **Target Users:** Developers onboarding to unfamiliar repositories and debugging complex applications.
- **Proposed Solution:** A focused graph exploration mode displaying a selected node and its immediate incoming/outgoing relationships.
- **User Workflow:** Select a graph node → Enter Focus Investigation → Inspect connected nodes → Expand relationships individually → Open source evidence → Return to original graph.
- **Expected Benefits:** Reduced navigation effort, improved code understanding, and easier dependency verification.
- **Technical Considerations:** Graph metadata, relationship direction, node expansion, source indexing, state restoration, and accessibility.

## Proposal 2: Source Evidence Navigation in Chat
- **Problem Statement:** Developers receive AI-generated explanations but must manually navigate files to verify them.
- **Target Users:** Developers using AI-assisted code exploration on unfamiliar repositories.
- **Proposed Solution:** Interactive source references in Chat responses that jump directly to the exact file, line, and symbol.
- **User Workflow:** Ask a question → Receive explanation → Click source reference → Open code location → Verify implementation.
- **Expected Benefits:** Faster verification, reduced context switching, and higher trust in AI explanations.
- **Technical Considerations:** Source indexing, symbol resolution, line references, and handling unavailable/outdated references.

## Proposal 3: Dependency Ownership and Version Labels
- **Problem Statement:** Developers struggle to distinguish internal repository code from functionality delegated to external packages.
- **Target Users:** Developers maintaining multi-dependency applications or exploring unfamiliar frameworks.
- **Proposed Solution:** Display dependency ownership and resolved package versions alongside graph relationships and code explanations.
- **User Workflow:** Explore a function → Identify external dependency → Inspect ownership → View version info → Navigate to dependency source/docs.
- **Expected Benefits:** Clearer package boundaries, easier debugging, and less confusion over implementation ownership.
- **Technical Considerations:** Package manifests (`package.json`), lockfiles, dependency resolution, and version metadata availability.
