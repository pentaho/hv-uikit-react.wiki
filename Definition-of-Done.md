_(markdown ready to be copied-pasted into issue's description)_

```markdown
- [ ] Code fulfils all the Acceptance Criteria
  - [ ] DS pattern is fully implemented
  - [ ] Accessibility level AA & section 508 is accomplishable if properly used
  - [ ] Component is themeable
  - [ ] All text is localizable

- [ ] Tests
  - [ ] (jest) Unit tests cover all the new functionality
    - [ ] Package (core, lab, etc.) overall coverage doesn't fall
  - [ ] (jest) Accessibility tests cover all possible component states
  - [ ] (robot) Automated tests cover all the Acceptance Criteria
  - [ ] (robot) Accessibility tests covers all keyboard navigation
  - [ ] (robot) Accessibility AA & section 508 smoke tests

- [ ] Documentation
  - [ ] Storybook story covers the DS pattern features and examples

- [ ] Works in all supported browsers (manual testing)
  - [ ] IE 11
  - [ ] Edge
  - [ ] Chrome
  - [ ] Safari
  - [ ] Firefox

- [ ] Went through peer code review and all comments are either dismissed or resolved

- [ ] Went through UX review and all issues are either fixed or opened a bug

- [ ] Pull Request is approved by at least one colleague and there are no pending change requests

- [ ] CI build has no failing tests
  - [ ] Passes linting checks
  - [ ] (jest) Passes unit tests and accessibility tests
  - [ ] (robot) Passes automated browser tests -- _Currently not triggered on PRs_
  - [ ] (robot) Passes automated accessibility smoke tests (AA & section 508) -- _Currently not triggered on PRs_

- [ ] Signed-off by the PO
```
