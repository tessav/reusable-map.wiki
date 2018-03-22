## Proposed Timeline
| Week        | Tasks           | Deliverable  |
|:------------- |:------------- |:----- |
|   1-2    | <ul><li>Gather user requirements</li><li>Design the visualisation tool</li></ul> | <ol><li>Design research findings</li><li>Mockups</li><li>Requirements document</li></ol> |
|   3-5   | <ul><li>Develop 1st version of tool</li><li>Features: simple importing, viewing data and sharing</li><li>Start documentation / tests</li><li>Deploy, gather feedback</li></ul> | <ol><li>v1</li></ol> |
| 6-9 | <ul><li>Develop 2nd version of tool</li><li>Features: support different import file formats and sharing options</li><li>Features: feature filters, display key information on map, other interactions like time slider</li><li>Deploy, gather feedback</li></ul> |  <ol><li>v2</li><li>Feature extension ideas</li></ol>  |
| 9-end |   <ul><li>Implement feature extension ideas / backlog</li><li>Plan maintenance and feature roadmap</li></ul>   | <ol><li>Release</li><li>Feature roadmap</li></ol> |

## Approach
Aim to create a map visualisation tool that is:
* specific to humanitarian field data collection projects (substantially different from other tools like geojson.io) by focusing on OSM Tags visualization (icons etc) and key campaign information 
* simple to use and can potentially integrate with other HOTOSM tools / websites
* easily configured for common use cases (clear key stats for communicating results and showing impact)

## Technologies (TBC)
* ReactJS
* Mapbox GL 
* Github Gist integration 

## Feature Extension Ideas (TBC)
* Create a JSON editor like http://geojson.io/ to provide more control
* Integrate with Field Campaigner / HOT Export Tool
* To extend the tool and make it easy for saving / sharing / editing / indexing visualizations, could explore developing a backend  