[**Preview available here**](https://github.com/CampusReachEight/CampusReach_team_08/wiki/PR-Template-(Preview))

```markdown
# ✨ Summary

Provide a concise yet complete summary of the feature implemented in this PR.  
Explain **what** was added or changed, **why** it was necessary, and **what issue or user story** it addresses (e.g., “Addresses #123”).

---

# 📦 What's Included

### Core Implementation
- Briefly describe the **main functionality** implemented.
- List **key components, classes, or modules** introduced or modified.
- Mention any **temporary data, placeholders, or mock setups** if applicable.

### State Management / Logic Improvements
- Describe any **state management or architecture-level enhancements** (e.g., migration from LiveData to StateFlow, refactoring ViewModels, introducing new reducers, etc.).
- Mention removed or deprecated structures, events, or classes.

### Code Quality Enhancements
- Summarize refactors or cleanups (e.g., removed unused code, introduced constants, improved readability or organization).
- Note adherence to conventions, patterns, or best practices.

---

# 🧪 Testing Implementation

### Test Infrastructure
- List the **test tags, identifiers, or utilities** added for testability.
- Specify **test coverage areas** (UI states, branches, components, etc.).
- Mention achieved **coverage level** or scope (e.g., “High branch coverage across loading, success, and error states”).

### State / Logic Testing
- Describe tests covering **different UI or data states**.
- Highlight **edge cases** and **expected behavior validations**.

---

# 📸 Screenshots / Visuals

Include screenshots, screen recordings, or animations (if applicable):

> **Example:**  
> Current feature implementation:  
> ![Feature Screenshot](url_or_placeholder)

---

# 🚀 What's Not Included (Future PRs)

Clearly outline **follow-up work** or **out-of-scope items** to prevent confusion about what this PR delivers.  
Examples:
- Final design alignment (e.g., Figma-based styling)
- API integration / real data connection
- Navigation setup
- Additional animations or interactions

---

# 🔧 Technical Improvements

| Area | Improvement | Benefit |
|------|--------------|----------|
| State Management | e.g., Migrated from LiveData to StateFlow | Improved Compose integration |
| Testing | e.g., Added precise test tags and full coverage | Increased reliability |
| Code Quality | e.g., Introduced constants, cleaned structure | Better maintainability |
| Architecture | e.g., Decoupled UI and business logic | Easier future feature extensions |

*(Modify or add rows as necessary.)*

---

# 📝 Notes

Summarize key insights, design considerations, or trade-offs made during implementation.  
Optionally, mention **dependencies**, **related tickets**, or **potential risks**.

> **Example:**  
> This PR establishes a solid foundation for future enhancements by introducing modern state management and strong test coverage.  
> Upcoming PRs will refine UI styling, add navigation, and connect real data sources.

---

**Checklist**
- [ ] Feature implementation complete  
- [ ] Unit/UI tests added and passing  
- [ ] Code reviewed for maintainability and readability  
- [ ] Documentation / comments updated  

---

**Type:** `feature/*`  
**Scope:** Describe the functional area (e.g., Profile, Settings, Dashboard)  
**Issue Reference:** `#<issue_number>`

> [!NOTE]
> _This PR description as well as code introduced by this PR was made with the help of LLMs_