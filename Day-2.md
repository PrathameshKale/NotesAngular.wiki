

	ng new <<app name>>	--> 	Creates Workspace
					Installs all the required dependencies

	ng serve		--> Start a local web pack dev server on port 4200




		Key folders in the angular app

		a. src/app
			Contains .ts files for components, modules, pipes, directives, routes
			Contains the component templates (.html files)
			Contains the component styles (.css files)
			Contains unit unit tests for the component(.spec.ts files)


		b. src/index.html	--> HTML page which is a container for the angular app
		c. src/main.ts		--> code to bootstrap the Angular app inside a given platform
		d. src/styles.css	--> define global styles
		e. /angular.json	--> configuration for the Angular CLI
		f. /package.json	--> contains the app dependencies
		g. /tsconfig.json	--> contains the typescript compiler configuration



	ng serve [--port <<number>>]
		* CLI command to serve the Angular app
		* What does it do?
			a. Kick start web pack 
			b. Web pack minifies & bundles the app for deployment
			c. Starts a local web pack dev server on port 4200 (by default)
			d. Also monitors source code for changes and reloads app when changes are made

		ng serve --open
			starts the default browser and the app is bootstrapped


Angular application bootstrapping process
------------------------------------------
1. User makes a request to localhost:4200
	index.html is returned to the browser along with a number of .js files

2. Angular bootstrapping code inside main.ts (main.js) is executed
		* main.ts	--> contains code to "bootstrap" an Angular app on a platform
			* platformBrowserDynamic()	--> platform factory fn which returns a reference to 							    PlatformRef
			* PlatformRef is an Angular service which knows how to bootstrap an Angular app
			  for a platform

			* bootstrapModule() method is called on the PlatformRef, passing the root module
			  name to be loaded
				bootstrapModule()	--> returns a promise
			* Constr of AppModule class (app.module.ts) is called
			* The "bootstrap" prop of the @NgModule decorator on the AppModule class is checked
			* Angular will check if the root component's selector is present in the index.html 			  file
			
			* If the selector is present, 
					* Constr of AppComponent class is called
					* the app component's template is added to the DOM
			* If the selector is not present, the bootstrapping is aborted



	Only the selector of the AppComponent must be inside index.html


Angular Modules (NgModule(s)
	* They are not TS modules
	* NgModule is a TS class decorated with @NgModule decorator. Its a way to logically group components, 	  pipes & directives. Defines a compilation boundary for Angular
	* Why?
		a. Logical grouping
		b. Lazy loading	--> initial page load time is less --> must be configured via routing
		c. Control visibility of components, pipes and directives



	eager loading	--> by default the JS code of all modules is loaded inside main.js


	Root Module	--> 6 MB
		App Component


	FM1		--> 2 MB	
		C1
		C2
	FM2		--> 4 MB
		C3
		C4
		C5

			main.js	--> 6 MB+2MB+4MB = 12 MB + extra boiler plate code required by Angular
							   2 MB = 14 MB


Angular 15 --> Any component which is not marked as a "standalone component" must be specified in the 
		declarations parameter of @NgModule decorator of that module
			declarations	--> used for components, pipes and directives


Creating new components
	ng generate component <<compname>>
	ng generate component login
		OR
	ng g c login

	


		
	
	
		






		



