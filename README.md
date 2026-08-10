# onX agent driven API usage to build a route map

This unofficial report explains how an agent used the private API to make and edit an onX Backcountry route map.

The report explains:

- How tests matched one browser action to one API request.
- How read tests identified response structures.
- How each write test restored the initial values.
- Which endpoints and data models the tests found.
- Which private data the report omits.

This project does not contain account credentials, access tokens, cookies, or saved object IDs. The map owner approved the Olympics loop screenshots. These screenshots show its waypoints, public map geography, and route statistics. They do not show account identifiers or notes that contain IDs.

## Public page

<https://breeze4.github.io/onx-backcountry-api-notes/>

## Status

This report is independent and unofficial. The API is private and unsupported. It can change without notice. Review the applicable terms before you build an integration.
