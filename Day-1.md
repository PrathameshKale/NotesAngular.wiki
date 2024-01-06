Sanchit Dubey
================================================================================

Angular 15

	Node Js and VS Code



	

	Versions
		Angular JS
			* JS Based
			* MVC (Model View Controller) Design Pattern
			* Released in 2006/2009
			* Ver. 1.x
		Angular
			* Released in 2016	--> with V2.0
			* Ver from 2.0 onwards
			* A complete rewrite of Angular JS, in TypeScript
			* MVVM (Model View View Model) Design Pattern


	What is Angular?
		* A framework for creating Single Page Applications (SPA)
			* User makes an initial request
			* gets back an HTML page (with CSS, JS code, ....)
			* Result of further interactions are reflected on the same page without a full
			  page refresh (no additional server requests)
				Smoooth user experience

			AJAX (Asynchronous Javascript And XML)

			Angular App --> Development ---> TypeScript  --> Converted --> JS Code --> Runs on the 										       browser

			var x = 10	//x is a number/numeric type
			x = "10"	//is now a string

			var y = x/20
			x = {"id":100}

		* Component based approach
		* Pre built libraries for
			* Forms
			* HTTP Communication
			* Animations
			* Reactive Programming/Async programming
			* Routing
			...
			...
		* Pre built features
			* Data Binding
			* Dependency Injection
		* Developer tools for
			* Development
			* Build
			* Scaffolding
			* Unit testing	(Jasmine and Karma)


	Versions
		2, 4, 5, 6, 7, 8, 9, 10, 11,12,13,14,15,16

		Semantic Versioning 	
			major.minor.patch
			2.0.2
			4.0.0
			4.1.1
				Major	--> app upgrade is required, code refactoring is required
				Minor	--> backward compatible, no upgrade required
				Patch	--> bug fixes

			Every 6 months, there is a major release
				Very minimal change for a developer, learning curve is very short

				

			JS lib Calculator	-v1.0.0
				function Square()
				function Cube()


			JS lib Calculator	-v1.1.0
				function Add()

			JS lib Calculator	-v2.0.0
				CalculateSquare()
				CalculateCube()
				Adder()

============================================================================================================

	Angular Building Blocks
		Component
			* A visual aspect of a web page
			* A building block of a UI
			* Components can have child comps
			* Components can communicate with each other
			* All comps are a part of the "root component" OR App Component							* App component is the first component to be shown when the app is 					  bootstrapped on the browser

			* Component has 3 things
				a. Template (View)	--> HTML (.html file)
				b. State/Component Logic/View Model	--> TypeScript (.ts file)
				c. Component metadata		--> TypeScript (.ts)


		Modules/Ng Modules
				* Is a way to logically group components, pipes & directives
				* Why?
					a. Lazy Loading
					b. Better visibility/better restriction of visibility
						(components, pipes & directives)
===========================================================================================================


	Angular CLI	--> develop, scaffold, build and test angular apps



		Install Angular CLI
			npm install -g @angular/cli@15

		Create a new Angular application
			ng new <<app name>>

		Navigate into the app folder
			cd <<app name>>

		Serve the app (dev mode)
			ng serve

		Open a browser and navigate to http://localhost:4200
			
			

			
			
				


			
			
				
			
	

	
	