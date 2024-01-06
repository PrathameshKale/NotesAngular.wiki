Parent-Child communication
	@Input()	--> child comp
	Prop Binding Syntax	--> parent comp


Child-->Parent
	EventEmitter	--> child comp
	@Output()	--> child comp
	Event Binding Syntax	--> parent comp

	1. In the child comp, create a prop of type EventEmitter<T> decorated with @Output()


Sibling--->Sibling
	a. Service
	b. RxJs


		Parent-->Child communication
		a. Template Reference Variables
			<input type="text" #txtName/>

			<button (click)="HandleClick(txtName.value)">...</button>
			
			<app-login #login></app-login>

		b. @ViewChild() decorator
	
	


	