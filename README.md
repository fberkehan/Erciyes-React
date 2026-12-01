# Erciyes React Exercises

A collection of small React exercises: state handling, DOM-style interactions, lists, routing and REST calls.

## Overview
A Create React App project where each route is a separate exercise component. Product pages use the public Northwind demo API, and the users page uses JSONPlaceholder.

## Features
- Home page and a suppliers/products table backed by a local data file, with a detail page per item
- Critical-stock, cheap and expensive product filters
- Products page that loads, lists and deletes items through the Northwind demo API (`axios`), with a product detail page
- Users page that loads users from JSONPlaceholder and shows a selected post
- Small state exercises: growing div on button click, number manipulation, random div color, number list with add/remove

## Tech stack
React 18, React Router 6, axios, Create React App (react-scripts 5).

## Getting started
```bash
npm install
npm start
```
Then open http://localhost:3000. Other scripts: `npm run build`, `npm test`.

## Project structure
- `src/App.js` - routes
- `src/components/` - one component per exercise
- `src/data/suppliers.js` - local sample data

## Notes
This is an early project from 2023 kept for reference. It depends on third-party demo APIs that may change or go offline.
