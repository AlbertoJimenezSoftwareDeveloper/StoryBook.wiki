# Welcome to my storyBook journey

# What is storybook?

StoryBook is a tool that helpus visualise, interact with and document components
basically you need to follow the below steps to   build components for storybook in react
in other words you are doing component Component-driven development with React & DOM testing 

* 1.- Build one component at time 
*   Build each component in isolation and define its relevant states
* 2.- Combine Components 
* Compose small components together 
* 3.- Assemble pages and mock data

# What problem is resolved using storybook ?

often shared libraries are shared across. and entire state across multiple front end applications

Modern front ends are built with components, not pages!  
I did my hands on on StoryBook following the oficial tutorial for react 
you can review my step by step in this repository in the code section you will see all
my commit changes


I deployed my storybook  using chromatic , so you can review my living storybook in the link 
 
I conected this repo to chromatic to be able to deploy my storybook

**https://698d7aeef2beb530a8385cfc-tcdtrzxkyw.chromatic.com/?path=/story/task--default**

# What I learned for this Demo-tutorial?

create a single component and its stories file

There are two basic levels of organization in Storybook: the component and its child stories. Think of each story as a permutation of a component. You can have as many stories per component as you need.

This example uses Redux Toolkit, Redux store (in src/lib/store.ts) to connect to a remote API and handle the various states for our application : (i.e., error, succeeded):

In Storybook, decorators are a powerful way to wrap your stories with extra logic, markup, or context providers.

excludeStories is a Storybook configuration field that prevents our mocked state to be treated as a story.

Storybook's play . A play function includes small snippets of code that run after the story renders. It uses framework-agnostic DOM APIs, meaning we can write stories with the play function to interact with the UI and simulate human behavior, regardless of the frontend framework. We'll use them to verify that the UI behaves as expected when we update our tasks.

use Mock Service Worker is an API mocking library. It relies on service workers to capture network requests and provides mocked data in responses.

We started from the bottom with Task, then progressed to TaskList, and now we’re here with a whole screen UI. Our InboxScreen accommodates connected components and includes accompanying stories.

To deploy Storybook, we first need to export it as a static web app. This functionality is already built-in to Storybook and pre-configured.

Running yarn build-storybook will output a static Storybook in the storybook-static directory, which can then be deployed to any static site hosting service.


