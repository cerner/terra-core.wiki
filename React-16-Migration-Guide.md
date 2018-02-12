Terra has been uplifted to be compatible with React 16. Major versions of all the packages inside terra-core have been released to indicate this change. While most of the changes from 15 to 16 are passive, there were a few areas to take note of while we were working on the uplift.

- React 16 removes [data-reactroot] from the React Element
- Enzyme with react-16 does not work with rendering portals. Given our test coverage with nightwatch and wdio covered these cases, I opted just to remove the render tests.
- The new datepicker opts to use popper instead of tether for it's implementation.
- The focusable attribute on SVG nodes takes a string as opposed to a boolean for it's value.
- For our portal usage, we can use the new api as opposed to the legacy one, as indicated by the new imports.
- React 16 requires requestAnimationFrame, meaning we need to add the raf polyfill to work with legacy IE browsers.
- HTML Attributes are more strict. If you had a boolean and it expects a string, it won't convert it
- More changes React 16 caused can be found [here](https://reactjs.org/blog/2017/09/26/react-v16.0.html).

To uplift your Terra code, the following steps should be implemented:

Application Code:
- Update all of your terra-core packages to the latest released major versions.
- Uplift any react or react-dom dependencies in any of your package.json files to `react: "^16.2.0", react-dom: "^16.2.0"`
- If using terra-icon, change the focusable prop on any icons to a string (`<Icon focusable="true" />`).
- If you are using react-portal, ensure you are using the latest api instead of the legacy one. For most cases, that will mean switching `import Portal from 'react-portal'` to `import { Portal } from 'react-portal'`.

Jest Tests:
- In React 16, the context of a React component is no longer automatically populated when using shallow or mount. If you need to test the context, either declare a context in the second argument of the shallow or mount method, or switch to the render method.
- For the react 16 enzyme adapter, the render method throws heap memory exceptions if you are running render on a component that uses a portal. For our case, we relied on our nightwatch and wdio tests to test the scenarios where we had to test a fully rendered component with a portal.

WDIO Tests:
- Uplift your terra-toolkit dependency to >= 2.7.0.
- In React 16, [data-reactroot] was removed from the react components. We used this selector previously to take a screenshot of a WDIO test. To account for this change, implement the following:
  - Create a base test wrapper with an id like in this [commit](https://github.com/cerner/terra-core/commit/01273b86603131327edd6110f185d8abf1c11aa7#diff-01cf87b90cd7df35ea9fbaa6355a7b21R8).
  - Add a terra.selector value to the wdio.conf.js file like in this [commit](https://github.com/cerner/terra-core/commit/01273b86603131327edd6110f185d8abf1c11aa7#diff-c2b12f3e29d36b46344876dbf97bd0f8R43).
  - This will solve most of the tests, but there maybe tests where you need to change the value of the selector. Examples of doing this can be found [here](https://github.com/cerner/terra-core/commit/01273b86603131327edd6110f185d8abf1c11aa7#diff-ff49e97b579c7955c142e751c790bc9aR7) and [here](https://github.com/cerner/terra-core/commit/01273b86603131327edd6110f185d8abf1c11aa7#diff-3b88050b13b49bd7c8f95b5f50300b7eR10).
  - For some tests, you may need to add an additional wrapper with styles like in this [one] (https://github.com/cerner/terra-core/commit/01273b86603131327edd6110f185d8abf1c11aa7#diff-f877e2b28baee58facc111027bf9c168R5)
  - We can't predict all the possible issues that occur, so further work could potentially need to be done to ensure your snapshot tests are accurate.