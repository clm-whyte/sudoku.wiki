<!-- markdownlint-disable MD041 -->
The  Create React App is configured toward unit testing with Jest straight out of the box, which is great, it stopped me from having to make another decision...sort of.

When I first started playing around with the React project, installing things manually, ejecting the app etc. I started off by choosing my test framework. After eventually boiling the decision down to Jest vs. Mocha, this article eventually swayed me to choose Jest [React Testing – Jest or Mocha?](https://spin.atomicobject.com/2017/05/02/react-testing-jest-vs-mocha/). This was good, I learned something new, and my final decision was validated by people much smarter than I, go me!

### Unit Testing

I ran into some trouble when it came to testing the React components. The Create React App documentation encourages the use of either [Shallow Rendering with Enzyme](https://create-react-app.dev/docs/running-tests#option-1-shallow-rendering) or [React Testing Library](https://create-react-app.dev/docs/running-tests/#option-2-react-testing-library). I started off by trying to write some initial unit tests with React Testing Library, however I just couldn't get to grips with it. I found it far easier to test my components by using Enzyme. It would likely benefit me to refactor these Enzyme tests considering we use React Testing Library at my current job.

### Test Coverage

I'm well aware of the baggage that relying on test-coverage comes with. You could have a 100% of your code covered by essentially useless test, but hey, 100% right!?

I'd still like to ensure that I've got decent test coverage, whatever that means.  
The issue I encountered was with Storybook Snapshots. Using snapshots meant that I'd have 100% test coverage without having run any other unit tests whatsoever.

There also seems to be an issue with the React Scripts coverage configuration.  
Using the recommended `npm test -- --coverage` command would always yield 0 for all files and tests. It appears to be a bug with the `--watchAll` option.

React Scripts also has some limitations regarding the options available in the Jest config.

``` json
"jest": {
    "collectCoverageFrom": [
        "src/**/*.{js,jsx}",
        "!<rootDir>/node_modules/",
        "!src/serviceWorker.js",
        "!src/index.js"
    ],
    "coveragePathIgnorePatterns": [
        "src/storybook.test.js",
        "src/components/.*/*.stories.js"
    ]
}
```

I was able to successfully filter the coverage patters in the config
The `--testPathIgnorePatterns` cannot be configured in the config, and must be passed as an argument in the command.

``` json
"scripts": {
    "coverage": "npm test -- --coverage --watchAll=false --testPathIgnorePatterns=src/storybook.test.js"
}
```
