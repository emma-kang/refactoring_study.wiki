Refactoring is the process of changing a software system in such a way that it does not alter the external behavior of the code yet improves its internal structure. 

* Build a solid set of tests for code 
* Before starting refactoring, check a solid suite of tests. These tests must be self-checking

### Extract Method
* It takes a code fragment that can be grouped together. 
* To extract method, you should figure out how to do it safely. _check local variables_

> Good code should communicate what it is doing clearly, and variable names are a key to clear code

```java
/* Before refactoring */
public String statement() {
		double totalAmount = 0;
		int frequentRenterPointes = 0;
		Enumeration rentals = _rentals.elements();
		String result = "Rental Record for " + getName() + "\n";
		

		while (rentals.hasMoreElements()) {
			double thisAmount = 0;
			Rental each = (Rental) rentals.nextElement();

			//determine amounts for each line
			switch (each.getMovie().getPriceCode()) {
				case Movie.REGULAR:
					thisAmount += 2;
					if (each.getDaysRented() > 2) 
						thisAmount += (each.getDaysRented()-2)*1.5;
					break;
				case Movie.CHILDRENS:
					thisAmount += 1.5;
					if(each.getDaysRented() > 3)
						thisAmount += (each.getDaysRented()-3)*1.5;
					break;
			}

			// add frequent renter points
			frequentRenterPoints ++;
			// add bonus for a two day new release rental 
			if ((each.getMovie().getPriceCode() == Movie.NEW_RELEASE) 
						&& each.getDaysRented() > 1) frequentRenterPoints ++;
			// show figures for this rental 
			result += "\t" + each.getMovie().getTitle() + "\t"
							+ String.valueOf(thisAmount) + "\n";
			totalAmount += thisAmount;
		}
		// add footer lines 
		result += "Amount owed is " + String.valueOf(totalAmount) + "\n";
		result += "You earned " + String.valueOf(frequentRenterPoints) 
							+ " frequent renter points";

		return result;

	}


/* After refactoring */
public String statement() {
		double totalAmount = 0;
		int frequentRenterPointes = 0;
		Enumeration rentals = _rentals.elements();
		String result = "Rental Record for " + getName() + "\n";
		

		while (rentals.hasMoreElements()) {
			double thisAmount = 0;
			Rental each = (Rental) rentals.nextElement();

			thisAmount = amountFor(each);

			// add frequent renter points
			frequentRenterPoints ++;
			// add bonus for a two day new release rental 
			if ((each.getMovie().getPriceCode() == Movie.NEW_RELEASE) 
						&& each.getDaysRented() > 1) frequentRenterPoints ++;
			// show figures for this rental 
			result += "\t" + each.getMovie().getTitle() + "\t"
							+ String.valueOf(thisAmount) + "\n";
			totalAmount += thisAmount;
		}
		// add footer lines 
		result += "Amount owed is " + String.valueOf(totalAmount) + "\n";
		result += "You earned " + String.valueOf(frequentRenterPoints) 
							+ " frequent renter points";

		return result;

	}

private double amountFor(Rental each) {
		double thisAmount = 0;
				//determine amounts for each line
		switch (each.getMovie().getPriceCode()) {
			case Movie.REGULAR:
				thisAmount += 2;
				if (each.getDaysRented() > 2) 
					thisAmount += (each.getDaysRented()-2)*1.5;
				break;
			case Movie.CHILDRENS:
				thisAmount += 1.5;
				if(each.getDaysRented() > 3)
					thisAmount += (each.getDaysRented()-3)*1.5;
				break;
			}

	return thisAmount;
}

/* After create Extract Method and then Renaming the method's parameter and variables */
private double amountFor(Rental aRental) {
		double result = 0;
			
		switch (aRental;.getMovie().getPriceCode()) {
			case Movie.REGULAR:
				result += 2;
				if (aRental.getDaysRented() > 2) 
					result += (aRental.getDaysRented()-2)*1.5;
				break;
			case Movie.CHILDRENS:
				result += 1.5;
				if(aRental.getDaysRented() > 3)
					result += (aRental.getDaysRented()-3)*1.5;
				break;
			}

	return result;
}
```



### Move Method 
* If the method is on the wrong object, you should move the method to be on the object whose data it uses. 
* After moved the method, the next step is to find every reference to the old method and adjust the reference to use the new method. 
* Leaving the old method to delegate to the new method is sometimes useful if it is a public method and programmer doesn't want to change the interface of the other class. 

### Replace temp with query 
* Temps are often a problem in that they cause a lot of parameters to be passed around when they don't have to be. 
* They are particularly insidious in **long method**

### Replace the conditional logic with polymorphism 
* 'switch' statement is a bad idea to do the switch based on an attribute of another object. 
* Type information generally tends to be more volatile. 
* Use the State design pattern on Movie method
  * State pattern: allows an object to alter its behaviour when its internal state changes

- Apply State pattern for inheritance:

  1. Replace type code with state/strategy : to use self encapsulate field on the type code 

     ```java
     public Movie(String title, int priceCode) {
     	_title = title;
     	setPriceCode(priceCode);
     }
     ```

  2. Move `getCharge()` method to Price(abstract class)
  3. Using Replace Conditional with Polymorphism 



### Summary 

- It was simple example 
- It used several refactoring: extract method, move method, replace conditional with polymorphism. 
- Refeactoring rhythm is TEST and SMALL CHANGE and repeat them. 