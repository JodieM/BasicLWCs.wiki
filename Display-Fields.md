A simple LWC to display a fixed set of Fields in a Component. 

## Code
[Display Fields](https://github.com/JodieM/BasicLWCs/tree/master/force-app/main/default/lwc/displayFields)

## Features

* A simple Card layout
* Displays the fields in the style to match the lightning page
* Fields can be viewed or edited

## Pros

* Easy to create
* Uses Lightning Data Service (LDS), so no Apex required
* Fields referenced in the Component are prevented from being deleted because the LWC creates a metadata dependency on the field

## Cons

* Hard-coded to Account
* Only the fixed fields that are hard coded into the Component
* Not particularly useful
* LWC does not look like the RRC with the same fields. See [my post detailing the differences](https://tddprojects.atlassian.net/wiki/x/twAfQg)

## Non-Code Alternatives

* Create a Quick Action and display the Quick Action in a Related Record Component

## Code Notes

* The Record ID is automatically passed through to the component via the LDS
* Wrap the lightning-record-form in a div with the classes ```"slds-card__body slds-card__body_inner"``` to make the form display similar to a standard related record component