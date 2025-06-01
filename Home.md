# Welcome to the front wiki!

This is an API that is working in pair with the [Back](https://github.com/Melomania-be/back) api.
This is a SvelteKit app, as such if any problem arise you are highly encouraged to look at their [documentation](https://kit.svelte.dev/docs/introduction).

## Introduction

This app is the interface of the application. 
Svelte is using your file hierarchy to create the routes. So to understand correctly how everything works you need to understand the different file types : 

### File types

1. +pages.svelte
This is the core of your page, your HTML, CSS and JavaScript code will be in this page.
2. +pages.ts
This page is useful for loading data and is client side.
3. +page.server.ts
This page is similar to the last one but this one runs on the server. 
4. +server.ts
This page works like an API. You can call this route from your code. We use these as a link to the API.
5. Component.svelte
Here is how you create components you can then use the component in your HTML after importing it in your JavaScript.
6. +layout.svelte
Create a layout for the pages in the sub-folders to use

### Routing

As said previously the routes are defined by the files hierarchy.
Here is an example : 

```
src
├── lib
│   ├── components
│   │   └── Piece.svelte                                       # A svelte component to display a piece
│   └── types
│       └── piece.ts                                           # A simple type of the piece object
├── routes
│   ├── api
│   │   └── pieces
│   │       └── +server.ts                                     # Svelte API route : /api/pieces
│   └── library
│       └── pieces
│           ├── +page.svelte                                   # Piece main page : /library/pieces
│           ├── +page.server.ts                                # Called when /library/pieces is reached, but is server side
│           └── +page.ts                                       # Called when /library/pieces is reached, but is client side
└── ...
```

### Routing

## Workflows

[Workflow page](https://github.com/Melomania-be/front/wiki/Workflows)

## Digging deeper

1. [Routing](https://kit.svelte.dev/docs/routing)
2. [Environment](https://kit.svelte.dev/docs/adapter-vercel#environment-variables)
3. [Loading Date](https://kit.svelte.dev/docs/load)

## Technologies used
1. SveltKit : [SveltKit](https://kit.svelte.dev/docs/introduction).
2. CSS framework : [Tailwind](https://tailwindcss.com/docs/installation)
3. Components : [flowbite-svelte](https://flowbite-svelte.com/docs/pages/introduction)
4. Icons : [Iconify](https://iconify.design/docs/)

## Contact

The project was thought and designed by [melian-e](https://github.com/melian-e) if you have any question, contact him.