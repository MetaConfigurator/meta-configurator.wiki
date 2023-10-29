This page presents a few guidelines that the code of MetaConfigurator should follow.
The initial implementation does not follow all of those, so future refactorings should address any discrepancies.

1. Readability - The code should be easy to understand
2. Tested - A test should be added for any components or functionality
3. No complex logic in components - Complex logic should be put in external ts files. Consider using composables
4. Prefer computed properties over getter functions in components - improved performance
5. Avoid watches, especially deep watches - try using computed properties instead
6. Component props should be minimal - only use the props that are required