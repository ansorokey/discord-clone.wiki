# Intro
Hello! If all goes well, you'll see a fully functional web application.
What you won't see is all the hair tearing and fires I put out to make it work. Since twitter is scary and my cats/lizards/dog won't understand my code-speak, I thought I might as well make this and share my journey with you. ( and myself, since I sometimes forget what I am doing or how I did somehing ). Here is where I will discuss the steps I took to get started, bugs I encountered, how I fixed stuff, how I broke the stuff I thought I fixed, and more!

## Day 1
Started by setting up a new NextJs app template from [ui.shadcn.com](ui.shadcn.com).

- Documentation on the top,
- NextJs from the tempate options
- Installation under the getting started section

Ran the command
`npx create-next-app@latest APP-NAME --typescript --tailwind --eslint`

Install failed due to mismatch with current version of Node. Updated Node to latest version with
`sudo apt-get update`
`sudo apt-get install nodejs`

Ran the NextJs install command again, and chose
- NO for src directory
- YES for App Router
- No for import Alias

Successful install! be careful of a nested project directory.

Next, run the shadcn cli command
`npx shadcn-ui@latest init`
It'll ask a bunch of config questions, choose the following:
- Would you like to use TypeScript (recommended)? yes
- Which style would you like to use? › Default
- Which color would you like to use as base color? › STONE
- Where is your global CSS file? › › app/globals.css
- Do you want to use CSS variables for colors? › yes
- Where is your tailwind.config.js located? › tailwind.config.js
- Configure the import alias for components: › @/components
- Configure the import alias for utils: › @/lib/utils
- Are you using React Server Components? › yes

Tried to run the app with `npm run dev` but was met with
```
npm run dev

> srcc@0.1.0 dev
> next dev

/home/ansorokey/big-projects/discord-clone/node_modules/next/dist/server/web/spec-extension/request.js:28
class NextRequest extends Request {
                          ^

ReferenceError: Request is not defined
    at Object.<anonymous> (/home/ansorokey/big-projects/discord-clone/node_modules/next/dist/server/web/spec-extension/request.js:28:27)
    at Module._compile (node:internal/modules/cjs/loader:1126:14)
    at Object.Module._extensions..js (node:internal/modules/cjs/loader:1180:10)
    at Module.load (node:internal/modules/cjs/loader:1004:32)
    at Function.Module._load (node:internal/modules/cjs/loader:839:12)
    at Module.require (node:internal/modules/cjs/loader:1028:19)
    at Module.mod.require (/home/ansorokey/big-projects/discord-clone/node_modules/next/dist/server/require-hook.js:64:28)
    at require (node:internal/modules/cjs/helpers:102:18)
    at Object.<anonymous> (/home/ansorokey/big-projects/discord-clone/node_modules/next/dist/server/web/spec-extension/adapters/next-request.js:37:18)
    at Module._compile (node:internal/modules/cjs/loader:1126:14)
Attention: Next.js now collects completely anonymous telemetry regarding usage.
This information is used to shape Next.js' roadmap and prioritize features.
You can learn more, including how to opt-out if you'd not like to participate in this anonymous program, by visiting the following URL:
https://nextjs.org/telemetry
```

