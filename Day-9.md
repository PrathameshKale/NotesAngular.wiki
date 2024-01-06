Declarative Routing
	Using routerLink directive

Imperative routing	--> using code
	Router service	---> navigate()
==========================================


Nested routes
	/allvehicles/<<brand>>
		/allvehicles/Ford
		/allvehicles/Hyundai


<a href="/vehicles">
	Route Guards
		* An angular service
		* Used for protecting routes
			* Certain routes should be accessed only if user is authenticated
			* Before the user leaves a route, execute some logic
				* Ex: prompt user to save unsaved data


	* Types
		CanActivate
		CanDeactivate
		CanActivateChild
		
	* Create the guard


	Data Resolvers
		* Technically an Angular service, implements the Resolve<T> interface







	ProductListComponent
		a. user navigates to /productlist
		b. Angular creates an instance of the component
		c. Angular calls ngOnInit() lifecycle hook
 			An HTTP call is made
		d. Component is rendered

			DATA FETCHING LOGIC IS EXECUTED AFTER THE COMPONENT IS SHOWN


Data Resolver	--> fetch data before user navigates to a route
		ProductListComponent
		a. user navigates to /productlist
		b. Data Resolver will make an HTTP call
		c. Once data is retrieved, the data will be passed to the component
		d. Angular creates an instance of the component
		e. Component is rendered

			DATA FETCHING LOGIC IS EXECUTED BEFORE THE COMPONENT IS SHOWN

		Why?
			a. Prevent presentation of an empty component
			b. Prevent routing to a comp with errors
			c. Better user experience


	Lazy Loading
		





		
		