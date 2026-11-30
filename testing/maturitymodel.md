# Testing

|   | 1. Big Challenges | 2. Baseline | 3. Intermediate | 4. Advanced | 5. Expert |
| - | -------------- | -------- | ------------ | -------- | ------ |
| [Types of tests](guidance.md#types-of-tests) | No tests | Unit tests | Unit/Integration tests | | Unit/Integration/E2E tests |
| Code coverage | Not measure | Coverage is measured | min. 70% without knowledge about exceptions | min. 80% with well known exceptions | 100% |
| [Development methodology](guidance.md#development-methods) | Non exists | | | Tests developed along with code | TDD (unit tests) / BDD/ATDD (integration/E2E tests) |
| [Automation degree](guidance.md#automation) | No automation | Only run for production releases | | Tests are run for merge requests | Tests are run for every commit, which checks the whole functionality |
