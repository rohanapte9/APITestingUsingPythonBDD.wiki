## APITestingUsingPythonBDD

This is a Python BDD Framework created to test the APIs provided by https://www.metaweather.com/api/.

The framework is created in such a way that there is a separate feature folder for every feature:
- Location Search (Currently implemented with 3 automated scenarios)
- Location (Will be implemented very soon)
- Location Day (Will be implemented very soon)
Manual Scenarios are present in `Task 2 All Scenarios.xlsx`

Each Feature folders have
- Feature File
- Glue Code (Implementation of the Steps)
- Test Data


### Dependencies
- Python 3
- All the modules mentioned in the requirements.txt

### How to Run
In order to run all the tests that are present currently out of the box, just run `python RunWithReports.py`

**Configurations:**
Tests can have customized tags in the feature file in order to create group of tests for specific purpose.
Modification Can be done in _RunWithReports.py_
`tagOptions = ' --tags=<tag_name> '`
to run all tests with a specific tag

### Reports
Reports are present in HTML and JSON format under reporting_folder_json_html