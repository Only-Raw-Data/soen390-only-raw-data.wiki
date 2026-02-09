## Detailed Refactoring Actions
The refactoring report focuses on high-impact issues identified by SonarQube, such as high-severity code smells, complexity warnings, and design-level maintainability concerns. Low-severity issues, including minor cleanups and stylistic improvements, were addressed as part of routine maintenance and are not documented individually.

### Sprint 2 Refactorings:

### R1 – Reduce Cognitive Complexity

**Before**
- SonarQube reported high cognitive complexity in `matchBuildingsToPolygons()`
- Cognitive Complexity: 19

**Action Taken**
- Cognitive complexity was reduced by extracting nested conditional and loop logic into a dedicated helper function, simplifying the control flow and improving readability of the main function without altering behavior.

**After**
- Cognitive Complexity: 15
- Code Smell resolved

**Impact**
- Improved readability and maintainability
- No functional behavior changes
---