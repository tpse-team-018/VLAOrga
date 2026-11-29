## Summary of Changes
<!-- Briefly describe what was changed and why. -->

Jira Ticket: VLA-XX

## Type of Change
- [ ] Bug fix (non-breaking change that fixes an issue)
- [ ] New feature (non-breaking change that adds functionality)
- [ ] Refactoring / Code cleanup
- [ ] Infrastructure / Docker / CI configuration
- [ ] Documentation update

## How to Test & Screenshots
<!-- Steps to verify the changes locally. Attach screenshots for UI changes. -->
1. 
2. 

---

## Author Self-Check (Before Requesting Review)

### Implementation & Integration
- [ ] All acceptance criteria from the linked Jira ticket (VLA-XX) are met.
- [ ] Existing core workflows (login, calendar view, Linus DB read access) still work without regressions.
- [ ] API endpoints, DTOs, and enumerations between VLA-Frontend (React) and VLA-Backend (Spring Boot) are synchronized.
- [ ] Backend (Gradle), Frontend (Vite), and Docker Compose build and start without errors; automated tests and Checkstyle pass.
- [ ] README.md, docs/, or API documentation has been updated where necessary.

### Security, Data Privacy & AI Verification
- [ ] No secrets, passwords, .env files, or real Linus database dumps (containing personal data) are included in the commit.
- [ ] User inputs are validated and sanitized to prevent XSS, SQL injection, or unauthorized access.
- [ ] Any AI-generated code was manually reviewed, understood, and tested for correctness and data minimization.

---

## Reviewer Checklist (Before Merging into main)
- [ ] Code is readable, modular (SOLID), avoids duplication, and contains no leftover debug code.
- [ ] Edge cases and invalid inputs are handled properly with clear error messages.
- [ ] UI changes are intuitive, accessible, and usable on desktop, mobile, and the VLA lecture hall touchscreen.
