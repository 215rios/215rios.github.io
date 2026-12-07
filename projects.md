---
title: Projects
nav_order: 3
---

<div class="nav-pills">
  <a href="./">Home</a>
  <a href="about">About Me</a>
  <a href="projects">Projects</a>
  <a href="contact">Contact</a>
</div>

# 🗺️ GIS & Spatial Analysis Projects

A curated showcase of spatial modeling, environmental risk mapping, and cartographic design projects.

<div class="map-showcase">
  <div class="map-header">
    <span class="map-number">01</span>
    <div>
      <h2>Populations Most at Risk for Toxic Tap Water Exposure in Flint, Michigan</h2>
      <p class="map-subtitle">Multi-Criteria Proximity & Environmental Justice Overlay • ArcGIS Pro</p>
    </div>
  </div>

  <div class="map-frame">
    <a href="/assets/images/flint-water-risk.jpg" target="_blank" title="Click to view full resolution">
      <img src="/assets/images/flint-water-risk.jpg" alt="Map showing populations most at risk for toxic tap water exposure in Flint, Michigan">
    </a>
    <p class="map-caption">Click map to inspect full-resolution layout • Data: EPA TRI, City of Flint, State of Michigan GIS</p>
  </div>

  <div class="map-details">
    <h3>The Story & Spatial Problem</h3>
    <p>
      During the Flint water crisis, residents faced severe public health risks from aging lead service lines and industrial river contamination, creating an urgent need to pinpoint where these hazards overlapped. To identify the most vulnerable neighborhoods, I integrated EPA Toxic Release Inventory (TRI) records, municipal water service line inventories, hydrography, and city ward boundaries into a unified spatial risk model. By isolating facilities with high water pollution releases alongside confirmed lead service lines, I generated dissolved proximity buffers of ~0.3 miles around rivers and high-risk industrial facilities, and ~0.2 miles around lead lines and intersected them to isolate zones of compounding exposure. Overlaying these high-risk zones with city council boundaries revealed that <strong>Wards 5, 6, 7, and 8</strong> experience the greatest concentrated vulnerability along the Flint River corridor. This spatial analysis provides local officials and public health advocates with clear, ward-level evidence to prioritize infrastructure replacement and community outreach.
    </p>

    <h3>GIS Tools & Skills Used</h3>
    <ul class="skills-list">
      <li><strong>Coordinate System Projection:</strong> Projected multi-source datasets into <code>NAD 1983 HARN StatePlane Michigan South (Feet)</code> for accurate distance analysis.</li>
      <li><strong>Tabular Joins & Attribute Queries:</strong> Joined EPA TRI facility records with water pollution data and isolated high-release sites (<code>Water_Poll &gt; 19,000</code>) and confirmed lead service lines.</li>
      <li><strong>Proximity Buffering:</strong> Generated dissolved 0.3-mile buffers around rivers and high-risk TRI facilities, and 0.2-mile buffers around lead service lines.</li>
      <li><strong>Spatial Overlay (Intersect & Clip):</strong> Intersected hazard buffers to isolate compounding risk zones and overlaid results with Flint city council ward boundaries.</li>
      <li><strong>Cartographic Layout Design:</strong> Designed a clear visual hierarchy highlighting high-risk clusters with a custom legend, scale bar, north arrow, and data citations.</li>
    </ul>

    <div class="tag-row">
      <span class="tag">ArcGIS Pro</span>
      <span class="tag">Multi-Criteria Overlay</span>
      <span class="tag">Proximity Buffers</span>
      <span class="tag">Attribute Queries</span>
      <span class="tag">Environmental Justice</span>
    </div>
  </div>
</div>

<div class="map-showcase">
  <div class="map-header">
    <span class="map-number">02</span>
    <div>
      <h2>Spatial Patterns of Violent Crime & Short-Term Rental Activity in Chicago</h2>
      <p class="map-subtitle">Spatial Aggregation, Area Normalization & Choropleth Mapping • ArcGIS Pro</p>
    </div>
  </div>

  <div class="map-grid-2">
    <div class="map-frame">
      <a href="/assets/images/chicago-homicide-density.jpg" target="_blank" title="Click to view full resolution">
        <img src="/assets/images/chicago-homicide-density.jpg" alt="Choropleth map showing homicide density per square mile by Chicago police district">
      </a>
      <p class="map-caption">Homicide Density (per sq. mile) • Click to enlarge</p>
    </div>

    <div class="map-frame">
      <a href="/assets/images/chicago-airbnb-density.jpg" target="_blank" title="Click to view full resolution">
        <img src="/assets/images/chicago-airbnb-density.jpg" alt="Choropleth map showing Airbnb review density per square mile by Chicago police district">
      </a>
      <p class="map-caption">Airbnb Review Density (per sq. mile) • Click to enlarge</p>
    </div>
  </div>

  <div class="map-details">
    <h3>The Story & Spatial Problem</h3>
    <p>
      Understanding how urban safety and short-term tourism activity distribute across a major city requires normalizing raw incident and listing data so districts of varying sizes can be compared fairly. To evaluate these patterns across Chicago’s police districts, I integrated municipal crime records, Airbnb listing data, and police district boundaries into a common projected coordinate system and filtered out misgeocoded points and non-homicide offenses. Using spatial joins and summary statistics, I aggregated homicide counts, total Airbnb reviews, and mean listing prices per district, then normalized those totals by district area (square miles). The resulting side-by-side choropleth maps reveal a stark geographic divergence: Airbnb review density concentrates heavily along the North Side and downtown lakefront corridor (up to 173.3 reviews per sq. mile), whereas homicide density clusters sharply in West and South Side districts (up to 10.22 incidents per sq. mile). Visualizing these contrasting spatial footprints equips urban planners and community stakeholders with clear, neighborhood-level context on uneven urban investment and public safety needs.
    </p>

    <h3>GIS Tools & Skills Used</h3>
    <ul class="skills-list">
      <li><strong>Coordinate System Projection & Data Cleaning:</strong> Reprojected crime, Airbnb, and district layers to <code>NAD 1983 UTM Zone 16N</code> and applied a Definition Query (<code>PRIMARY_DE LIKE 'HOMICIDE%'</code>) while removing misgeocoded points.</li>
      <li><strong>Spatial Joins & Summary Statistics:</strong> Aggregated point-level homicide incidents, cumulative Airbnb review counts, and mean nightly prices into police district polygons.</li>
      <li><strong>Area Normalization (<code>Calculate Geometry</code> & <code>Calculate Field</code>):</strong> Computed district areas in square miles and derived standardized homicide and Airbnb review densities per square mile.</li>
      <li><strong>Comparative Choropleth Cartography:</strong> Designed paired thematic maps with distinct sequential color ramps, consistent scale bars, and clear legends to highlight spatial contrast across districts.</li>
    </ul>

    <div class="tag-row">
      <span class="tag">ArcGIS Pro</span>
      <span class="tag">Spatial Join</span>
      <span class="tag">Choropleth Mapping</span>
      <span class="tag">Data Normalization</span>
      <span class="tag">Urban Spatial Analysis</span>
    </div>
  </div>
