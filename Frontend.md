All the frontend in placed in the `/frontend` folder. Most of the useful code is placed in the [`/frontend/src`](https://github.com/Mines-Paristech-Students/Portail-des-eleves/tree/master/frontend/src) folder 

# Overview of the folders

Files you will frequently change
```
- pages/     content of the pages we display to the user
- routing/   react router config files
- utils/     components that can be reused in the whole website
```

Files you might use but no edit very often
```
- models/   typescript models
- services/ services that can be used in the whole project : API and authentication
```

Files you shouldn't worry about
```
- App.tsx             main TSX container
- index.css           global css file
- index.tsx
- logo-mines.png
- react-app-env.d.ts
- serviceWorker.ts
```

# Add a new page

The frontend uses [react-router](https://reacttraining.com/react-router/web/guides/quick-start) to choose which page to display depending on the URL. You don't have to worry about how it works under the hood (check `App.tsx` and `associations/Main.tsx` if you *really* want to know), but you should know how to add a new page.

## Create the route
### Add an association page

Open `routing/associations.ts`, you should see something like this 
```
/* Some imports */
export const routes = association => [
    /* [...] */
    {
        path: `/pages/:pageId/edit`,
        component: AssociationEditPage,
        exact: true,
        props: { association: association }
    }
];

```

To add a new page, simply add an entry at the end of the list. As you can see there are 4 parameters to give : 
- `path` is the route that will be matched the url against.  For associations all urls are prefixed with `associations/:associationId/`. The `:pageId` is a parameter, which mean it can take any value and it will be given to the component during rendering.
- `component` is the React component that should be rendered when the url is called. The component should be in `pages/associations/FOLDER` where `FOLDER` is the name of the sub-application in the association. For example it can be "event", "files", "pages", "marketplace"...
- `exact` should always be `true`
- leave `props` as it is

### Add not an association page.

It's pretty much the same thing but in the `routing/global.ts`, except this time there is not `props` to give. As of today, very little pages were added in the global scope to there are not much examples if you want to add new pages. If you need to add pages in this context, contact one of the project maintainer to decide the best way to add the page.
It should be necessary for 
- profile pages
- admin pages
- glassdoor
- repartitions

# Submitting a PR

When you submit a PR with frontend code in it, please add screenshots of your code so the reviewer can quickly see the result without running the code on their laptop.