Hi,

This is a page with a list the activities I was working when I left NIWA on 2021/10/22. (N.B. “left NIWA”, I will definitely still bother you guys in the Cylc project, but via Open Source contributions.)

This page is being updated from the day it was first created (2021 10 05) until my last day.

## Vue 3

I kept track of Vue 3 since it was first announced (when they threatened to drop the HTML-style templates). From what I gathered so far, we should be able to keep our single-page-components (i.e. a `.vue` file with `<template>`, `<script>`, `<style>`). There are, however, some changes that we will need to make regarding things like `v-model` and other code that is deprecated or that is not supported now.

I kept updating the issue with notes for things that we need to take care when updating, as well as references like blog posts and reddit threads from people that moved from Vue 2 to Vue 3: https://github.com/cylc/cylc-ui/issues/411

At the time of writing, the main blocker for Cylc UI to be upgraded to Vue 3 is Vuetify. They initially planned to release the new version supporting Vue 3 much earlier, then kept pushing it for later as the work changed (either due to Vue 3 changes and bugs, or due to normal work increase to upgrade Vuetify). The last change was from November 2021 to Q1 2022. One possibility would be to drop Vuetify, but we would either have to use another supported UI framework like Bootstrap or Tailwind, or write our own UI styles and components.

## Vuepress

## GScan

## Tree

## Table

## Notes to the next UI developers


