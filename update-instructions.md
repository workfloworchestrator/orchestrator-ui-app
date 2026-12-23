## Updating library version in pnpm-lock.yaml.

The current version of the component library that the example app downloads from NPM is fixed in pnpm-lock.yaml. 
When a new version of the component library is available apps based on this repository needs to be explicitly updated.

When a new version of the component library packages is published to npm, a webhook is called that triggers a workflow that updates the packages and
opens a pull request in this repo. This way they should stay aligned. In some cases the component library needs an accompanying change in this
repository to build correctly. In that case the workflow checks fail and a manual fix is needed.

```bash
pnpm update --no-save @orchestrator-ui/orchestrator-ui-components
```
