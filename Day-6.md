ngClass
ngStyle


	Pipes
		Used to transform some input and produce a transformed output (template)

			INPUT  Pipe (Transformation Logic)  TRANSFORMED OUTPUT 

		Built in pipes



		Custom pipes
			* A custom pipe is a TS class decorated with @Pipe() decorator
				ng generate pipe <<pipename>>
			* Must meet 2 requirements:
				a. It must implement "PipeTransform" interface
				b. The transformation logic must be written inside a 
				   "transform()" method (a part of PipeTransform interface)
			* Use the pipe in any component template with the pipename
				let x: number = 10;
				{{ x | square }}	//output must be 100

				let radius: number = 20.5
				{{ 3.14 * (radius | square) }}


	Syntax
		{{ input | pipename }} 

		{{ input | pipe1 | pipe2[ : <arg1>:<arg2> ] }}	//pipe chaining

		{{ input | builtinpipe | custompipe }}	
=========================================================================================

	Angular Services
		* Sharing data/BL across components in an app


		* Technically, an Angular svc is a TS class decorated with @Injectable()
		  decorator
			Component		@Component()
			Module			@NgModule()
			Pipe			@Pipe()
			Service			@Injectable()

		* Services are "injected" at runtime by Angular into components, pipes
		  and directives using "Dependency Injection"

		* Services are singletons


		class A		--> depends on an object of class B
				--> depends on an object of class C

			class A
			{
				b: B = new B();
			}


	Creating a service
		ng generate service <<service name>>


	Common use cases for Angular services:
		a. Logging
		b. Data Access Logic (making HTTP calls)
		c. HTTP request/response interception
		d. Intercepting routes 
		e. Creating route guards
		f. Sibling component communication


		RxJs
		
				

			





