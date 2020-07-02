<!-- markdownlint-disable MD041 -->
Before the project started I had a pretty good idea of what technologies I was going to use, and the reasons why. I had to tweak some of these as I progressed.

## Package Management

### NPM

This may seem arbitrary, but in configuring this project from the ground up, I've learned a tremendous amount in terms of how dependency/package management works. The choice between Yarn and NPM was irrelevant really. Maybe I would have preferred to use yarn, but honestly, it didn't really matter, and we use NPM at work.

## Front-End

### React

A large reason for using React was because our team at Administrate use it and if I'm going to make the switch to becoming an Engineer, I need to know enough React to be dangerous.
I tried to avoid using the Create-React-App at first, then deciding that I would use it, but only for installing the initial dependencies. After reading the article [Don’t eject your Create React App](https://medium.com/curated-by-versett/dont-eject-your-create-react-app-b123c5247741) I succumbed and allowed CRA to influence a lot of my decision making.

## Back-End

### GraphQL

Similarly to React, the reason for using GraphQL is primarily because the team at Administrate uses it. I'd taken a Udemy course [Full-Stack React, Python, and GraphQL](https://www.udemy.com/course/full-stack-react-python-and-graphql/) shortly after my furlough started and felt like that short course had already provided me with a lot of the context that I was lacking around why GraphQL is so beneficial. It may turn out that using GraphQL in a small Sudoku project is overkill and may need to be shoe-horned in, but I feel like learning-by-doing, in this case, is going to be hugely beneficial.

### Apollo

The GraphQL course I took at the beginning of furlough used the Apollo Client and made some solid justifications for it. The course may have been slightly dated (given how quickly the whole industry moves), but I feel comfortable with the decision to use Apollo, and I believe it's also used by the teams at work. At this point, I'm happy to make things as easy as possible where I can; see "why I stopped trying to use Typescript".

### MongoDB

Very little thought went into choosing the database. The GraphQL with React course I took used MongoDB which means I have an account with them and I'm slightly familiar with it as a technology.

## Testing

### Unit Testing

#### Jest

Lacking any experience whatsoever with React, I certainly had no experience writing unit tests for it. Before eventually being charmed into using Create-React-App, I was swayed into choosing Jest as my test framework of choice, and this article had much to do with that choice: [React Testing – Jest or Mocha?](https://spin.atomicobject.com/2017/05/02/react-testing-jest-vs-mocha/)

So it was with great pleasure that I discovered that CRA used Jest anyway and that my decision had been validated.

### End-to-End Testing

#### Cypress

Seeing as how I need to become an expert in Cypress before I get back to work after furlough, this was a no-brainer. We're currently using Cypress but we can certainly be using better, and I'm determined to use it effectively throughout this project.

## Design

### Component Design

#### Storybook

The Create-React-App documentation has a small section on how to develop components in isolation: [Developing Components in Isolation](https://create-react-app.dev/docs/developing-components-in-isolation) and it offers two main choices; Storybook or Styleguidist. This was one of the rare times where there's a technology that we use at work and I've opted to choose the other. My understanding is that Styleguidist is primarily used as a documentation tool, and does it very well. However, Storybook appears to be geared more towards developing and testing components in isolation, as well as providing good grounds for component-level documentation.

Given that I am still a QA Engineer, anything that offers me a chance to delve deeper into testing at a technical level is a bonus.

## Honourable Mentions

### Typescript

I wanted to use Typescript, I really did. We're going to be using it a lot at work and it made sense to make the most of this time to understand it a little better. It just made **everything** harder. Configuring Storybook was harder, configuring ESLint was harder, configuring Jest or writing the simplest code was harder.

Until I have a better understanding of the technologies listed above, I'm not going to even think about putting Typescript hurdles in my way. It felt like I spent weeks trying to get the project configured with Typescript without writing a single line of my own code.
