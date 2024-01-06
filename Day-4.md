
	Component Communication Techniques


	Parent--> Child
		@Input()	--> Inside the child component
		Property Binding 	--> Inside the parent component


				SquareComponent	--> Input a number..On button click, pass result to SquareComp
					SquareResultComponent	--> display result of square

		Steps:
			a. Create a property in the parent decorated with @Input()
			b. Using prop binding, pass data to the @Input() prop from parent
		
	Child--> Parent
	Sibling--->Sibling