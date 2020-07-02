<!-- markdownlint-disable MD041 -->
In order to design, build, and document React components in isolation, I chose Storybook as my tool of choice.

It comes with a number of add-ons which prove to be invaluable, even early on, and, though it took a while to get to grips with configuring the documentation, it's now become very intuitive.

Chroma Software, the developers of Storybook, made another tool, [Chromatic](https://github.com/clm-whyte/sudoku/wiki/Chromatic), which has been tremendously helpful in tracing unintended visual changes.

## Addons

### Accessibility

 The **a11y** addon will alert the Storybook user to any accessibility violations that it can detect. While this approach isn't full-proof in eliminating any and all violations, it does provide a quick and, more importantly, **early** alert system for accessibility violations.

### Actions

The **Actions** addon allows us an insight into the events that the component utilises.

### Docs

The **Docs** addon was quite frankly a complete nightmare to configure. I had a huge amount of trouble trying to get the MDX format to work correctly, and was eventually able to settle on using the CSF story format with separate MDX documentation which can then make use of embedded CSF stories.

### Knobs

**Knobs** are awesome! Knobs allow us to adjust the props assigned to a component in realtime so that we can see exactly what will to a component under different conditions and in different circumstances.

### Links

I haven't made much use of **Links** yet, though the ability to link from one component to another may be useful for prototyping or demoing in the future.

### Storyshots

I had mixed feelings about **Storyshots** with Jest. I'm not sure if I'll really make the most of it, or if updating broken snapshots will just be an annoyance over time. The idea is that the DOM is compared from one test run to the next, alerting the developer to any changes, though I imagine, more often than not, I'll end up just updating to the latest snapshot regardless. I also feel like [Chromatic](https://github.com/clm-whyte/sudoku/wiki/Chromatic) will do a better job of this anyway.

### Storysource

Having access to the source code of the story, inside the Storybook canvas seems like a nice idea, though in practice, I'm not sure how much I'll use **Storysource** in the long term.
