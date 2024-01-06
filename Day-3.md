Angular Component
	Main responsibility	--> Display Data
					static (hard coded within the component)
					dynamic (fetched from some external service)
				--> Take user input

				

				List of Products	--> Model
				List of Orders		--> Model

					VM	--> OrderId, ProductId, ProductName


	View(Component template)	<---DATA BINDING---->			VM
			
				Data Binding
					A way to tightly associate a VM with a View
					Changes to the view or VM are reflected automatically
					Types
						a. One Way
							Flow: VM(.ts) to View (.html)
							Read Only view
							Implementation Technique:
								a. Interpolation {{ expression }}
								b. Property Binding [DOM prop name]="value"
		HTML elements
			attributes	--> declarative
			DOM props	--> imperatively



						b. Two Way
							Flow: VM to View & View to VM
							Capturing input from the user
							Implementation Technique:
							1
								a. Bind VM to value prop of textbox
								b. React to (input) event
								c. In the handler access current value of
								   textbox and update VM


							2. Use the "ngModel" built in Angular directive
								A part of FormsModule  --> @angular/forms
								must be imported in the AppModule
						c. Event Binding
							REact to DOM events
							Associates an event handler with a DOM event
							(DOM event name)="Handler()"
							(DOM event name)="Handler($event)"



	Content Projection
		A pattern
			Pass some HTML content between opening & closing tags of the component selector &
			that content can then be "projected" into the component's template


			<app-card>
				<app-login>
					<img src="ctlogo.jpg"/>
				</app-login>
			<app-card>


	Use <ng-content> (built in directive) which projects the content inside opening and closing
	tags of the component's selector

			Types
				a. Single Slot
				b. Multi Slot
					<ng-content select="[attributename]"></ng-content>

			
							




				