This appears to be an error with my node version. i cheked with
`node --version` and got `v16.17.0`
Fixed this very easily with the command `nvm install 18` as found in [this](https://stackoverflow.com/questions/77383943/nextjs-referenceerror-request-is-not-defined-reading-old-version-of-node-s) Stackoverflow thread

The app is now up and running with the default nextjs page. To clear up some of the clutter, I added a few CSS rules to the globals.css, and removed the default functional component contents. Replaced it with a simple 'Hello World!'. NextJs appears to be similar to ReactJs with the use of html.

Added a cool tailwind css extension to see how classnames affect html, removed some default imports.

Shadcn is a copy and paste library. Like Bootstrap, all we have to do is check out the library and see all the available components, and simply import the ones we want to use into the app. Install the specific component into the app. The components.json file tells the app where to find this library, and all the default colors and settings and stuff to use on it. For example:

`npx shadcn-ui@latest add button`
This button is now installed, and in the components folder is a ui dir with a fully customized button component. Everything about the component can be modified right there. Now we import it where we want to use it
`import { Button } from "@/components/ui/button";`
And use it
`<Button>Click Me</Button>`

Installed the simple react snippets extension. ffc now gives us a quick component setup.

Now we can add routes. To do so, create a page directory in the app folder. Add a `page.tsx` file. Create the page in this file.
To reach a route, all we have to do is add the nae of that directory to the end of the url
`localhost:3000/test`

if we just want a directory for organization, we name that dir between ()
`(auth)` and then add related routes inside it. We can still access the routes in that folder by adding the route name at the end.
`(auth)/login/`
`localhost:3000/login`
This just clears up clutter in our project.
Additionally, we can add a `layout.tsx` file to the root of that directory. All routes that are children of that dir will inherit styles and layouts from this file. same sidebar, color, alignmet, etc. Again, the name of the organizational folder does not affect the page/route name

Moved the `page.tsx` main file into the `/app/(main)/(routes)/` dir

Added .env to the .gitignore file
Created a [clerk.com](clerk.com) account
Created a new application with email and google sign in options
Added the generated keys to a root level .env file
continue to [docs](https://clerk.com/docs/quickstarts/nextjs?_gl=1*th85ne*_gcl_au*MTM0NjE0NDIwMS4xNzAxNzM4Njk0*_ga*MTg1ODAyOTgwLjE3MDE3Mzg2OTQ.*_ga_1WMF5X234K*MTcwMTczODY5NC4xLjEuMTcwMTczODgzNi4wLjAuMA..)

installed clerk package
`npm install @clerk/nextjs`
Wrap the main layout route in the clerk provider

Now we create the following directory
`/app/(auth)/(routes)/sign-up/[[...sign-up]]/page.tsx`
This allows the clerk authenticator to work with our routes

Create a sign in and signup page (  I used clerk's [default](https://clerk.com/docs/references/nextjs/custom-signup-signin-pages) )

Paste some default clerk routes into the .env

AND NOW WE HAVE A GOOGLE SIGN UP PAGE??? That was cool and easy!
Now, trying to navigate un-authenticated redirects you right back to the auth pages. now we need a way to logout.
Imported and used the UserButton component.

Trying to run again causes an error
```
 ⨯ ./node_modules/@clerk/shared/dist/react/index.mjs
Attempted import error: 'SWRConfig' is not exported from 'swr' (imported as 'SWRConfig').
```

This was a quick and silly fix, I was importing from the wrong library (react instead of nextjs)

Signing in, up, and out now works! Hit a little snag where using the `afterSignOutUrl="/"` di dnot display the auth modal, so I changed it to "/sign-in" and it works perfectly. May change later.


## Day 2
To get a light and dark mode set up, we'll install a package called `next-themes`
`npm i next-themes`

Check out the [shadcn documentation](https://ui.shadcn.com/docs/dark-mode/next) and create a theme provider
Wrap that provider around the children of the root layout
Add the suppressHydrationWarning attribute to the html component of the layout

Side note: I keep running 'nvm install 18' to change the node version to 18+
I need to find a way to change it globally.
And so I did!
Changed the default node version using
`nvm alias default v21.4.0`
Now any new shell will start with this version

Now that we have a dark and light mode, let's add a toggle button.

When we import the code for that toggle button, we can see we're missing the dropdown menu component. Do a quick install of that and add it as a component
`npx shadcn-ui@latest add dropdown-menu`
And that will add itself and necesary code to the ui dir of the components

And now we have a working light and dark theme!

Now let's set up the database.
Let's grab some packages. this project wil use prisma.

What is prisma?
- [Prisma](https://www.prisma.io/) is an ORM for Node.js and Typescript.

`npm i -D prisma`
`npx prisma init`
This will add itself to the project, and fill out the env. We need to replace the default database location with our own. We will use [planetscale](https://app.planetscale.com/)

Defined a bunch of models in the prisma schema. Whenever the schema is modified, we need to run:
`npx prisma generate` to add schema to node modules
`npx prisma db push` creates the schemas in planetscale/whatever database

now lets install the prisma client
`npm i @prisma/client`

After doing some setup that will find a user's server or invite them to open a server, we can run `npx prisma studio` to view the current database. Really cool!

Onto server creation. If the user logs in and they aren't a part of any servers, ask them to make one. Display a server creation modal. Grab the modal from shadcn
- [Dialog](https://ui.shadcn.com/docs/components/dialog)
- [Input](https://ui.shadcn.com/docs/components/input)
- [React Hook Form](https://ui.shadcn.com/docs/components/form)

Let's make a new dir to store all our modals. And thena whole heap of importing and setting props to get the modal set up.

## Day 3
gi
Moving on to image uploading.
We'll be using [uploadthing.com](uploadthing.com) for this project

Create a new app, and grab our secret keys.
Check out the getting started guide in the docs. We'll need to install some packages
`npm install uploadthing @uploadthing/react`
The tutorial install include `react-dropzone`, but this is not listed with the current docs, so we'll leave it out for now and come back to it if needed in the future.

We'll be using the app router, so follow the set up for that. Create the core.ts file.

For the uploadthing component, we created a file and inserted it into the app/lib directory instead of the recommended src/path
adjusted imports as needed

Trying to test the component but running into an issue where the database cannot query my profile from the database.
I'm also having issues connecting to github, so my first assumption is an issue with my internet network despite being on phone hotspot.

```
Unhandled Runtime Error
Error:
Invalid `prisma.profile.findUnique()` invocation:


Error querying the database: Server error: `ERROR HY000 (1105): unavailable: unable to connect to branch bcat49jjiglg'

Source
lib/initial-profile.ts (11:20) @ async initialProfile

   9 | }
  10 |
> 11 | const profile = await db.profile.findUnique({
     |                ^
  12 |     where: {
  13 |         userId: user.id
  14 |     }
Call Stack
async SetupPage
app/(setup)/page.tsx (7:20)
```
Should everything work correctly, we should now be able to upload something like an image to the upload thing page and see it displayed on the project dashboard

TODO: fix github credentials
TODO: fix issue with logging in (connec tto server/database)
FIXED: woke up sleeping planetscale db
TODO: test upload
FIXED: Uploading image works correctly!

We now have an image upload and server name!
Now to make the server in the database using an API

`npx prisma studio` top open up the cool database tool

to make calls in this project, we'll be installing axios
`npm i axios`

Routes will be set up in the app/api directory
server routes in the server directory

First, we'll set up a util to check the current profile

We'll also install uuid
`npm i uuid`
and
`npm i -D @types/uuid`

Setting up the post route for the server, which will fire from the intial modal
Creates the server, admin, base channel

At this point, we should be able to test and get a 404 error afterwards, but see the server in the db
Yep!

The 404 is occuring because the initial profile is fetched or created
If the profile exists, we direct the user to the first server they're a member of, otherwise we create a server
So we need to render a page for the current server

create the file structure for serverId routes, along with the page to render (just text for now)

Lets install the [tooltip](https://ui.shadcn.com/docs/components/tooltip) component from shadcn
`npx shadcn-ui@latest add tooltip`

and the [seperator](https://ui.shadcn.com/docs/components/separator)
`npx shadcn-ui@latest add separator`

and [scroll area](https://ui.shadcn.com/docs/components/scroll-area)
`npx shadcn-ui@latest add scroll-area`

We now have a nice and pretty looking Navigatgion sidebar, complete with dynamically fetched server icons, a theme toggle button, and the user profile button for signing out.

Now we need to create a modal that allows for server creation when we click the + button on the nav bar.
We'll install a package called zustand to work with modals
`npm i zustand`

## Day 4

moving on to the channel sidebar
[https://youtu.be/ZbX4Ok9YX94?t=10950]

add role to serbver header
[https://youtu.be/ZbX4Ok9YX94?t=11990]

add red coloring text to delete server in server header
[https://youtu.be/ZbX4Ok9YX94?t=12660]

Let's add some invite functionality

We now have an invite code generator, but we do not have the route to use it. Let's do that!

Small issue with inviteCode not being a valid string according to schema
We had it set to @db.TEXT instead of @unique
Now it can be queried by the inviteCode
Since we chanmged the schema, don't forget to run
`npx prisma generate`
`npx prisma db push`
y to confirm changes

Just to be sure our changes went through, let's reset the database
`npx prisma migrate reset`
confirm y to wipe db


The invite link works, but new members are coming in with the ability to create a channel
This means they have some sort of moderator role
FIXED: accidentally left out the role === on the moderator roles enum

HM I like the devlog to go back and see what I did and how I did it, but clearing it day by day makes it difficult to find which day I used a certain command that I forgot.
I should find a way to restructure this.