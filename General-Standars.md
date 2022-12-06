This section will describe the general standards used in the project
 
## Paging
For the paging functionality, the system will use 2 parameters on the URL for paging. **page-number** and **page-size**. for those end-points used to search need to use paging to avoid getting too much data in a single process, and those parameters are required and have no default values. When the parameters **page-number** and **page-size** are no present the system Will throw a missed paging parameter error with bad request as HTTP status.

### Input
* **page-size** Request parameter used to indicate the page size you want to use. Required Parameter (NOT DEFAULT VALUE FOR THIS PARAMETER)
* **page-number** Request parameter used to indicate the page number you want to use. Required Parameter (NOT DEFAULT VALUE FOR THIS PARAMETER)

### Constraints 
* **page-size** allows 50 as max-value
* **page-size** allows 1 as min-value
* **page-number** allows 0 as min-value
* **page-number** There is no restriction for max-value
 