EditVehicle Component
	a. Input vid in a texbox
	b. On the click of [GET DETAILS] button, display vehicle details in textboxes, 
	   except the vid
	c. Two more buttons [SAVE] and [CANCEL] must appear
	d. On click of [SAVE], make a PUT request
	e. On click of [CANCEL], remove the UI


DeleteVehicle Component
	a. Input vid in a texbox
	b. On the click of [GET DETAILS] button, display vehicle details as non editable
	   fields
	c. Two more buttons [DELETE] and [CANCEL] must appear
	d. On click of [DELETE], make a DELETE request
	e. On click of [CANCEL], remove the UI


	Routing
		* Navigate from one component to another
		* Routing logic is entirely on the client and is interated with the browser's
		  history
		* Built in router --> @angular/router
			* Works based on URL patterns
			* Example:
				if pattern is '/home'
					then display HomeComponent
				else if pattern is '/addvehicle'
					then display AddVehicleComponent
				...
				..
				else
					//configure a wild card route




	Steps:
		URL patterns begin after the base URL
			http://localhost:4200  --> patterns will start from here
		1. Configure the routes (URL patterns to watch for)
			/allvehicles	--> AllVehiclesComponent
			/vehiclesbybrand	--> VehiclesByBrandComponent
			/vehiclebyid		--> VehicleByIdComponent
			/addvehicle		--> AddVehicleComponent
			/editvehicle		--> EditVehicleComponent
			/deletevehicle		--> DeleteVehicleComponent

			create a file  named "app.routes.ts" inside src/app


		2. Add a place holder in the app component where the routed comp will appear
				<router-outlet>

		3. Add navigation links
				<a routerLink>


	Parameterized Routes
		in the route config, precede the parm name with a :
			Ex: /:vid	OR /search/:vid



	Reading the route param in the component
		a. Inject the ActivatedRoute service in the comp
		b. Use the "snapshot.params" or "params" prop of the ActivatedRoute service 		   to read the value of the route params
			






	
	