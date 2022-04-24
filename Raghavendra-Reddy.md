### Contributions
* Created a repository for the group to work with.
* Created a page rank project with java, which reads the pages from the web04 directory.

### Work
* Created a PageRank file name which reads the links on each page and finds the rank of the pages.
* There are two jobs created, the first job maps the pages to outgoing links with initial rank, sample data is as follows

`KV{java.md, java.md<1.0,[[voterName = README.md, Page rank = 1.0 ContributorVotes = 1]]>}`
`KV{python.md, python.md<1.0,[[voterName = README.md, Page rank = 1.0 ContributorVotes = 1]]>}`
`KV{readme.md, readme.md<1.0,[[voterName = go.md, Page rank = 1.0 ContributorVotes = 3], [voterName = java.md, Page rank = 1.0 ContributorVotes = 3], `
 `[voterName = python.md, Page rank = 1.0 ContributorVotes = 3]]>}`
`KV{go.md, go.md<1.0,[[voterName = README.md, Page rank = 1.0 ContributorVotes = 1]]>}`

* The second job mapper takes the voters from the first job and maps individually.

`KV{README.md, README.md<1.0,[voterName = go.md, Page rank = 1.0 ContributorVotes = 1]>}`
`KV{README.md, README.md<1.0,[voterName = python.md, Page rank = 1.0 ContributorVotes = 1]>}`
`KV{README.md, README.md<1.0,[voterName = java.md, Page rank = 1.0 ContributorVotes = 1]>}  `
`KV{go.md, go.md<1.0,[voterName = readme.md, Page rank = 1.0 ContributorVotes = 3]>}`
`KV{python.md, python.md<1.0,[voterName = readme.md, Page rank = 1.0 ContributorVotes = 3]>}`
`KV{java.md, java.md<1.0,[voterName = readme.md, Page rank = 1.0 ContributorVotes = 3]>}`

* Job 2 updater finds the page rank using the formula and the results are as follows:

`KV{README.md, README.md<2.7,[voterName = java.md, Page rank = 1.0 ContributorVotes = 1, voterName = python.md, Page rank = 1.0 ContributorVotes = 
1, voterName = go.md, Page rank = 1.0 ContributorVotes = 1]>}`
`KV{java.md, java.md<0.43333333333333335,[voterName = readme.md, Page rank = 1.0 ContributorVotes = 3]>}`
`KV{go.md, go.md<0.43333333333333335,[voterName = readme.md, Page rank = 1.0 ContributorVotes = 3]>}`
`KV{python.md, python.md<0.43333333333333335,[voterName = readme.md, Page rank = 1.0 ContributorVotes = 3]>}`
### Issues 
## Page Rank is not updating after multiple iterations of job2
Once the job2 is completed, the page rank values are not changing for the second iteration