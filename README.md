# Vue.js Course Practice

This repository tracks my progress through Maximilian Schwarzmüller’s Vue.js course. It contains code-along examples, my assignment solutions, and the Monster Slayer course project. [View the course on Udemy](https://www.udemy.com/course/vuejs-2-the-complete-guide/)

**Course in progress.** In Module 9, I added an error dialog for empty goal input, rendered it with Vue’s `<Teleport>`, and organized shared UI and layout components into separate folders.

## What I Learned by Module

### 1. Getting Started

I built a goal list first with plain JavaScript and then with Vue. In the Vue version, adding a goal to an array updates the list on screen, and clearing the bound value clears the input.

### 2. Vue Basics and DOM Interaction

I used bindings to connect app data to text, links, form inputs, and CSS classes. A full-name field and a counter helped me see when to use a computed property for a value derived from other fields and when to use a watcher to trigger an action, like a delayed reset.

### 3. Rendering Conditional Content and Lists

I used `v-if` to show a message when a goal list was empty and `v-for` with a key to identify each entry as goals were removed. In the task-list assignment, `v-show` let me hide the list while keeping the entries in place.

### 4. Course Project — Monster Slayer

I combined the earlier lessons into a turn-based game. An attack changes the health values, the health bars reflect those values, and watchers decide when the battle ends. The battle log records what happened on each turn.

### 5. Vue Behind the Scenes

I used a small JavaScript `Proxy` to see how setting one property can trigger another change. I also mounted two Vue apps on one page, read an input through a template ref, and logged lifecycle hooks to see when Vue mounted and updated the view.

### 6. Introducing Components

I moved a friend’s contact details and their show/hide button into a `friend-contact` component. Keeping the visibility flag inside the component lets each instance control its own details.

### 7. Project Setup and Single-File Components

I used `create-vue` and Vite for the course’s Vue CLI workflow module. In the friends app, I moved the contact card into its own `.vue` file and imported it from `main.js`. The development server lets me edit the component and see the result in the browser.

### 8. Component Communication

I kept the friends list in the parent component, passed contact details down as props, and used custom events for actions such as adding a friend or marking one as a favorite. In the knowledge-base exercise, I used `provide` and `inject` so nested components could access topics and select one directly.

### 9. Advanced Components

I registered shared components globally and view-specific components locally. I built a card with scoped styles and slots for its header and body, then used a scoped slot to expose each goal to its parent template. In the goals exercise, `<component :is="selectedComponent">` picks the active view and `<KeepAlive>` preserves the Manage Goals input between visits.

In Manage Goals, I read the input through a template ref when the user clicks **Set Goal**. An empty value opens an `ErrorAlert` dialog. `<Teleport to="body">` renders the dialog under the page body while Manage Goals still controls when it opens and closes. I also grouped `BaseBadge` and `BaseCard` in `components/UI/` and moved `TheHeader` into `components/layout/`.

## What I’ve Practiced So Far

| Folder | Topics | What I Learned |
| --- | --- | --- |
| `gs-01-starting-project` | Vue app setup and reactive lists | I connected a text input to app data with `v-model` and used `v-for` to display each goal I added. |
| `basics-01-starting-code` | Interpolation and attribute binding | I displayed a course goal with `{{ }}` and used `v-bind:href` to set a link’s destination from app data. |
| `basics-assignment-1-problem` | Data binding | I displayed a calculated age, bound an image URL to `src`, and filled an input with a name from app data. |
| `basics-03-events-starting-code` | Events, two-way binding, computed properties, and watchers | I computed a full name from two inputs and used a watcher to reset a counter after it passed 50. |
| `basics-assignment-2-problem` | Keyboard and click events | I handled a button click and used `@keyup.enter` to confirm a typed value when the user pressed Enter. |
| `basics-assignment-3-problem` | Computed properties and watchers | I computed a message based on how the counter compared with the target of 37, then watched that result to schedule a reset. |
| `basics-10-styling-starting-setup` | Dynamic CSS classes | I toggled a box’s `active` class when it was clicked and practiced both object and array syntax for class bindings. |
| `basics-assignment-4-problem` | Class and style bindings | I used text inputs to choose a CSS class and set a background color, and a button to toggle a paragraph’s visibility. |
| `lists-cond-01-starting-setup` | Conditional rendering and keyed lists | I showed a message when the goal list was empty, rendered goals with `v-for`, and removed a goal when it was clicked. |
| `lists-cond-assignment-problem` | Task lists and `v-show` | I hid and showed a task list while keeping its items and used a computed property to switch the button label between “Show List” and “Hide List.” |
| `prj-monster-01-starting-setup` | Monster Slayer course project | I used computed properties to size health bars, watchers to detect the end of a battle, and a list to show each attack and heal. |
| `behind-scenes-01-starting-setup` | Lifecycle hooks, template refs, app instances, and JavaScript proxies | I traced lifecycle hooks in the console, read an input through `$refs`, mounted two apps on one page, and used a `Proxy` to explore how property changes can trigger updates. |
| `cmp-intro-01-starting-setup` | Component registration and local state | I registered a `friend-contact` component that manages its own toggle for showing a phone number and email address. |
| `vue-first-app` | Vite, single-file components, props, and custom events | I split the friends app into a contact card and a form. Both emit events so the parent can add, favorite, and delete contacts. |
| `cmp-communication-assignment-problem` | Communication between sibling components | I had the form emit a name and age to their shared parent, which passed the updated values to the profile component as props. |
| `cmp-communication-08-a-potential-problem-starting-setup` | Dependency injection with `provide` and `inject` | I provided a topic list and a selection method from the root so a nested topic card could change which explanation was displayed. |
| `cmp-adv-01-starting-setup` | Component registration and organization, scoped styles, slots, dynamic components, and Teleport | I reused a card through slots, preserved input between goal views, and used a slot to give the teleported error dialog its message and dismiss button. |

## Running the Examples

### Browser exercises

Clone or download the repository, then open the exercise’s `index.html` in a browser. Try `gs-01-starting-project/index.html` for the first goal list or `prj-monster-01-starting-setup/index.html` for Monster Slayer. These examples load Vue 3 from a CDN and need an internet connection.

### Vite projects

Each folder with a `package.json` is a standalone Vite project. Use Node.js 22.18 or later within 22.x, or Node.js 24.12 or later. Run these commands from the repository root to try the latest exercise.

```sh
cd cmp-adv-01-starting-setup
npm ci
npm run dev
```

Open the local URL printed by Vite. To run a different Vite exercise, use its folder in the `cd` command.

To try the Module 9 dialog, select **Manage Goals**, leave the input empty, and click **Set Goal**. Click **Okay** to dismiss the alert.
