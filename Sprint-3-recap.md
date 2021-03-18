This is a recap of what we have done in Sprint 3. For the complete list of documents, visit the [home page](https://github.com/Talos10/SOEN390-team-9/wiki/home)
## Diagrams
### ER diagram
![ER Diagram](https://github.com/Talos10/SOEN390-team-9/blob/main/docs/Sprint%203%20documentation/ER%20diagram/ER_Diagram.png)

### Front-end components diagram
![Front-end Diagram](https://github.com/Talos10/SOEN390-team-9/blob/main/docs/Sprint%203%20documentation/Front-End.png)

### Back-end class diagram
![Back-end class diagram](https://github.com/Talos10/SOEN390-team-9/blob/main/docs/Sprint%203%20documentation/ERP%20Back-End.png)

### Use-case diagram
![Use-case diagram](https://github.com/Talos10/SOEN390-team-9/blob/main/docs/Sprint%203%20documentation/Use-Case-Diagram.png)

## Testing Plan
* Moved the CI/CD pipeline from Travis CI to github action
* There are 4 phases in the pipeline (Naming Convention, Linting, Build & Test, Deploy)
* Naming convention checks if the branch name and commit message follow the defined convention
* Linting checks for code format
* Build and Test builds the application and then tests it
* Deploy is triggered on push if there were changes in either the frontend or the backend
* Although we changed pipeline and added some checks, the Test Plan remains the same as we have not added new tests
* The test plan did not change from the last sprint you can find it [here](https://github.com/Talos10/SOEN390-team-9/blob/main/docs/Sprint%201%20documentation/Testing%20Plan.pdf)

### Test Coverage
* The results of this week's test coverage in the backend
![coverage results](https://github.com/Talos10/SOEN390-team-9/blob/main/docs/Sprint%203%20documentation/coverage-results.png)
* This gives a coverage of above 88% which is very similar to the last sprint.

## Release plan
At the start of Sprint 3, we planned to achieve the following Epics with respective story points:
* Orders/Manufacturing - 15 points
* Planning - 14 points
* Sales (backend logic) - 21 points
* Total: 50 points to complete

We finished the sprint with the following epics achieved:

* Orders/Manufacturing - 15 points
* Planning - 14 points
* Sales (backend logic) - 21 points
* Hosting - 2 points
* Total: 52 points completed

But we also resolved 9 bugs for a total of 10 points.

Sprint 3 total points: 62.

For Sprint 4, we plan to achieve the following Epics:

* Sales (Frontend) - 23 points
* Scheduling - 12 points
* Accounting - 11 points
* Total: 46 points to complete

And we also have bugs to fix, we will try to fix all bugs for this sprint 4 release.

### Roadmap
![Roadmap](https://github.com/Talos10/SOEN390-team-9/blob/main/docs/Sprint%203%20documentation/Roadmap_sprint3.png?raw=true)

## Mockups of Sprint 3

### Accounting
#### Accounting Main Page
![Accounting Main Page](https://github.com/Talos10/SOEN390-team-9/blob/main/docs/Sprint%203%20documentation/Mockups/Accounting/Accounting%20Main%20Page.png)

### Manufacturing
#### Create Order
![Create Order](https://github.com/Talos10/SOEN390-team-9/blob/main/docs/Sprint%203%20documentation/Mockups/Manufacturing/Create%20Order.png)
#### Manufacturing
![Manufacturing](https://github.com/Talos10/SOEN390-team-9/blob/main/docs/Sprint%203%20documentation/Mockups/Manufacturing/Manufacturing.png)
#### New Production
![New Production](https://github.com/Talos10/SOEN390-team-9/blob/main/docs/Sprint%203%20documentation/Mockups/Manufacturing/New%20Production.png)
#### Order Info
![Order Info](https://github.com/Talos10/SOEN390-team-9/blob/main/docs/Sprint%203%20documentation/Mockups/Manufacturing/Order%20Info.png)

### Planning
#### Planning page
![Planning page](https://github.com/Talos10/SOEN390-team-9/blob/main/docs/Sprint%203%20documentation/Mockups/Planning/Planning%20(Desktop).png)
#### Add Event
![Add Event](https://github.com/Talos10/SOEN390-team-9/blob/main/docs/Sprint%203%20documentation/Mockups/Planning/Planning%20-%20Add%20Event%20(Desktop).png)
#### Add Goal
![Add goal](https://github.com/Talos10/SOEN390-team-9/blob/main/docs/Sprint%203%20documentation/Mockups/Planning/Planning%20-%20Add%20Goal%20(Desktop).png)

### Sales
#### Create New Order without customer
![Create New Order without customer](https://github.com/Talos10/SOEN390-team-9/blob/main/docs/Sprint%203%20documentation/Mockups/Sales/Create%20New%20Order%20Page%20-%20without%20customer.png)
#### Create New Order
![Create New Order](https://github.com/Talos10/SOEN390-team-9/blob/main/docs/Sprint%203%20documentation/Mockups/Sales/Create%20New%20Order%20Page.png)
#### Customer Creation Page
![Customer Creation Page](https://github.com/Talos10/SOEN390-team-9/blob/main/docs/Sprint%203%20documentation/Mockups/Sales/Customer%20Creation%20Page.png)
#### Order Info Page
![Order Info Page](https://github.com/Talos10/SOEN390-team-9/blob/main/docs/Sprint%203%20documentation/Mockups/Sales/Order%20Info%20Page.png)
#### Sales Customer Page
![Sales Customer Page](https://github.com/Talos10/SOEN390-team-9/blob/main/docs/Sprint%203%20documentation/Mockups/Sales/Sales%20Customer%20Page.png)
#### Sales Main Page
![Sales Main Page](https://github.com/Talos10/SOEN390-team-9/blob/main/docs/Sprint%203%20documentation/Mockups/Sales/Sales%20Main%20Page.png)

### Scheduling
#### Scheduling main page 1
![Scheduling main page 1](https://github.com/Talos10/SOEN390-team-9/blob/main/docs/Sprint%203%20documentation/Mockups/Scheduling/Scheduling%20Main%20Page.png)
#### Scheduling main page 2
![Scheduling main page 2](https://github.com/Talos10/SOEN390-team-9/blob/main/docs/Sprint%203%20documentation/Mockups/Scheduling/Scheduling%20Main%20Page-1.png)
#### Machine Scheduling
![Machine Scheduling](https://github.com/Talos10/SOEN390-team-9/blob/main/docs/Sprint%203%20documentation/Mockups/Scheduling/Machine%20scheduling.png)

