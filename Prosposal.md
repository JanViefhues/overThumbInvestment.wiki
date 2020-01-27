## Summary
overThumbInvestment is a calculation tool for real estate investors. It gives them a rough overview of the investment option by calculating the basic financing data for a property. This helps them to get a first and quick evaluation of the investment option.

## Background
Making quick decisions is a very important capability when it comes to investment opportunities. Investors have to evaluate possible options really fast to close the deal before other investors do.

With overThumbInvestment investors can enter all necessary property and financing data needed to do a basic profitability analysis. 
They can play around with different input data and see the changes dynamically in well visualised graphs. This will give them the opportunity to evaluate an investment option by playing around with various input data.

Chart 1)
- Visualisation of the profitability presents in the net income rate -> illustrated in a speedometer type 
- Needle dynamically change by changing input data

Chart 2) 
- Visualisation of the financing structure of the investment -> loan / equity ration
- Dynamically shows the affect on the financing behaviour of the property by changing the input for loan interest/amortisation 
- Presented in a dynamic column chart ( x-axis: years of amortisation,  y-axis: property price (100%)


## Functionality & MVP
User is able to: 
- Input property data (price/square meter, square meter of property, rent/square meter)
- Input financing data (equity percentage, debt (loan) -> auto calculation, interest & amortisation rate (of loan))
- Can change  property input data while set fields stays static (e.g. only change renter) and see the changes dynamically in chart 
- Can change  financing input data while set fields stays static (e.g. only change renter) and see the changes dynamically in chart

## Wireframes 
![https://drive.google.com/drive/folders/1bhyCE8T2a09YjVAyKo0H-rQgqKfK6On5](https://drive.google.com/drive/folders/1bhyCE8T2a09YjVAyKo0H-rQgqKfK6On5)

## Architecture and Technologies
This project will be implemented with the following technologies:
- JavaScript for calculation logic and data input
- D3 for graph visualisation
- Webpack to bundle js files

Besides the entry file there will be a two scripts involved:
- PropertyCalculator.js 
  This script will handle the logic for updating the necessary elements with the input data from the user and pass 
  the result to the graph
- financialStructure.js
  This script will handle the logic for updating the columns chart based on user input

## Implementation Timeline
 ### Day 1:
 Research about how to use D3 and think about logic
 
 ### Day 2:
 Set up the project structure (files) and implementing the calculation logic

 ### Day 3:
 Developing the charts

 ### Day 4: 
 Still developing the charts













