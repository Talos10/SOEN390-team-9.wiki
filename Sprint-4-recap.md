This is a recap of what we have done in Sprint 4. For the complete list of documents, visit the [home page](https://github.com/Talos10/SOEN390-team-9/wiki/home)
## Diagrams
### ER diagram
![ER Diagram]()

### Front-end components diagram
![Front-end Diagram]()

### Back-end class diagram
![Back-end class diagram]()

### Use-case diagram
![Use-case diagram]()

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

For Sprint 5, we plan to finish the whole backlog:

* 1 ![feature](https://app.zenhub.com/workspaces/soen-390-team9-600f2cb8e89bfd001808bc56/issues/talos10/soen390-team-9/168)  - 3 points
* 1 ![bug](https://app.zenhub.com/workspaces/soen-390-team9-600f2cb8e89bfd001808bc56/issues/talos10/soen390-team-9/170)- 1 point




