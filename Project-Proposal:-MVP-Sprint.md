When is done (Goal):
* The minimum viable product (MVP) is established, tested, and confirmed functional
* The proposed MVP is released to the production environment
* A clear system and process of feedback and issue reporting is established

Problem: 
The Northern Colorado Volunteers of America (VOA) does not have a system to easily match volunteers with volunteer opportunities. Currently, matching is done through tribal knowledge among VOA staff. An existing database maintained by VOA does contain existing volunteer partners, volunteer opportunities, and past volunteers but does not provide matching by interests and skills.

The inability, in the existing software, to quickly match volunteers with volunteer opportunities leads to longer cycles of partnering requested volunteers with volunteer opportunities. The organization also appears to be missing out on the possible opportunity of establishing further repeated relationships with volunteers and partners.

Proposed Solution: 
To provide a better method of matching volunteer opportunities with relevant volunteers, Code for Fort Collins will develop a freely licensed application that provides better collection of useful volunteer opportunities and volunteer data, a method of relating interests and skills between volunteers, opportunities, and volunteer partners, and a more extendible solution. 

As a minimum viable product, the initial release of the application will provide:
* A form for entering new volunteer partners and the partners’ identifiable data
* A list view of all volunteer partners which can be searched, filtered, and sorted
* A volunteer partner view that lists available partner data, for each partner
* A form for entering volunteer opportunities, associated with a partner, and the identifiable data for that opportunity
* A list view of all volunteer opportunities which can be searched, filtered, and sorted
* A volunteer opportunity view that lists available volunteer opportunity data, for each opportunity
* A secure user login page
* A system of managing user accounts
* A simple intuitive user interface
* Application settings to define an organization name
* An application structure that will encourage other organizations to adopt the application
* A method of importing existing data from a preformatted csv or json file

This solution with be further defined, not extended, in the backlog of user stories once the proposal is confirmed. A future sprint will define the collection and views of volunteers, and will not be completed in the MVP sprint.

Benefits:
* Speed up cycles of matching volunteer partners with relevant volunteers.
* Capture additional information on partners, volunteer opportunities, and volunteers to better match relevant volunteers with volunteer opportunities.

Obstacles and Risks:
* A production server is not yet established. This could lead to delay of the final stage of the sprint to release the application to production. The production server should be established early in the sprint to minimize this risk.
* Long term maintenance of the production application will need to be established. Otherwise, the application could quickly become out of date with upstream software dependencies, leading to security concerns. Establishing a maintainer of the production server and application with defined maintenance procedures will minimize this risk.
* The pre-existing software and database will have to be maintained alongside the new application. This will require double entry of data and could lead to fatigue and disinterest in entering data into the new application. If possible, a method of bulk entry of data into the existing database would lessen the resources required for this redundancy. Otherwise, a possible long-term future consideration would be ending use of the existing software with a complete replacement with the new application.

Additional Note:
The application and all source code and assets will be copyrighted and licensed freely by Code for Fort Collins. This will encourage use of the application by other volunteer organizations and encourage additional development resources from the FOSS community.

Schedule Overview:
The MVP sprint is expected to last six weeks from start of development to release to production.

Future Sprint Considerations:
* Define the collection and views of volunteers
* Provide suggested volunteers on opportunity view
* Provide suggested opportunities on volunteer view
* Auto-populate volunteer entries from public web form

