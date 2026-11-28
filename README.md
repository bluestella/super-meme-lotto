# super-meme-lotto

A single-page web app built with AngularJS 1.x. At the moment it is **an unmodified [Yeoman](http://yeoman.io) scaffold**: the generator's welcome page and placeholder content are all that exists. No lottery or meme features have been written yet.

Generated with [generator-angular](https://github.com/yeoman/generator-angular) 0.16.0 (see `.yo-rc.json`).

## Current state

| Area | Status |
| --- | --- |
| Routing | Two routes: `/` (Home) and `/about`. Anything else redirects to `/`. |
| Controllers | `MainCtrl` and `AboutCtrl`. Each exposes a placeholder `awesomeThings` array and has no other logic. |
| Views | `views/main.html` is the Yeoman "'Allo, 'Allo!" splash page. `views/about.html` is one line of placeholder text. |
| Navigation | Navbar branded `superMemeLotto`. The "Contact" link points back to `#/`. |
| Tests | One Jasmine spec per controller, each checking that `awesomeThings` has 3 items. |
| Backend / data | None. There is no API, persistence or lottery logic. |

Leftovers from the generator still to clean up:

- Footer reads "from the Yeoman team".
- `index.html` has an empty `<title>` and a Google Analytics snippet with the placeholder ID `UA-XXXXX-X`.
- `app/images/yeoman.png` is still used on the home page.

## Tech stack

**Application (runtime)**

- [AngularJS](https://angularjs.org) `^1.4.0`, module name `superMemeLottoApp`. Modules loaded: `ngAnimate`, `ngAria`, `ngCookies`, `ngMessages`, `ngResource`, `ngRoute`, `ngSanitize`, `ngTouch`.
- [Bootstrap](https://getbootstrap.com) `^3.2.0` for layout and styling, plus `app/styles/main.css` for custom CSS.
- Routing is client-side via `ngRoute`, so URLs use hash fragments (`#/about`).

**Tooling (development)**

- [Grunt](https://gruntjs.com) 0.4 as the task runner. It handles linting, live-reload serving and the production build. Key plugins: `usemin`, `wiredep`, `ng-annotate`, `uglify`, `cssmin`, `imagemin`, `filerev`, `postcss`/`autoprefixer`, `angular-templates`, `google-cdn`.
- [Bower](https://bower.io) for front-end packages (installed into `bower_components/`, per `.bowerrc`). `grunt-wiredep` injects them into `index.html`.
- npm for build tooling (`package.json`).
- [JSHint](http://jshint.com) and [JSCS](http://jscs.info) for linting and style (`.jshintrc`, `.jscsrc`; single quotes are enforced). `.editorconfig` sets 2-space indent, LF line endings and UTF-8.

**Testing**

- [Karma](https://karma-runner.github.io) `^1.6` with [Jasmine](https://jasmine.github.io) `^2.5`, run in headless **PhantomJS**.
- `angular-mocks` for injecting and mocking Angular components.

## Project layout

```
app/
  index.html              Entry point; contains the usemin build blocks and the script includes
  scripts/
    app.js                Module definition and route configuration
    controllers/          main.js, about.js
  views/                  Templates loaded into <div ng-view>
  styles/main.css         App styles
  images/, favicon.ico, robots.txt, 404.html
test/
  karma.conf.js           Karma configuration
  spec/controllers/       Jasmine specs
Gruntfile.js              All build, serve and test tasks
bower.json                Front-end dependencies
package.json              Build and test dependencies
```

Generated build output goes to `dist/`, `.tmp/`, `node_modules/` and `bower_components/`. All four are git-ignored.

## Getting started

Prerequisites: Node.js and npm, with Grunt's CLI and Bower installed globally.

```bash
npm install -g grunt-cli bower
```

```bash
npm install
bower install
```

> The dependency versions date from 2017 (Grunt 0.4, Karma 1.x, PhantomJS 2). A current Node.js release may not install or run them cleanly. If installation fails, try an older Node release such as 6 to 8.

## Build & development

| Command | What it does |
| --- | --- |
| `grunt serve` | Compiles, serves the app at `http://localhost:9000` with live reload, and watches for changes. |
| `grunt serve:dist` | Runs a full build, then serves `dist/`. |
| `grunt build` | Production build into `dist/` (concatenate, annotate, minify, revision file names). |
| `grunt test` | Runs the Karma unit tests once. |
| `grunt` | Default: JSHint, JSCS, tests, then build. |

## Testing

Running `grunt test` runs the unit tests with Karma in PhantomJS. Specs live in `test/spec/`.

Known issues:

- `npm test` is defined as `karma start test\karma.conf.js` (Windows path separator), so it fails on Linux and macOS. Use `grunt test` or `karma start test/karma.conf.js`.
- `test/karma.conf.js` sets `singleRun: false`, so a direct `karma start` keeps watching. Add `--single-run` for CI.
- `.yo-rc.json` references a `test/mock/` directory that does not exist yet.

## Suggested next steps

1. Define what the app does. The name suggests a lottery or meme game, but nothing here says which. Write that up in this README.
2. Replace the Yeoman placeholder content (views, footer, title, analytics ID, image).
3. Decide whether to stay on AngularJS 1.x. The framework is end-of-life, and so are Bower and Grunt 0.4.
4. Add CI that runs lint and tests.
5. Add a license.
