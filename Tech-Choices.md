Before the project started I had a pretty good idea of what technologies I was going to use, and the reasons why. I had to tweak some of these as I progressed.

## Front-End
**React**

A large reason for using React was because our team at Administrate use it and if I'm going to make the switch to becoming an Engineer, I need to know enough React to be dangerous.
I tried to avoid using the Create-React-App at first, then deciding that I would use it, but only for installing the initial dependencies. After reading the article [Don’t eject your Create React App](https://medium.com/curated-by-versett/dont-eject-your-create-react-app-b123c5247741) I succumbed and allowed CRA to influence a lot of my decision making.
## Back-End
**GraphQL**

Similarly to React, the reason for using GraphQL is primarily because the team at Administrate uses it. I'd taken a Udemy course [Full-Stack React, Python, and GraphQL](https://www.udemy.com/course/full-stack-react-python-and-graphql/) shortly after my furlough started and felt like that short course had already provided me with a lot of the context that I was lacking around why GraphQL is so beneficial. It may turn out that using GraphQL in a small Sudoku project is overkill and may need to be shoe-horned in, but I feel like learning-by-doing, in this case, is going to be hugely beneficial.

**Apollo**

The GraphQL course I took at the beginning of furlough used the Apollo Client and made some solid justifications for it. The course may have been slightly dated (given how quickly the whole industry moves), but I feel comfortable with the decision to use Apollo, and I believe it's also used by the teams at work. At this point, I'm happy to make things as easy as possible where I can; see "why I stopped trying to use Typescript".
## Testing
### Unit Testing
**Jest**

Lacking any experience whatsoever with React, I certainly had no experience writing unit tests for it. Before eventually being charmed into using Create-React-App, I was swayed into choosing Jest as my test framework of choice, and this article had much to do with that choice: [React Testing – Jest or Mocha?](https://spin.atomicobject.com/2017/05/02/react-testing-jest-vs-mocha/)

So it was with great pleasure that I discovered that CRA used Jest anyway and that my decision had been validated.
### End-to-End Testing
**Cypress**