</div>

<div class="map-showcase">
  <div class="map-header">
    <span class="map-number">03</span>
    <div>
      <h2>Site Suitability Analysis for Healthy Food Retail in Philadelphia</h2>
      <p class="map-subtitle">Boolean Vector Overlay, Transit Equity & Parcel Evaluation • ArcGIS Pro</p>
    </div>
  </div>

  <div class="map-grid-2">
    <div class="map-frame">
      <a href="/assets/images/philly-food-methodology.jpg" target="_blank" title="Click to view full resolution">
        <img src="/assets/images/philly-food-methodology.jpg" alt="Map illustrating spatial methodology and buffer overlays for healthy food retail in Philadelphia">
      </a>
      <p class="map-caption">Methodology & Input Overlays • Click to enlarge</p>
    </div>

    <div class="map-frame">
      <a href="/assets/images/philly-food-suitability.jpg" target="_blank" title="Click to view full resolution">
        <img src="/assets/images/philly-food-suitability.jpg" alt="Map showing recommended candidate site for healthy food retail within Philadelphia Empowerment Zone">
      </a>
      <p class="map-caption">Recommended Site (9,568,000 sq. ft.) • Click to enlarge</p>
    </div>
  </div>

  <div class="map-details">
    <h3>The Story & Spatial Problem</h3>
    <p>
      Expanding access to fresh, affordable groceries in underserved urban neighborhoods requires balancing transit accessibility, targeted economic incentives, and local market saturation. To identify the optimal site for a new healthy food retail store in Philadelphia, I built a multi-criteria vector suitability model requiring candidate zones to lie inside a designated Philadelphia Empowerment Zone, fall within 2,000 feet of a SEPTA Subway or Regional Rail station, and remain at least 1,200 feet away from existing Healthy Corner Stores and Farmers Markets. By combining dissolved transit buffers via <code>Union</code>, intersecting them with Empowerment Zone boundaries, and applying <code>Erase</code> to remove saturated retail zones, I isolated all qualifying candidate areas. Splitting multipart polygons into standalone parcels and calculating contiguous square footage pinpointed a prime <strong>9,568,000 sq. ft.</strong> recommended development zone in North Philadelphia. This workflow gives city planners and community developers a replicable, data-driven blueprint for equitable commercial investment.
    </p>

    <h3>GIS Tools & Skills Used</h3>
    <ul class="skills-list">
      <li><strong>Coordinate System Projection:</strong> Projected transit, retail, census tract, and Empowerment Zone datasets into <code>NAD 1983 StatePlane Pennsylvania South FIPS 3702 (US Feet)</code> for exact foot-based buffering.</li>
      <li><strong>Proximity Buffering & <code>Union</code>:</strong> Created dissolved 2,000-foot transit buffers around SEPTA Subway and Regional Rail stations and 1,200-foot exclusion buffers around existing healthy food outlets.</li>
      <li><strong>Boolean Vector Overlays (<code>Intersect</code> & <code>Erase</code>):</strong> Intersected transit zones with Philadelphia Empowerment Zones to define inclusive areas, then subtracted existing retail buffers using <code>Erase</code>.</li>
      <li><strong><code>Multipart to Singlepart</code> & Geometry Calculation:</strong> Separated multi-polygon outputs into individual candidate parcels and calculated contiguous area in square feet to rank top sites.</li>
      <li><strong>Two-Stage Cartographic Storytelling:</strong> Paired a citywide methodology map showing all spatial criteria with a zoomed-in site suitability map highlighting the recommended parcel.</li>
    </ul>

    <div class="tag-row">
      <span class="tag">ArcGIS Pro</span>
      <span class="tag">Site Suitability</span>
      <span class="tag">Vector Overlay (Intersect / Erase)</span>
      <span class="tag">Transit Equity</span>
      <span class="tag">Philadelphia GIS</span>
    </div>
  </div>
</div>
