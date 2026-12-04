# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/); releases are named by the date they reached production,
and each entry says why the change was made.

## [Unreleased]

## [2019-03-05]

### Added

- A Monday-to-Friday week view with an edit panel for an event's title, day, start and end time and location, built as a React and Redux pair-programming exercise (a4565af)
- Creating an event dispatches an `ADD_EVENT` action to a single Redux store that keeps events grouped by weekday (a4565af)
- An Express server that bundles the client with webpack and lists events from MongoDB at `GET /api/event`, with stubs for creating, updating and deleting them (a4565af)
