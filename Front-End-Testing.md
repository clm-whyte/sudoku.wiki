<!-- markdownlint-disable MD041 -->
Undeniably, the most important thing I can focus on during this time in furlough is front-end testing with Cypress, it's going to be my major focus when I get back to work.  
I want to run into as many problems as I can, so that I can learn to overcome them.

### Dashboard

I was able to configure the [Cypress Dashboard](https://dashboard.cypress.io/projects/22ku9k/) for this project, and it's set up with GitHub Actions to run the front-end tests on `git push`.

### Accessibility

I will be making steady and consistent use of the `cy.checkA11y()` command, anything I can do to ensure accessibility and improve my working knowledge of it, the better.

### Security

As of yet, I've found no suitable security extensions for Cypress, but I've not looked particularly hard yet.

### Selectors

There's been some contention in how best to write front-end tests, specifically for selectors.  
The [Cypress Best Practices](https://docs.cypress.io/guides/references/best-practices.html#How-It-Works) article heavily encourages the use of `data-*` attributes for front-end components.  
On the other hand, [Testing Library](https://testing-library.com/docs/guide-which-query) encourages the use of `cy.contains()` as a method of content location based on what the use actually sees.

I've opted to follow the Cypress Best Practices, though I may use a mixture of both, as a means of practice.
