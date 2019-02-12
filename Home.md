Welcome to the molayodecker.github.io wiki!

## Intro
Husky prevent us from bad commits by running precommit instruction before re-adding and committing changes
Tslint warns us about code quality rule and formatting rules.

Prettier is an opinionated code formatter. It enforces a consistent style by parsing your code and re-printing it with its own rules that take the maximum line length into account, wrapping code when necessary.


## Install

`npm install -D husky`

`npm install -D prettier`

`npm install pretty-quick npm-run-all -D`

#### install prettier extension on vscode

_set editor.formatOnSave to true -> code -> preference ->settings_

## Config
#### Create a file .prettierrc

`{
   "printWidth": 100,
   "singleQuote": true,
   "useTabs": false,
   "tabWidth": 2,
   "semi": true,
   "bracketSpacing": true
}`

#### Create a prettier ignore file .prettierignore
	package.json
	package-lock.json
	tslint.json
	*.yml

##### Integrating tslint with prettier
Lets prevent conflict with prettier by leave the code quality [rules](https://palantir.github.io/tslint/rules/) for tsLint and let prettier take care of formatting rules.

Remove these rules from tslint.json
       
*  comment-format
* 	curly
* 	eofline
* 	import-spacing
* 	indent
* 	max-line-length
* 	no-trailing-whitespace
* 	quotemark
* 	semicolon
* 	typedef-whitepace
* 	whitespace

##### Installing guide to add rule based on Angular style Guide [Angular Style Guide](https://angular.io/guide/styleguide)

Install angular-tslint-rules [Angular Tslint Rules](https://www.npmjs.com/package/angular-tslint-rules)

```diff
{
 "compileOnSave": false,
 "compilerOptions": {
+    "noUnusedLocals": true,
+    "noUnusedParameters": true,
  }
}
```

##### Add precommit hooks in package.json 

`"format:fix": "pretty-quick --staged"`

```diff
"scripts": {
    "ng": "ng",
    "start": "ng serve",
    "build": "ng build",
    "test": "ng test",
+   "format:fix": "pretty-quick --staged"
    "lint": "ng lint",
    "e2e": "ng e2e"
  },
```

```diff
"devDependencies": {
    ...
},
+ "husky": {
+    "hooks": {
+      "pre-commit": "run-s format:fix lint"
+    }
+  }
```

#### Doc
[More Options on how to configure Precommit hooks for prettier](https://prettier.io/docs/en/precommit.html)

Now when we run `git commit`, it should trigger out precommit hooks

NOTE:
#### Just a reference
tslint --project ./tsconfig.json 'src/**/*.{ts,tsx}'