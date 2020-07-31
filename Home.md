# The Capital Projects Database
The Capital Projects Database (CPDB), a data product produced by the New York City (NYC) Department of City Planning (DCP) Capital Planning division, captures key data points on potential, planned, and ongoing capital projects sponsored or managed by a capital agency in and around NYC.

Information reported in the Capital Commitment Plan published by the NYC Office of Management and Budget (OMB) three times per year is the foundation that CPDB is then built off of; therefore, only the capital projects that appear in the Capital Commitment Plan are reflected in CPDB. Other open data resources are also leveraged to map the capital projects.

CPDB supports the most comprehensive map of potential, planned, and ongoing capital projects taking place across NYC enabling Planners to better understand and communicate New York City’s capital project portfolio within and across particular agencies. This integrated but not exhaustive view provides a broad understanding of what projects are taking place within a certain area, and a starting point to discovering opportunities for strategic neighborhood planning.

## I. Overview

<table class="docutils">
<thead>
<tr>
<th align="center"></th>
<th></th>
</tr>
</thead>
<tbody>
<tr>
<td align="center">Dataset Name</td>
<td>"Capital Projects Database"</td>
</tr>
<tr>
<td align="center">Description</td>
<td>The Capital Projects Database (CPDB) captures key data points on, including spatial data, potential, planned, and ongoing capital projects reported in the Capital Commitment Plan published by the NYC Office of Management and Budget (OMB)</td>
</tr>
<tr>
<td align="center">Data format</td>
<td><a href="https://capitalplanning.nyc.gov/capitalprojects/explorer#13.62/40.7094/-74.0058">Webmap</a>, Shapefile: <a href="https://cartoprod.capitalplanning.nyc/user/cpp/api/v2/sql?skipfields=cartodb_id&amp;q=SELECT%20*%20FROM%20(SELECT%20a.the_geom,%20a.the_geom_webmercator,%20magency,%20magencyacro,%20description,%20totalcommit,%20b.maprojid,%20totalspend,%20sagencyacro,%20maxdate,%20mindate,%20projecttype%20FROM%20cpdb_dcpattributes_pts%20a%20LEFT%20JOIN%20cpdb_projects_combined%20b%20ON%20a.maprojid%20=%20b.maprojid)%20x&amp;format=shp&amp;filename=projects-points_complete_2017-09-15">Points</a> &amp; <a href="https://cartoprod.capitalplanning.nyc/user/cpp/api/v2/sql?skipfields=cartodb_id&amp;q=SELECT%20*%20FROM%20(SELECT%20a.the_geom,%20a.the_geom_webmercator,%20magency,%20magencyacro,%20description,%20totalcommit,%20b.maprojid,%20totalspend,%20sagencyacro,%20maxdate,%20mindate,%20projecttype%20FROM%20cpdb_dcpattributes_poly%20a%20LEFT%20JOIN%20cpdb_projects_combined%20b%20ON%20a.maprojid%20=%20b.maprojid)%20x&amp;format=shp&amp;filename=projects-polygons_complete_2017-09-15">Polygons</a>, GeoJSON: <a href="https://cartoprod.capitalplanning.nyc/user/cpp/api/v2/sql?skipfields=cartodb_id&amp;q=SELECT%20*%20FROM%20(SELECT%20a.the_geom,%20a.the_geom_webmercator,%20magency,%20magencyacro,%20description,%20totalcommit,%20b.maprojid,%20totalspend,%20sagencyacro,%20maxdate,%20mindate,%20projecttype%20FROM%20cpdb_dcpattributes_pts%20a%20LEFT%20JOIN%20cpdb_projects_combined%20b%20ON%20a.maprojid%20=%20b.maprojid)%20x&amp;format=geojson&amp;filename=projects-points_complete_2017-09-15">Points</a> &amp; <a href="https://cartoprod.capitalplanning.nyc/user/cpp/api/v2/sql?skipfields=cartodb_id&amp;q=SELECT%20*%20FROM%20(SELECT%20a.the_geom,%20a.the_geom_webmercator,%20magency,%20magencyacro,%20description,%20totalcommit,%20b.maprojid,%20totalspend,%20sagencyacro,%20maxdate,%20mindate,%20projecttype%20FROM%20cpdb_dcpattributes_poly%20a%20LEFT%20JOIN%20cpdb_projects_combined%20b%20ON%20a.maprojid%20=%20b.maprojid)%20x&amp;format=geojson&amp;filename=projects-polygons_complete_2017-09-15">Polygons</a>, <a href="https://cartoprod.capitalplanning.nyc/user/cpp/api/v2/sql?skipfields=cartodb_id&amp;q=SELECT%20*%20FROM%20cpdb_projects_combined&amp;format=csv&amp;filename=projects_complete_2017-09-15">CSV</a></td>
</tr>
<tr>
<td align="center">Projection</td>
<td>WGS84</td>
</tr>
<tr>
<td align="center">Date last updated</td>
<td>March 2020</td>
</tr>
<tr>
<td align="center">Capital Commitment Plan version</td>
<td>January 2020</td>
</tr>
</tbody>
</table>

## II. Limitations and Disclaimers
CPDB is only as good as the source data it extracts and aggregates; therefore, CPDB includes data on current and planned NYC capital projects reported in OMB's Capital Commitment Plan and it does not capture all historic, current, or future capital projects.

CPDB is not a project or financial management system. Data on project timeline may be incorrect and budgetary information may be incomplete since all monies committed to or spent on a project may not be captured. CPDB does capture planned commitments allocated to projects that may never come to fruition; these instances are most frequent for projects funded by discretionary funding sources, such as council member funding.

Currently, CPDB is the most comprehensive spatial data resource of current and planned City capital projects, but the spatial data are not 100% reliable, accurate, or exhaustive.

- The **map of capital projects is incomplete** because many capital projects could not be spatially referenced due to vague descriptions not including the name of a site.

- **Some projects are mapped incorrectly**. Some projects are geocoded to agency's headquarters rather than the site where the capital investment and construction is taking place. Other projects are mapped to the wrong site as a result of two places having the same name or similar names. Unfortunately, these records cannot be systematically verified and corrected.

Through user feedback we look to resolve these limitation over time.

> For more detailed information on a specific capital project please reach out to the respective managing or sponsor agency.

As a result of these limitations and inconsistencies, **CPDB should not be used for quantitative analyses**. CPDB should be used for planning coordination and information purposes only. If CPDB is used for any spatial analyses it is crucial to recognize that not all of the projects are spatially referenced, projects may be incorrectly spatially referenced, one project can span across many locations, and this database is not authoritatively comprehensive.

If you have any questions about or comments on these data please contact the NYC DCP Capital Planning team at CapitalPlanning_DL@planning.nyc.gov.