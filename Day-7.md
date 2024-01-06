

	let patients: Patient[] = [.....];


	let dischargedpatients = patients.filter(p=>p.isDischarged==true);
	console.log(dischargedpatintents.length);

================================================================

	RxJs - Observables	

		RxJs --> Reactive eXtensions for JavaScript	
			JS library for asynchronous programming (reactive programming)
			using "Observable streams"
			Async Programming	--> do not wait for long running operations
						    to complete
				Callbacks, promises, observables, async & await keywords


	What is an Observable?
		A in-memory stream in which data may come over a period of time
		The application "observes" or "subcribes" to the stream, and when data comes
		into the stream, the application "reacts" to it.


Component	--> MAKE AN HTTP CALL  --> gets an Observable --> component subscribes to
		stream --> when data comes into the stream --> component reads the data &
		updates the UI


	RxJs can be used without Angular as well
	Angular uses it by default
		* HTTP Communication Libs
		* Routing libs
		* Reactive Forms Lib


	
	ALREADY DONE BY ANGULAR LIBS
	a. Create the stream (Observable)
	b. Push data into the stream

	HAS TO BE DONE BY THE DEVELOPER
	c. Subscribe to the stream
	d. React when data comes into the stream



	Communicating with external Services (HTTP communication)
		HttpClientModule	--> @anglar/common/http
			HttpClient	--> built in service
				get()
				post()
				put()
				delete()
					All these methods return an "Observable"


	Step1	--> create the REST api
		--> npm install --save json-server
		--> create a .json file in the application with some sample JSON data
		--> Run the command
			node_modules\.bin\json-server <<filename>>.json
				starts up a dev server, read JSON data from the file
				and host it as a REST api on default port 3000

GET all vehicles:	http://localhost:3000/vehicles
GET vehicle by id:	http://localhost:3000/vehicles/<<vid>>
GET vehicles by brand: http://localhost:3000/vehicles?brand=<<brand name>>
POST vehicle:		http://localhost:3000/vehicles
				new vehicle details will be in the request body
PUT vehicle:		http://localhost:3000/vehicles/<<vid>>
				modified vehicle details will be in the request body
DELETE vehicle:		http://localhost:3000/vehicles/<<vid>>


	Step 2	--> create the components (all will be a part of root module and root comp)
		ng g c all-vehicles --skip-tests
		ng g c vehicles-by-brand --skip-tests
		ng g c add-vehicle --skip-tests
		ng g c edit-vehicle --skip-tests
  		ng g c delete-vehicle --skip-tests


	Step 3:	--> Create the Angular service (have methods to make HTTP calls)
			Will use the HttpClientService
		ng g s vehicles

	Step 4:	--> import HttpClientModule in the app module
		    Inject HttpClient into the custom angular service (VehiclesService)


	Step 5:
			Add methods to make GET, POST, PUT and DELETE requests
			Each method must return an Observable<T>


		















		