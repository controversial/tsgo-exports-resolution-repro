Running `tsgo` inside `packages/my-app` produces an error:

```
test.ts:1:26 - error TS2497: This module can only be referenced with ECMAScript imports/exports by turning on the 'allowSyntheticDefaultImports' flag and referencing its default export.

1 import { myExport } from '@pkg/my-package';
                           ~~~~~~~~~~~~~~~~~


Found 1 error in test.ts:1
```


Running `tsc` produces no errors.

Additionally, changing the _order_ of the `exports` conditions in `packages/my-package/package.json`
so that the `require` condition comes after the `import` and `default` conditions causes the issue
to disappear as well.
