### Folder paths
Should match the links followed to arrive at a page  
For example, to reach the film fest page you click on student activities, then click on film fest; So the folder path is /student-activities/film-fest/

### Time/Date
When using dates, follow ISO:8601 (YYYY-MM-DD) for internal files names. For readability,use dd mmm (yyyy). E.g. 1 Jan 2014  
Specify the year where possible  
When using time, use 24h clock times followed by "h" (Preferred) OR include AM/PM  
DO NOT use 12h time without including AM/PM  
Correct: 1800h, 600h, 6:00h, 6:00AM, 6:00PM  
Incorrect: 18:00, 1800PM, 6:00, etc.

### Headers and text
Use h2 as the page header, and h3 as the section headers.
Only use section headers if there are actually more than two separate sections on the page that require a header. If it is at all unclear on which page the user is, then include a page header.
Pages do not need headers if they display a document which itself already contains a header.  
Links to external websites should be marked as such, and should not open in a new window/tab.

### Content sliders
Importing a pdf within the content slider causes extreme lag and layout issues.  
So don't

### Navigation
Four levels of navigation exist within the website
#### Areas:
These divide information based on type of information. These areas will be static.
#### Categories:
These subdivide the area. Categories should naturally describe organizational units within the parent area (individual departments, clubs, events). There is no theoretical limit on how many categories can be listed here, but in practice more than 12 should indicate that the parent area can and should be split.
#### Sub-categories:
If several categories are closely related, they can be implemented as sub-categories. A category should have only 3-7 items; anything more indicates that the parent category is too broad and should be split.
#### Page
#### Tabs within pages:
Should generally only be used as the last level of navigation (i.e. if sub-categories have already been used to navigate to this page). Also, the documents should be closely related; if not, sub-categories should again be used instead. A rule of thumb for determining whether tabs are appropriate is that the user may wish to switch back and forth between the documents - e.g. schedules for four periods.

This navigation translates to the interface as follows:
#### Top navigation bar:
Contains all areas
#### Left navigation bar (area menu):
Contains categories specific to the current area. Sub-categories appear when hovering over categories in left navigation bar.
#### Pages:
for each category or sub-category, exactly one page should exist. There should be no navigation between pages that do not use the top or left navigation bars.
#### Tabs within a page:  
The contents of a tab should not be a duplicate of a separate page