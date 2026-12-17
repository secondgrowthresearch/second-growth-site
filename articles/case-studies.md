# Case Studies

## California's Central Valley: the first case study

Second Growth's first body of research documents more than fifty years of commodity agriculture consolidation in California's Central Valley, and what it has meant for the people who did the work of growing and processing it. We're starting with four counties — **Kings, Fresno, Tulare, and Stanislaus** — where that pattern is long-running and well documented. Each case study below documents what happened at a specific plant; it does not by itself show whether that closure moved the county's broader economy — see [Measuring Closures](synthetic-control.md) for a direct statistical check on two of them, and what we found.

### Start here: the whole picture, one map

This research actually runs on two different geographies — county lines for the economic data, groundwater subbasins for the water data, because water doesn't follow county lines. Switch between them below before reading the section-by-section detail that follows.

<script src="https://cdn.jsdelivr.net/npm/d3@7/dist/d3.min.js"></script>
<div class="chart" id="explorer-chart">
  <p class="chart-title" id="explorer-title">Food manufacturing dependence, by county</p>
  <p class="chart-subtitle" id="explorer-subtitle">Employment SDI vs. the U.S. benchmark, 2025</p>

  <div class="layer-toggle" role="group" aria-label="Choose the map's base geography">
    <button type="button" class="layer-toggle-btn active" data-base="county">County boundaries</button>
    <button type="button" class="layer-toggle-btn" data-base="subbasin">Groundwater subbasins</button>
  </div>

  <div class="layer-toggle" role="group" aria-label="Choose which factor the map shows" id="explorer-county-layers">
    <button type="button" class="layer-toggle-btn active" data-layer="sdi">Food-processing dependence (SDI)</button>
    <button type="button" class="layer-toggle-btn" data-layer="unemployment">Unemployment rate</button>
  </div>
  <div class="layer-toggle" role="group" aria-label="Choose which groundwater measure the map shows" id="explorer-subbasin-layers" style="display:none">
    <button type="button" class="layer-toggle-btn active" data-layer="depth">Depth to groundwater (by year)</button>
    <button type="button" class="layer-toggle-btn" data-layer="change">Change since 2015</button>
  </div>
  <div class="time-slider" id="explorer-time-slider" style="display:none">
    <label for="explorer-year-range">Year: <strong id="explorer-year-label">2026</strong></label>
    <input type="range" id="explorer-year-range" min="1950" max="2026" step="1" value="2026">
    <div class="time-slider-ends"><span>1950</span><span>2026</span></div>
  </div>
  <label class="explorer-marker-toggle">
    <input type="checkbox" id="explorer-marker-checkbox" checked>
    Show closure &amp; photo locations
  </label>

  <div id="explorer-svg-container" style="min-height:360px; position:relative;">
    <div class="map-zoom-controls">
      <button type="button" class="map-zoom-btn" data-zoom="in" aria-label="Zoom in">+</button>
      <button type="button" class="map-zoom-btn" data-zoom="out" aria-label="Zoom out">&minus;</button>
      <button type="button" class="map-zoom-btn map-zoom-reset" data-zoom="reset" aria-label="Reset zoom">Reset</button>
    </div>
    <div id="explorer-locator-container" class="map-locator" style="display:none">
      <div id="explorer-locator-svg"></div>
      <p class="map-locator-caption">Where this sits in California</p>
    </div>
  </div>
  <div class="chart-legend map-legend" id="explorer-legend"></div>
  <div class="tl-detail" id="explorer-detail">
    <p class="tl-detail-empty">Click a county or subbasin for its full detail, or a marker for what happened at that specific location.</p>
  </div>
  <details class="chart-table-toggle">
    <summary>View as table (both geographies)</summary>
    <table>
      <thead><tr><th>Geography</th><th>Area</th><th>SDI (2025)</th><th>Unemployment (Aug 2026)</th><th>Groundwater depth (2026)</th><th>Change since 2015</th></tr></thead>
      <tbody>
        <tr><td>County</td><td>Kings</td><td>0.150</td><td>8.5%</td><td>—</td><td>—</td></tr>
        <tr><td>County</td><td>Fresno</td><td>0.094</td><td>7.8%</td><td>—</td><td>—</td></tr>
        <tr><td>County</td><td>Tulare</td><td>0.116</td><td>10.4%</td><td>—</td><td>—</td></tr>
        <tr><td>County</td><td>Stanislaus</td><td>0.200</td><td>7.0%</td><td>—</td><td>—</td></tr>
        <tr><td>Subbasin</td><td>Kings Subbasin</td><td>—</td><td>—</td><td>131.4 ft</td><td>−11.2 ft</td></tr>
        <tr><td>Subbasin</td><td>Tulare Lake Subbasin</td><td>—</td><td>—</td><td>173.2 ft</td><td>−2.6 ft</td></tr>
      </tbody>
    </table>
    <p class="chart-source">Counties and subbasins are genuinely different geographies, not a single table pivoted two ways — see the "—" cells above. Kings County alone spans both the Kings and Tulare Lake groundwater subbasins.</p>
  </details>
  <div class="research-note">
  <span class="research-note-label">A note on the unemployment layer</span>
  Central Valley unemployment has a real, large seasonal cycle tied to harvest timing — in an agriculture-dependent county, unemployment typically runs lowest during peak harvest and rises in the off-season. The August 2026 figures shown by that layer are not seasonally adjusted, and August sits inside most of these counties' active harvest window, so the cross-county differences it shows are partly a snapshot of where each county's harvest calendar happened to be that month, not purely a stable, year-round difference in labor-market health. BLS doesn't publish a seasonally adjusted series at the county level, which is why we show the raw rate rather than imply a precision the data doesn't have.
  </div>
  <p class="chart-source" id="explorer-source">County and state boundaries: U.S. Census Bureau via us-atlas. Terrain: Natural Earth 1:50m Gray Earth. SDI: Second Growth calculation, see <a href="methodology.md">Methodology</a>.</p>
</div>
<script>
(function () {
  var countyLayers = {
    sdi: {
      title: "Food manufacturing dependence, by county",
      subtitle: "Employment SDI vs. the U.S. benchmark, 2025, real trade adjustment applied",
      byKey: {
        "06031": {name: "Kings", value: 0.150, note: "Hanford closure"},
        "06019": {name: "Fresno", value: 0.094, note: null},
        "06107": {name: "Tulare", value: 0.116, note: null},
        "06099": {name: "Stanislaus", value: 0.200, note: "Modesto/Hughson closure"}
      },
      diverging: false,
      // Green family, matching the-index.md's SDI county map -- the same
      // metric should use the same ramp everywhere it appears.
      ramp: ["#e4ead6", "#a8c489", "#4f8534", "#2f5c1f", "#17370c"],
      domain: [0.09, 0.22],
      format: function (v) { return v.toFixed(3); },
      tooltipLabel: "Employment SDI",
      legendLow: "Lower dependence",
      legendHigh: "Higher dependence",
      source: 'County and state boundaries: U.S. Census Bureau via us-atlas. Terrain: Natural Earth 1:50m Gray Earth. SDI: Second Growth calculation, see <a href="methodology.md">Methodology</a>.'
    },
    unemployment: {
      title: "Unemployment rate, by county",
      subtitle: "August 2026, not seasonally adjusted (Central Valley unemployment has a real seasonal cycle — see note below)",
      byKey: {
        "06031": {name: "Kings", value: 8.5, note: null},
        "06019": {name: "Fresno", value: 7.8, note: null},
        "06107": {name: "Tulare", value: 10.4, note: null},
        "06099": {name: "Stanislaus", value: 7.0, note: null}
      },
      diverging: false,
      ramp: ["#e3f3f7", "#a9d6e2", "#0e86a8", "#0a5c73", "#053542"],
      domain: [6, 11],
      format: function (v) { return v.toFixed(1) + "%"; },
      tooltipLabel: "Unemployment rate",
      legendLow: "Lower unemployment",
      legendHigh: "Higher unemployment",
      source: 'County and state boundaries: U.S. Census Bureau via us-atlas. Terrain: Natural Earth 1:50m Gray Earth. Unemployment: BLS Local Area Unemployment Statistics, see <a href="data.md">Data</a>. Not seasonally adjusted.'
    }
  };

  var subbasinLayers = {
    depth: {
      title: "Depth to groundwater, by subbasin",
      subtitle: "Annual average, by year selected below",
      byKey: {
        "5-022.08": {name: "Kings Subbasin", note: "Hanford", value: 131.4},
        "5-022.12": {name: "Tulare Lake Subbasin", note: "Corcoran", value: 173.2}
      },
      diverging: false,
      ramp: ["#f9ecd2", "#e8c87a", "#c9960f", "#9a7108", "#6b4e05"],
      domain: [30, 235],
      format: function (v) { return v.toFixed(1) + " ft"; },
      tooltipLabel: "Depth to groundwater",
      legendLow: "Shallower",
      legendHigh: "Deeper",
      source: 'Subbasin boundaries: DWR Bulletin 118, via CA GIS open-data portal. County lines shown for reference: U.S. Census Bureau via us-atlas. Terrain: Natural Earth 1:50m Gray Earth. Groundwater: DWR periodic groundwater level measurements, annual average by well. See <a href="data.md">Data</a>.'
    },
    change: {
      title: "Change in groundwater depth since 2015, by subbasin",
      subtitle: "Paired per-well comparison, 2015 vs. most recent reading since 2023 — negative = shallower = recovery",
      byKey: {
        "5-022.08": {name: "Kings Subbasin", note: "Hanford", value: -11.2},
        "5-022.12": {name: "Tulare Lake Subbasin", note: "Corcoran", value: -2.6}
      },
      diverging: true,
      ramp: ["#7a2415", "#c23b1f", "#ece6d6", "#0e86a8", "#0a5c73"],
      domain: [-15, 15],
      format: function (v) { return (v > 0 ? "+" : "−") + Math.abs(v).toFixed(1) + " ft"; },
      tooltipLabel: "Change since 2015",
      legendLow: "Decline (deeper)",
      legendHigh: "Recovery (shallower)",
      source: 'Subbasin boundaries: DWR Bulletin 118, via CA GIS open-data portal. County lines shown for reference: U.S. Census Bureau via us-atlas. Terrain: Natural Earth 1:50m Gray Earth. Groundwater: DWR periodic groundwater level measurements, paired per-well comparison. See <a href="data.md">Data</a>.'
    }
  };

  // Point markers: real closure/historical-photo locations within the four
  // counties this map actually depicts. Deliberately excludes timeline
  // events with no specific in-area location (Tri Valley Growers was
  // headquartered in San Ramon, outside this map; SGMA is a statewide law,
  // not a place; Del Monte's Chapter 11 filing isn't tied to one site) --
  // not forcing a fake pin rather than leaving them off. Coordinates are
  // standard city-center points, not sourced to a specific dataset -- fine
  // at this map's scale (county/subbasin level), not claimed as precise.
  var markers = [
    {
      name: "Hanford", lon: -119.6457, lat: 36.3274, bases: ["county", "subbasin"],
      county: "06031", subbasin: "5-022.08",
      events: [
        {label: "2023 — Lacey Milling Co. closes, Hanford, Kings County; founded 1887, the longest-running facility in this record", sourcing: "Hanford Sentinel, confirmed directly, plus the paper's own 1887-2023 historical archive.", page: "case-studies/kings-2023-lacey-milling-hanford.html"},
        {label: "2025 — Del Monte closes Hanford tomato plant, Kings County; 378–500+ jobs", sourcing: "WARN filing plus local/trade-press reporting.", page: "case-studies/kings-2024-del-monte-hanford.html"}
      ],
      photos: []
    },
    {
      name: "Corcoran", lon: -119.5604, lat: 36.0980, bases: ["county", "subbasin"],
      county: "06031", subbasin: "5-022.12",
      events: [],
      photos: [
        {id: "photo-corcoran-picket-line", label: "Photo: 1933 cotton strike picket line"},
        {id: "photo-corcoran-housing-sjv", label: "Photo: company housing, 1936"},
        {id: "photo-corcoran-housing-kings", label: "Photo: company housing, 1936 (Kings County section)"}
      ]
    },
    {
      name: "Firebaugh", lon: -120.4569, lat: 36.8597, bases: ["county"],
      county: "06019", subbasin: null,
      events: [{label: "2024 — Olam/OFI closes Firebaugh plant (dried onion/parsley), western Fresno County; 275 jobs", sourcing: "WARN filing plus local/trade-press reporting.", page: "case-studies/fresno-2024-ofi-firebaugh.html"}],
      photos: []
    },
    {
      name: "Helm", lon: -120.0924, lat: 36.4874, bases: ["county"],
      county: "06019", subbasin: null,
      events: [{label: "2016 — ConAgra closes its Hunt-Wesson plant in Helm, Fresno County; 102 jobs", sourcing: "Trade-press reporting on the company's state WARN filing, not independently verified.", page: "case-studies/fresno-2016-conagra-helm.html"}],
      photos: []
    },
    {
      name: "Lemoore", lon: -119.7811, lat: 36.3002, bases: ["county"],
      county: "06031", subbasin: null,
      events: [
        {label: "2020 — Olam closes Lemoore tomato plant, Kings County; 567 jobs", sourcing: "WARN filing, confirmed directly against the official state WARN report.", page: "case-studies/kings-2020-olam-lemoore.html"},
        {label: "2025–26 — Leprino Foods closes Lemoore East mozzarella plant, Kings County; 368 jobs", sourcing: "WARN filings, confirmed directly against the official state WARN report.", page: "case-studies/kings-2025-leprino-lemoore.html"}
      ],
      photos: []
    },
    {
      name: "Modesto/Hughson", lon: -120.9969, lat: 37.6391, bases: ["county"],
      county: "06099", subbasin: null,
      events: [
        {label: "2012 — Dawn Foods closes its Modesto bakeries, Stanislaus County; 265 jobs", sourcing: "Secondary WARN tracker, not independently verified; trade-press and local-news reporting.", page: "case-studies/stanislaus-2012-dawn-foods-modesto.html"},
        {label: "2024 — Tropicale Foods closes Modesto ice-cream plant, Stanislaus County; 168–290 jobs", sourcing: "WARN filing, confirmed directly against the official state WARN report, plus local/national news coverage.", page: "case-studies/stanislaus-2024-tropicale-foods-modesto.html"},
        {label: "2024 — Reyes Coca-Cola Bottling closes Modesto facility, Stanislaus County; 101 jobs", sourcing: "WARN filing, confirmed directly against the official state WARN report.", page: "case-studies/stanislaus-2024-reyes-coca-cola-modesto.html"},
        {label: "2026 — Del Monte closes Modesto/Hughson canneries, Stanislaus County; 765 jobs", sourcing: "Multiple independent news outlets, federal aid records.", page: "case-studies/stanislaus-2026-del-monte-modesto-hughson.html"}
      ],
      photos: []
    },
    {
      name: "Patterson", lon: -121.1297, lat: 37.4716, bases: ["county"],
      county: "06099", subbasin: null,
      events: [{label: "2012 — Patterson Vegetable Company closes, Stanislaus County; 1,015 jobs (WARN total)", sourcing: "Secondary WARN tracker, not independently verified; local-news reporting.", page: "case-studies/stanislaus-2012-patterson-vegetable.html"}],
      photos: []
    },
    {
      name: "Turlock", lon: -120.8466, lat: 37.4947, bases: ["county"],
      county: "06099", subbasin: null,
      events: [{label: "2025 — Foster Farms ends fresh-turkey operations, Turlock, Stanislaus County; 478–519 jobs", sourcing: "WARN filing, confirmed directly against the official state WARN report, plus trade-press reporting.", page: "case-studies/stanislaus-2025-foster-farms-turlock.html"}],
      photos: []
    },
    {
      name: "Tulare", lon: -119.3473, lat: 36.2077, bases: ["county"],
      county: "06107", subbasin: null,
      events: [{label: "2010 — Land O'Lakes closes its Tulare cheese plant, Tulare County; 80 jobs", sourcing: "Secondary WARN tracker, not independently verified; trade-press reporting.", page: "case-studies/tulare-2010-land-olakes-tulare.html"}],
      photos: []
    },
    {
      name: "Cutler", lon: -119.2890, lat: 36.5241, bases: ["county"],
      county: "06107", subbasin: null,
      events: [{label: "2024 — Prima Wawona closes its Cutler packing house, Tulare County; 5,411 jobs company-wide", sourcing: "Extensive news coverage and company statements; no official WARN filing found in this project's archive.", page: "case-studies/tulare-2024-prima-wawona-cutler.html"}],
      photos: []
    }
  ];

  // Full 1990-2025 Employment SDI series per county, US benchmark -- same
  // verified data as the 4-county comparison chart on The Index page
  // (methodology/output/*_county_naics311_sdi.csv). Tulare's 2019 omitted:
  // confirmed data-pipeline artifact, see that chart's own documentation
  // and methodology/README.md for the full writeup.
  var countySdiSeries = {
    "06031": {1990:0.0701,1991:0.1067,1992:0.0796,1993:0.0813,1994:0.0812,1995:0.0828,1996:0.0805,1997:0.0855,1998:0.086,1999:0.1056,2000:0.0984,2001:0.103,2002:0.1186,2003:0.1701,2004:0.1855,2005:0.1802,2006:0.1751,2007:0.1367,2008:0.1803,2009:0.1569,2010:0.1631,2011:0.1757,2012:0.1811,2013:0.1811,2014:0.1768,2015:0.2114,2016:0.2048,2017:0.4187,2018:0.4059,2019:0.3976,2020:0.4016,2021:0.3901,2022:0.2095,2023:0.1827,2024:0.1889,2025:0.1529},
    "06019": {1990:0.0861,1991:0.0962,1992:0.0897,1993:0.0852,1994:0.0868,1995:0.0949,1996:0.0847,1997:0.0929,1998:0.0925,1999:0.0919,2000:0.0975,2001:0.113,2002:0.1117,2003:0.1294,2004:0.1405,2005:0.1281,2006:0.1233,2007:0.1164,2008:0.1151,2009:0.1238,2010:0.1232,2011:0.1178,2012:0.1117,2013:0.1177,2014:0.113,2015:0.1278,2016:0.1218,2017:0.1295,2018:0.1201,2019:0.1181,2020:0.1327,2021:0.1183,2022:0.1141,2023:0.1113,2024:0.105,2025:0.0995},
    "06107": {1990:0.0793,1991:0.1309,1992:0.091,1993:0.0735,1994:0.0667,1995:0.0724,1996:0.0483,1997:0.0537,1998:0.0494,1999:0.0583,2000:0.0596,2001:0.0653,2002:0.0712,2003:0.0793,2004:0.0935,2005:0.0951,2006:0.1048,2007:0.1107,2008:0.1058,2009:0.1081,2010:0.0947,2011:0.1086,2012:0.1169,2013:0.114,2014:0.1175,2015:0.1053,2016:0.1163,2017:0.1187,2018:0.1163,2020:0.1209,2021:0.126,2022:0.1196,2023:0.125,2024:0.118,2025:0.1195},
    "06099": {1990:0.2769,1991:0.2465,1992:0.2484,1993:0.2568,1994:0.2497,1995:0.2348,1996:0.2264,1997:0.2208,1998:0.2146,1999:0.202,2000:0.2063,2001:0.2129,2002:0.2049,2003:0.2952,2004:0.3064,2005:0.2978,2006:0.2865,2007:0.1671,2008:0.2501,2009:0.2576,2010:0.2586,2011:0.2401,2012:0.2653,2013:0.1979,2014:0.1986,2015:0.1899,2016:0.1918,2017:0.2346,2018:0.2335,2019:0.2227,2020:0.2273,2021:0.3616,2022:0.2211,2023:0.2438,2024:0.2227,2025:0.2046}
  };

  var container = document.getElementById("explorer-svg-container");
  var width = container.clientWidth || 700;
  // County base now shows the whole state for context (see
  // the-index.md's matching comment for the aspect-ratio source);
  // subbasin base keeps its existing tighter zoom.
  var countyHeight = Math.round(width * 1.1), subbasinHeight = 300;
  var currentBase = "county";
  var currentCountyLayer = "sdi";
  var currentSubbasinLayer = "depth";
  var subbasinGeo = null, subbasinAnnual = null;
  var allCaCountiesGeo = null, caOutlineGeo = null;
  var svg = null, zoomG = null, path = null, projection = null;

  // Which counties are "in" the study is a fact about the data, not
  // something the map code should hardcode -- see the-index.md's
  // matching comment. Computed once countyLayers is defined above.
  var focusFips = {};
  Object.keys(countyLayers).forEach(function (lk) {
    Object.keys(countyLayers[lk].byKey).forEach(function (fips) { focusFips[fips] = true; });
  });
  function isFocus(d) { return !!focusFips[d.id]; }

  // Natural Earth 1:50m Gray Earth, pre-warped to true Web Mercator --
  // see the-index.md's TERRAIN constant for the full explanation.
  var EXPLORER_TERRAIN = {
    url: "/assets/data/ca-terrain.png",
    lon0: -125.21666666667213, lon1: -113.48333333333997,
    lat0: 32.183333333339114, lat1: 42.51666666667141
  };

  function addExplorerTerrain(svg, projection) {
    var topLeft = projection([EXPLORER_TERRAIN.lon0, EXPLORER_TERRAIN.lat1]);
    var bottomRight = projection([EXPLORER_TERRAIN.lon1, EXPLORER_TERRAIN.lat0]);
    svg.append("image")
      .attr("class", "map-terrain")
      .attr("href", EXPLORER_TERRAIN.url)
      .attr("x", topLeft[0]).attr("y", topLeft[1])
      .attr("width", bottomRight[0] - topLeft[0])
      .attr("height", bottomRight[1] - topLeft[1])
      .attr("preserveAspectRatio", "none");
  }

  function buildExplorerLocator(subbasinGeo, caGeo) {
    var mount = document.getElementById("explorer-locator-svg");
    if (!mount) return;
    mount.innerHTML = "";
    var size = 108;
    var locSvg = d3.select(mount).append("svg")
      .attr("viewBox", "0 0 " + size + " " + size)
      .attr("role", "img")
      .attr("aria-label", "Locator map showing where the Kings and Tulare Lake subbasins sit within California");

    var locProjection = d3.geoMercator().fitExtent([[5, 5], [size - 5, size - 5]], caGeo);
    var locPath = d3.geoPath(locProjection);

    locSvg.append("path")
      .datum(caGeo.features[0])
      .attr("d", locPath)
      .attr("fill", "var(--chart-surface)")
      .attr("stroke", "var(--ink)")
      .attr("stroke-width", 1);

    var center = d3.geoCentroid(subbasinGeo);
    var xy = locProjection(center);
    if (xy) {
      locSvg.append("circle")
        .attr("cx", xy[0]).attr("cy", xy[1])
        .attr("r", 5)
        .attr("fill", "var(--chart-cat-1)")
        .attr("stroke", "var(--ink)")
        .attr("stroke-width", 1.25);
    }
  }

  // Shared zoom-button wiring: + / - step by a fixed factor, Reset
  // returns to the identity transform. Wheel-zoom is off (see the zoom
  // behavior's filter below) so scrolling past the map scrolls the
  // page, not the map.
  function setupZoomControls(container, svg, zoomBehavior) {
    var controls = container.querySelector(".map-zoom-controls");
    if (!controls) return;
    controls.querySelectorAll(".map-zoom-btn").forEach(function (btn) {
      btn.addEventListener("click", function () {
        var action = btn.getAttribute("data-zoom");
        if (action === "in") svg.transition().duration(200).call(zoomBehavior.scaleBy, 1.5);
        else if (action === "out") svg.transition().duration(200).call(zoomBehavior.scaleBy, 1 / 1.5);
        else svg.transition().duration(200).call(zoomBehavior.transform, d3.zoomIdentity);
      });
    });
  }

  function colorFor(layer, v) {
    if (layer.diverging) {
      var half = Math.max(Math.abs(layer.domain[0]), Math.abs(layer.domain[1]));
      var t = Math.max(-1, Math.min(1, v / half));
      var idx = Math.round((1 - t) / 2 * (layer.ramp.length - 1));
      return layer.ramp[idx];
    }
    var t2 = Math.max(0, Math.min(1, (v - layer.domain[0]) / (layer.domain[1] - layer.domain[0])));
    var idx2 = Math.min(layer.ramp.length - 1, Math.floor(t2 * layer.ramp.length));
    return layer.ramp[idx2];
  }

  function textColorFor(layer, v) {
    var t = layer.diverging
      ? Math.abs(v) / Math.max(Math.abs(layer.domain[0]), Math.abs(layer.domain[1]))
      : (v - layer.domain[0]) / (layer.domain[1] - layer.domain[0]);
    return t > 0.55 ? "#fff" : null;
  }

  // Kings County, at full-state zoom (county base), is too small on
  // screen to hold its own two-line label without colliding with
  // Fresno and Tulare next door. Below a pixel-size threshold, pull the
  // label out below the shape on a leader line instead of centering it
  // inside -- subbasins are plenty large and never trigger this.
  function labelPlacement(d, path) {
    var bounds = path.bounds(d);
    var centroid = path.centroid(d);
    var w = bounds[1][0] - bounds[0][0], h = bounds[1][1] - bounds[0][1];
    // Thresholds scale with the map's own width (calibrated at a ~800px
    // desktop map) rather than fixed pixels -- otherwise every county
    // shrinks together on a narrow phone screen and ones that fit fine
    // on desktop (Tulare) start false-triggering the small-county path
    // alongside Kings, and their leader labels collide with each other.
    if (w >= width * 0.0725 && h >= width * 0.05) {
      return {nameX: centroid[0], nameY: centroid[1], valueX: centroid[0], valueY: centroid[1] + 16, leader: null};
    }
    var labelX = centroid[0] - 4, labelY = bounds[1][1] + 24;
    return {
      nameX: labelX, nameY: labelY, valueX: labelX, valueY: labelY + 14,
      leader: {x1: centroid[0], y1: centroid[1], x2: labelX, y2: labelY - 17}
    };
  }

  // County features come from the unified 58-county set (id = FIPS);
  // subbasin features keep their own DWR property name. One accessor so
  // the rest of the code doesn't care which base it's looking at.
  function keyFor(base, d) { return base === "county" ? d.id : d.properties.Basin_Subbasin_Number; }

  function render() {
    var base = currentBase;
    var layers = base === "county" ? countyLayers : subbasinLayers;
    var layerKey = base === "county" ? currentCountyLayer : currentSubbasinLayer;
    var layer = layers[layerKey];

    document.getElementById("explorer-title").textContent = layer.title;
    document.getElementById("explorer-subtitle").textContent = layer.subtitle;
    document.getElementById("explorer-source").innerHTML = layer.source;

    var btnGroupSel = base === "county" ? "#explorer-county-layers" : "#explorer-subbasin-layers";
    document.querySelectorAll(btnGroupSel + " .layer-toggle-btn").forEach(function (btn) {
      btn.classList.toggle("active", btn.getAttribute("data-layer") === layerKey);
      btn.setAttribute("aria-pressed", btn.getAttribute("data-layer") === layerKey ? "true" : "false");
    });

    zoomG.selectAll("path.feature")
      .attr("fill", function (d) {
        var info = layer.byKey[keyFor(base, d)];
        return info ? colorFor(layer, info.value) : "var(--chart-surface)";
      })
      .attr("fill-opacity", function (d) { return base === "subbasin" || isFocus(d) ? 1 : 0.55; })
      .attr("data-label", function (d) {
        var info = layer.byKey[keyFor(base, d)];
        if (!info) return null;
        return info.name + (info.note ? " (" + info.note + ")" : "");
      })
      .attr("data-value", function (d) {
        var info = layer.byKey[keyFor(base, d)];
        return info ? layer.tooltipLabel + ": " + layer.format(info.value) : null;
      })
      .attr("data-key-color", function (d) {
        var info = layer.byKey[keyFor(base, d)];
        return info ? colorFor(layer, info.value) : null;
      });

    zoomG.selectAll("text.feature-label")
      .style("fill", function (d) {
        if (labelPlacement(d, path).leader) return "var(--chart-text-primary)";
        return textColorFor(layer, layer.byKey[keyFor(base, d)].value) || "var(--chart-text-primary)";
      })
      .text(function (d) { return layer.byKey[keyFor(base, d)].name; });

    zoomG.selectAll("text.feature-value")
      .style("fill", function (d) {
        if (labelPlacement(d, path).leader) return "var(--chart-text-secondary)";
        return textColorFor(layer, layer.byKey[keyFor(base, d)].value) || "var(--chart-text-secondary)";
      })
      .text(function (d) { return layer.format(layer.byKey[keyFor(base, d)].value); });

    var legend = document.getElementById("explorer-legend");
    var swatches = "";
    for (var i = 0; i < layer.ramp.length; i++) {
      swatches += '<span style="display:inline-block;width:22px;height:14px;background:' + layer.ramp[i] + ';border:1px solid var(--ink);"></span>';
    }
    legend.innerHTML = '<span>' + layer.legendLow + '</span>' + swatches + '<span>' + layer.legendHigh + '</span>';
  }

  function applyYear(year) {
    if (!subbasinAnnual) return;
    var idByKey = {"kings": "5-022.08", "tulare-lake": "5-022.12"};
    Object.keys(idByKey).forEach(function (key) {
      var rec = subbasinAnnual[key] && subbasinAnnual[key][year];
      if (rec) subbasinLayers.depth.byKey[idByKey[key]].value = rec.depth;
    });
    subbasinLayers.depth.subtitle = "Annual average, " + year;
    document.getElementById("explorer-year-label").textContent = year;
  }

  function buildSvg(base) {
    // County base now draws every California county (data-presence
    // decides which get the data treatment, see isFocus); subbasin base
    // is just the subbasins themselves, both of which always have data.
    var geo = base === "county" ? allCaCountiesGeo : subbasinGeo;
    var height = base === "county" ? countyHeight : subbasinHeight;
    d3.select(container).selectAll("svg").remove();

    var locatorEl = document.getElementById("explorer-locator-container");
    if (locatorEl) locatorEl.style.display = base === "subbasin" ? "" : "none";

    svg = d3.select(container).append("svg")
      .attr("viewBox", "0 0 " + width + " " + height)
      .attr("role", "img")
      .attr("aria-label", (base === "county"
        ? "Map of California, with Kings, Fresno, Tulare, and Stanislaus counties highlighted and shaded by a selectable factor"
        : "Map of the Kings and Tulare Lake groundwater subbasins, shaded by a selectable groundwater measure, with county lines shown for reference")
        + ". Scroll-wheel zoom is off; use the on-map zoom buttons, drag to pan, or pinch to zoom.");

    // Fit to the whole state for the county base (same reasoning as
    // the-index.md); keep the subbasin base at its existing tighter zoom.
    var fitTo = base === "county" ? caOutlineGeo : geo;
    projection = d3.geoMercator().fitExtent([[20, 20], [width - 20, height - 20]], fitTo);
    path = d3.geoPath(projection);

    zoomG = svg.append("g").attr("class", "zoom-g");

    addExplorerTerrain(zoomG, projection);

    if (base === "county") {
      zoomG.append("path")
        .attr("class", "state-outline")
        .datum(caOutlineGeo.features[0])
        .attr("d", path)
        .attr("vector-effect", "non-scaling-stroke")
        .attr("fill", "none")
        .attr("stroke", "var(--ink)")
        .attr("stroke-width", 1.75);
    } else {
      // Every California county, for reference only -- not just the
      // four this case study currently tracks.
      zoomG.selectAll("path.county-ref")
        .data(allCaCountiesGeo.features)
        .enter()
        .append("path")
        .attr("class", "county-ref")
        .attr("d", path)
        .attr("vector-effect", "non-scaling-stroke")
        .attr("fill", "none")
        .attr("stroke", "var(--chart-text-secondary)")
        .attr("stroke-width", 1)
        .attr("stroke-dasharray", "4,3");

      buildExplorerLocator(subbasinGeo, caOutlineGeo);
    }

    zoomG.selectAll("path.feature")
      .data(geo.features)
      .enter()
      .append("path")
      .attr("class", function (d) { return base === "subbasin" || isFocus(d) ? "feature chart-hit" : "feature"; })
      .attr("d", path)
      .attr("vector-effect", "non-scaling-stroke")
      .attr("stroke", function (d) { return base === "subbasin" || isFocus(d) ? "var(--ink)" : "var(--chart-baseline)"; })
      .attr("stroke-width", function (d) { return base === "subbasin" || isFocus(d) ? 2.5 : 0.75; })
      .on("click", function (event, d) {
        if (base === "subbasin" || isFocus(d)) selectFeature(base, d);
      });

    var labelData = base === "subbasin" ? geo.features : geo.features.filter(isFocus);
    var leaderData = labelData.filter(function (d) { return labelPlacement(d, path).leader !== null; });

    zoomG.selectAll("line.feature-leader")
      .data(leaderData)
      .enter()
      .append("line")
      .attr("class", "feature-leader")
      .attr("x1", function (d) { return labelPlacement(d, path).leader.x1; })
      .attr("y1", function (d) { return labelPlacement(d, path).leader.y1; })
      .attr("x2", function (d) { return labelPlacement(d, path).leader.x2; })
      .attr("y2", function (d) { return labelPlacement(d, path).leader.y2; })
      .attr("vector-effect", "non-scaling-stroke")
      .attr("stroke", "var(--ink)")
      .attr("stroke-width", 1);

    zoomG.selectAll("circle.feature-anchor")
      .data(leaderData)
      .enter()
      .append("circle")
      .attr("class", "feature-anchor")
      .attr("cx", function (d) { return path.centroid(d)[0]; })
      .attr("cy", function (d) { return path.centroid(d)[1]; })
      .attr("r", 2.5)
      .attr("fill", "var(--ink)");

    zoomG.selectAll("text.feature-label")
      .data(labelData)
      .enter()
      .append("text")
      .attr("class", "feature-label mark-label")
      .attr("x", function (d) { return labelPlacement(d, path).nameX; })
      .attr("y", function (d) { return labelPlacement(d, path).nameY; })
      .attr("text-anchor", "middle")
      .attr("font-size", 13);

    zoomG.selectAll("text.feature-value")
      .data(labelData)
      .enter()
      .append("text")
      .attr("class", "feature-value")
      .attr("x", function (d) { return labelPlacement(d, path).valueX; })
      .attr("y", function (d) { return labelPlacement(d, path).valueY; })
      .attr("text-anchor", "middle")
      .attr("font-size", 11);

    svg.append("rect")
      .attr("class", "map-frame")
      .attr("x", 0.75).attr("y", 0.75)
      .attr("width", width - 1.5).attr("height", height - 1.5)
      .attr("fill", "none")
      .attr("stroke", "var(--map-frame)")
      .attr("stroke-width", 1.5);

    var zoomBehavior = d3.zoom()
      .scaleExtent([1, 8])
      .translateExtent([[0, 0], [width, height]])
      .filter(function (event) { return event.type !== "wheel"; })
      .on("zoom", function (event) {
        zoomG.attr("transform", event.transform);
        // Marker groups live inside zoomG, so their own translate(...)
        // (set once, in renderMarkers, from the unzoomed projection)
        // inherits zoomG's scale too -- at 8x zoom a 7px dot and 10.5px
        // label would render as if ~56px and ~84px, which is what made
        // zooming in on one city useless rather than clearer. Re-applying
        // each marker's translate plus a counter-scale of 1/k on every
        // zoom tick cancels the inherited scale back out: position still
        // tracks the zoom/pan correctly, visual size stays constant.
        zoomG.selectAll(".explorer-marker").attr("transform", function (d) {
          var p = projection([d.lon, d.lat]);
          return "translate(" + p[0] + "," + p[1] + ") scale(" + (1 / event.transform.k) + ")";
        });
      });
    svg.call(zoomBehavior);

    setupZoomControls(container, svg, zoomBehavior);

    render();
    renderMarkers(base);
  }

  function selectMarker(marker) {
    var detail = document.getElementById("explorer-detail");
    detail.innerHTML = "";
    detail.style.borderLeftColor = "var(--ink)";

    var nameP = document.createElement("p");
    nameP.className = "tl-detail-event";
    nameP.textContent = marker.name;
    detail.appendChild(nameP);

    if (marker.events.length === 0 && marker.photos.length === 0) {
      var noneP = document.createElement("p");
      noneP.className = "tl-detail-sourcing";
      noneP.textContent = "No documented event at this location yet.";
      detail.appendChild(noneP);
    }

    marker.events.forEach(function (ev) {
      var evP = document.createElement("p");
      evP.className = "tl-detail-sourcing";
      var strong = document.createElement("strong");
      strong.textContent = ev.label + " ";
      evP.appendChild(strong);
      evP.appendChild(document.createTextNode("(" + ev.sourcing + ") "));
      if (ev.page) {
        var pageLink = document.createElement("a");
        pageLink.href = ev.page;
        pageLink.textContent = "Full case study →";
        evP.appendChild(pageLink);
      } else {
        evP.appendChild(document.createTextNode("See the timeline above for full sourcing."));
      }
      detail.appendChild(evP);
    });

    marker.photos.forEach(function (ph) {
      var link = document.createElement("a");
      link.className = "tl-detail-photo";
      // photo-corcoran-housing-kings now lives on its own case-study
      // page, not this one -- needs a cross-page link, not a same-page
      // anchor like every other photo here.
      link.href = ph.id === "photo-corcoran-housing-kings" ? "case-studies/kings-2024-del-monte-hanford.html#" + ph.id : "#" + ph.id;
      link.textContent = ph.label + " ↓";
      link.style.display = "block";
      detail.appendChild(link);
    });
  }

  function buildSparkline(series) {
    var years = Object.keys(series).map(Number).sort(function (a, b) { return a - b; });
    if (years.length < 2) return null;
    var values = years.map(function (yr) { return series[yr]; });
    var w = 240, h = 46, pad = 4;
    var minV = Math.min.apply(null, values), maxV = Math.max.apply(null, values);
    var span = maxV - minV || 1;

    function x(i) { return pad + i * (w - 2 * pad) / (years.length - 1); }
    function y(v) { return h - pad - (v - minV) / span * (h - 2 * pad); }

    // Break into contiguous segments so a gap year (e.g. Tulare's excluded
    // 2019) shows as a visible break, not a false straight line across it.
    var segments = [];
    var current = [];
    for (var i = 0; i < years.length; i++) {
      if (i > 0 && years[i] !== years[i - 1] + 1) {
        segments.push(current);
        current = [];
      }
      current.push(i);
    }
    segments.push(current);

    var svgNS = "http://www.w3.org/2000/svg";
    var wrap = document.createElement("div");
    wrap.style.marginTop = "0.6em";
    var svgEl = document.createElementNS(svgNS, "svg");
    svgEl.setAttribute("viewBox", "0 0 " + w + " " + h);
    svgEl.setAttribute("width", w);
    svgEl.setAttribute("height", h);
    svgEl.setAttribute("aria-hidden", "true");
    svgEl.style.display = "block";

    segments.forEach(function (seg) {
      var pts = seg.map(function (i) { return x(i) + "," + y(values[i]); }).join(" ");
      var poly = document.createElementNS(svgNS, "polyline");
      poly.setAttribute("points", pts);
      poly.setAttribute("fill", "none");
      poly.setAttribute("stroke", "var(--chart-cat-1)");
      poly.setAttribute("stroke-width", "2");
      poly.setAttribute("stroke-linejoin", "round");
      poly.setAttribute("stroke-linecap", "round");
      svgEl.appendChild(poly);
    });

    var lastI = years.length - 1;
    var dot = document.createElementNS(svgNS, "circle");
    dot.setAttribute("cx", x(lastI));
    dot.setAttribute("cy", y(values[lastI]));
    dot.setAttribute("r", "3");
    dot.setAttribute("fill", "var(--chart-cat-1)");
    svgEl.appendChild(dot);

    wrap.appendChild(svgEl);
    var caption = document.createElement("p");
    caption.style.fontSize = "0.78em";
    caption.style.color = "var(--chart-muted)";
    caption.style.margin = "0.3em 0 0 0";
    caption.textContent = "Employment SDI, " + years[0] + "–" + years[lastI] + " (sparkline — see The Index for the full chart)";
    wrap.appendChild(caption);
    return wrap;
  }

  function selectFeature(base, d) {
    var key = keyFor(base, d);
    var detail = document.getElementById("explorer-detail");
    detail.innerHTML = "";
    detail.style.borderLeftColor = "var(--ink)";

    var name = base === "county" ? countyLayers.sdi.byKey[key].name : subbasinLayers.depth.byKey[key].name;
    var nameP = document.createElement("p");
    nameP.className = "tl-detail-event";
    nameP.textContent = name;
    detail.appendChild(nameP);

    var statsP = document.createElement("p");
    statsP.className = "tl-detail-sourcing";
    if (base === "county") {
      var sdiVal = countyLayers.sdi.byKey[key].value;
      var unempVal = countyLayers.unemployment.byKey[key].value;
      statsP.innerHTML = "<span style=\"display:inline-block; white-space:nowrap; margin-right:1em;\"><strong>Employment SDI (2025):</strong> " + sdiVal.toFixed(3) + "</span><span style=\"display:inline-block; white-space:nowrap;\"><strong>Unemployment (Aug 2026):</strong> " + unempVal.toFixed(1) + "%</span>";
    } else {
      var depthVal = subbasinLayers.depth.byKey[key].value;
      var changeVal = subbasinLayers.change.byKey[key].value;
      statsP.innerHTML = "<span style=\"display:inline-block; white-space:nowrap; margin-right:1em;\"><strong>Depth to groundwater:</strong> " + depthVal.toFixed(1) + " ft</span><span style=\"display:inline-block; white-space:nowrap;\"><strong>Change since 2015:</strong> " + (changeVal > 0 ? "+" : "−") + Math.abs(changeVal).toFixed(1) + " ft</span>";
    }
    detail.appendChild(statsP);

    if (base === "county" && countySdiSeries[key]) {
      var spark = buildSparkline(countySdiSeries[key]);
      if (spark) detail.appendChild(spark);
    }

    var related = markers.filter(function (m) {
      return base === "county" ? m.county === key : m.subbasin === key;
    });

    var relHeader = document.createElement("p");
    relHeader.className = "tl-detail-sourcing";
    relHeader.style.marginTop = "0.7em";
    relHeader.innerHTML = "<strong>Documented here:</strong>";
    detail.appendChild(relHeader);

    if (related.length === 0) {
      var noneP = document.createElement("p");
      noneP.className = "tl-detail-sourcing";
      noneP.textContent = "No documented closures or photos yet.";
      detail.appendChild(noneP);
    } else {
      related.forEach(function (m) {
        m.events.forEach(function (ev) {
          var p = document.createElement("p");
          p.className = "tl-detail-sourcing";
          p.style.marginLeft = "1em";
          p.appendChild(document.createTextNode(m.name + ": " + ev.label + " "));
          if (ev.page) {
            var pageLink = document.createElement("a");
            pageLink.href = ev.page;
            pageLink.textContent = "Full case study →";
            p.appendChild(pageLink);
          }
          detail.appendChild(p);
        });
        m.photos.forEach(function (ph) {
          var link = document.createElement("a");
          link.className = "tl-detail-photo";
          link.href = ph.id === "photo-corcoran-housing-kings" ? "case-studies/kings-2024-del-monte-hanford.html#" + ph.id : "#" + ph.id;
          link.textContent = m.name + " — " + ph.label + " ↓";
          link.style.display = "block";
          link.style.marginLeft = "1em";
          detail.appendChild(link);
        });
      });
    }
  }

  function renderMarkers(base) {
    zoomG.selectAll("g.explorer-marker").remove();
    var checkbox = document.getElementById("explorer-marker-checkbox");
    if (!checkbox.checked) return;

    var visible = markers.filter(function (m) { return m.bases.indexOf(base) !== -1; });

    var markerGroups = zoomG.selectAll("g.explorer-marker")
      .data(visible)
      .enter()
      .append("g")
      .attr("class", "explorer-marker")
      .attr("transform", function (d) {
        var p = projection([d.lon, d.lat]);
        return "translate(" + p[0] + "," + p[1] + ")";
      })
      .style("cursor", "pointer")
      .on("click", function (event, d) { selectMarker(d); });

    markerGroups.append("circle")
      .attr("class", "chart-hit")
      .attr("r", 7)
      .attr("fill", "var(--ink)")
      .attr("stroke", "#fff")
      .attr("stroke-width", 2)
      .attr("tabindex", 0)
      .attr("role", "button")
      .attr("data-label", function (d) { return d.name; })
      .attr("data-value", function (d) {
        var n = d.events.length + d.photos.length;
        return n + (n === 1 ? " item" : " items") + " — click to see on the map";
      })
      .attr("data-key-color", "var(--ink)");

    markerGroups.append("text")
      .attr("class", "marker-label")
      .attr("x", 0)
      .attr("y", -11)
      .attr("text-anchor", "middle")
      .attr("font-size", 10.5)
      .attr("font-weight", 700)
      .attr("fill", "var(--chart-text-primary)")
      .attr("stroke", "#fff")
      .attr("stroke-width", 3)
      .attr("paint-order", "stroke")
      .text(function (d) { return d.name; });
  }

  function switchBase(base) {
    currentBase = base;
    document.getElementById("explorer-county-layers").style.display = base === "county" ? "" : "none";
    document.getElementById("explorer-subbasin-layers").style.display = base === "subbasin" ? "" : "none";
    document.getElementById("explorer-time-slider").style.display = (base === "subbasin" && currentSubbasinLayer === "depth") ? "" : "none";
    buildSvg(base);
  }

  Promise.all([
    fetch("/assets/data/kings-tulare-lake-subbasins.geojson").then(function (r) { return r.json(); }),
    fetch("/assets/data/subbasin_annual_depth_to_groundwater.json").then(function (r) { return r.json(); }),
    fetch("/assets/data/california-counties.geojson").then(function (r) { return r.json(); }),
    fetch("/assets/data/california-outline.geojson").then(function (r) { return r.json(); })
  ]).then(function (results) {
    subbasinGeo = results[0];
    subbasinAnnual = results[1];
    allCaCountiesGeo = results[2];
    caOutlineGeo = results[3];
    applyYear(document.getElementById("explorer-year-range").value);

    buildSvg("county");

    document.querySelectorAll("#explorer-chart [data-base]").forEach(function (btn) {
      btn.addEventListener("click", function () {
        document.querySelectorAll("#explorer-chart [data-base]").forEach(function (b) {
          b.classList.toggle("active", b === btn);
        });
        switchBase(btn.getAttribute("data-base"));
      });
    });

    document.querySelectorAll("#explorer-county-layers .layer-toggle-btn").forEach(function (btn) {
      btn.addEventListener("click", function () {
        currentCountyLayer = btn.getAttribute("data-layer");
        render();
      });
    });

    var yearSlider = document.getElementById("explorer-year-range");
    yearSlider.addEventListener("input", function () {
      applyYear(yearSlider.value);
      render();
    });

    document.querySelectorAll("#explorer-subbasin-layers .layer-toggle-btn").forEach(function (btn) {
      btn.addEventListener("click", function () {
        currentSubbasinLayer = btn.getAttribute("data-layer");
        document.getElementById("explorer-time-slider").style.display = currentSubbasinLayer === "depth" ? "" : "none";
        if (currentSubbasinLayer === "depth") applyYear(yearSlider.value);
        render();
      });
    });

    document.getElementById("explorer-marker-checkbox").addEventListener("change", function () {
      renderMarkers(currentBase);
    });
  });
})();
</script>

### The pattern we're tracking

Commodity food processing has been a defining industry across these counties for generations — the kind of industry a region's labor market, tax base, and civic life organize around. Over the past two years alone, plant closures and mass layoffs tied to major processors have removed well over two thousand documented jobs across Stanislaus, Kings, and Fresno counties, and that period sits inside a far longer pattern of consolidation that goes back decades. Reporting around one recent closure placed it among roughly sixty Central Valley plant closures or mass layoffs in a single year.

These aren't isolated business decisions happening in a vacuum. They track a structural pressure on the region: California's Sustainable Groundwater Management Act is expected to push a significant share of San Joaquin Valley irrigated farmland out of production over the next two decades as groundwater use is brought into balance. Processing capacity and the water-constrained supply it depends on are moving in the same direction, in the same places, at the same time.

### The long arc, in one timeline

"Fifty years" and "sixty closures in a single year" are two very different kinds of claim — one about a slow multi-generational pattern, one about a sudden acceleration. Both are true, and the gap between them is itself worth seeing: the first thirteen events below are spread across more than a century — including a smaller cluster of four closures from 2010 to 2016 that this project only turned up by searching that window specifically, proof the compounding pattern didn't start in 2020; the last eleven span about six years — though nine of those eleven land within the final three, the real acceleration point. The zoomed-in panel isn't a different chart — it's the same spine, broken and magnified so the recent cluster doesn't collapse into a single dot.

<div class="chart" id="timeline-chart">
  <p class="chart-title">Central Valley/Sacramento commodity-ag processing, 1912–2026</p>
  <p class="chart-subtitle">Founding and ownership milestones, bankruptcy filings and policy, and plant closures — sourced to original reporting, company filings, and public records. See <a href="data.md">Data</a> for full citations, including the two events flagged below as thinly sourced.</p>
  <div class="layer-toggle" role="group" aria-label="Filter the timeline by category">
    <button type="button" class="layer-toggle-btn active" data-category="all">All events</button>
    <button type="button" class="layer-toggle-btn" data-category="founding">Founding / ownership</button>
    <button type="button" class="layer-toggle-btn" data-category="bankruptcy">Bankruptcy / policy</button>
    <button type="button" class="layer-toggle-btn" data-category="closure">Closures</button>
  </div>
  <svg viewBox="0 0 780 560" role="img" aria-labelledby="tl-title tl-desc">
    <title id="tl-title">Timeline of Central Valley and Sacramento commodity-ag processing events, 1912 to 2026</title>
    <desc id="tl-desc">Twenty-four events from 1912 to 2026: cannery foundings, the 1966-67 UFW Forty Acres ownership precedent, cannery closures in the early 1980s, the 1992 Lindsay Olive Growers closure, and the 1993 Bercut-Richards closure, the 2000 Tri Valley Growers bankruptcy, a cluster of four commodity-processing closures from 2010 to 2016 found by searching that window specifically, the 2014 Sustainable Groundwater Management Act, and a cluster of eleven bankruptcy and closure events from 2020 to 2026, shown in a zoomed inset because nine of the eleven fall within the final three years. Click or tap any point to pin its full description and sourcing below the chart; the table below the chart also has full text and sourcing notes.</desc>

    <!-- Track 1: 1912-2020, main spine at y=150 -->
    <line class="axis-line" x1="70" y1="150" x2="740" y2="150"></line>

    <!-- 1912 Libby built (above, gold, anchor start) -->
    <g class="tl-event" data-category="founding">
    <line x1="70" y1="150" x2="70" y2="135" class="axis-line"></line>
    <circle class="chart-hit" tabindex="0" role="button" data-label="1912 — Libby, McNeill &amp; Libby cannery built, Sacramento" data-value="Founding" data-key-color="var(--chart-cat-3)" data-sourcing="Well documented." cx="70" cy="150" r="6" fill="var(--chart-cat-3)" stroke="#fff" stroke-width="2"></circle>
    <text x="70" y="108" text-anchor="start" font-size="10">Libby built</text>
    <text class="mark-label" x="70" y="125" text-anchor="start" fill="var(--chart-cat-3)" font-size="12">1912</text>
    </g>

    <!-- 1931 Bercut-Richards founded (below, gold, middle) -->
    <g class="tl-event" data-category="founding">
    <line x1="187.9" y1="150" x2="187.9" y2="165" class="axis-line"></line>
    <circle class="chart-hit" tabindex="0" role="button" data-label="1931 — Bercut-Richards cannery founded, Sacramento" data-value="Founding" data-key-color="var(--chart-cat-3)" data-sourcing="Well documented." cx="187.9" cy="150" r="6" fill="var(--chart-cat-3)" stroke="#fff" stroke-width="2"></circle>
    <text class="mark-label" x="187.9" y="180" text-anchor="middle" fill="var(--chart-cat-3)" font-size="12">1931</text>
    <text x="187.9" y="196" text-anchor="middle" font-size="10">Bercut-Richards</text>
    </g>

    <!-- 1966-67 Forty Acres / UFW (above, gold, middle) -->
    <g class="tl-event" data-category="founding">
    <line x1="408.1" y1="150" x2="408.1" y2="135" class="axis-line"></line>
    <circle class="chart-hit" tabindex="0" role="button" data-label="1966–67 — Forty Acres becomes UFW headquarters; Farm Worker Cooperative founded, Delano" data-value="Ownership precedent" data-key-color="var(--chart-cat-3)" data-sourcing="NPS National Historic Landmark nomination (2008)." data-photo-id="photo-forty-acres" cx="408.1" cy="150" r="6" fill="var(--chart-cat-3)" stroke="#fff" stroke-width="2"></circle>
    <text x="408.1" y="108" text-anchor="middle" font-size="10">Forty Acres (UFW)</text>
    <text class="mark-label" x="408.1" y="125" text-anchor="middle" fill="var(--chart-cat-3)" font-size="12">1966–67</text>
    </g>

    <!-- ~1982 Libby closes (below, rust, middle, uncertain date = dashed) -->
    <g class="tl-event" data-category="closure">
    <line x1="504.3" y1="150" x2="504.3" y2="165" class="axis-line"></line>
    <circle class="chart-hit" tabindex="0" role="button" data-label="~1982 — Libby, McNeill &amp; Libby cannery closes, Sacramento (closure date not firmly confirmed)" data-value="Closure" data-key-color="var(--chart-cat-1)" data-sourcing="Thin. No contemporaneous news source located; exact year unconfirmed (early-1980s range, building NRHP-listed March 1982)." cx="504.3" cy="150" r="6" fill="var(--chart-cat-1)" stroke="#fff" stroke-width="2" stroke-dasharray="2,1.5"></circle>
    <text class="mark-label" x="504.3" y="180" text-anchor="middle" fill="var(--chart-cat-1)" font-size="12">~1982</text>
    <text x="504.3" y="196" text-anchor="middle" font-size="10">Libby closes*</text>
    </g>

    <!-- 1992 Lindsay Olive Growers closes (far-below, rust, middle --
         chronologically sits between ~1982 Libby and 1993 Bercut-Richards;
         nudged a few px left of its strict linear x-position (~566) and
         given the unused far-below tier rather than the close tiers its
         two neighbors already occupy, so all three labels clear each
         other -- same collision-avoidance approach already used for the
         denser 2010-2016 cluster below. -->
    <g class="tl-event" data-category="closure">
    <line x1="558" y1="150" x2="558" y2="200" class="axis-line"></line>
    <circle class="chart-hit" tabindex="0" role="button" data-label="1992 — Lindsay Olive Growers closes its olive cannery, Lindsay, Tulare County; the world's largest olive-packing operation at its peak (~500 jobs); closure-year headcount not confirmed" data-value="Closure" data-key-color="var(--chart-cat-1)" data-sourcing="Sun-Gazette (Tulare County) retrospective coverage. Employment at the moment of closure not independently confirmed — see the full case study for the plant's two later, separately sourced reopening attempts." cx="558" cy="150" r="6" fill="var(--chart-cat-1)" stroke="#fff" stroke-width="2"></circle>
    <text class="mark-label" x="558" y="215" text-anchor="middle" fill="var(--chart-cat-1)" font-size="12">1992</text>
    <text x="558" y="231" text-anchor="middle" font-size="10">Lindsay</text>
    </g>

    <!-- 1993 Bercut-Richards closes (above, rust, middle, uncertain = dashed) -->
    <g class="tl-event" data-category="closure">
    <line x1="572.5" y1="150" x2="572.5" y2="135" class="axis-line"></line>
    <circle class="chart-hit" tabindex="0" role="button" data-label="1993 — Bercut-Richards cannery closes, Sacramento (no contemporaneous source located)" data-value="Closure" data-key-color="var(--chart-cat-1)" data-sourcing="Thin. No contemporaneous 1993 news source located; drawn from retrospective secondary sources." cx="572.5" cy="150" r="6" fill="var(--chart-cat-1)" stroke="#fff" stroke-width="2" stroke-dasharray="2,1.5"></circle>
    <text x="572.5" y="108" text-anchor="middle" font-size="10">Bercut-Richards*</text>
    <text class="mark-label" x="572.5" y="125" text-anchor="middle" fill="var(--chart-cat-1)" font-size="12">1993</text>
    </g>

    <!-- 2000 Tri Valley Growers bankruptcy (below, denim, middle) -->
    <g class="tl-event" data-category="bankruptcy">
    <line x1="615.9" y1="150" x2="615.9" y2="165" class="axis-line"></line>
    <circle class="chart-hit" tabindex="0" role="button" data-label="2000 — Tri Valley Growers files Chapter 11; roughly 11,000 Central Valley jobs lost" data-value="Bankruptcy" data-key-color="var(--chart-cat-2)" data-sourcing="UC Davis Giannini Foundation (2004), Journal of Cooperatives (2009), cross-verified job figure." cx="615.9" cy="150" r="6" fill="var(--chart-cat-2)" stroke="#fff" stroke-width="2"></circle>
    <text class="mark-label" x="615.9" y="180" text-anchor="middle" fill="var(--chart-cat-2)" font-size="12">2000</text>
    <text x="615.9" y="196" text-anchor="middle" font-size="10">TVG</text>
    </g>

    <!-- 2010-2016 sub-cluster: six points (four new + existing Campbell/SGMA)
         packed into a ~65px span. Track2's far-above zone and this track's
         own axis-end label both sit close by, so tiers are cycled
         close-above/far-above/close-below/far-below across all six rather
         than reusing Campbell/SGMA's original two tiers alone -- confirmed
         collision-free via getBBox overlap check after two earlier misses
         (one straight into the axis label, one into Track2's own labels). -->

    <!-- 2010 Land O'Lakes Tulare (close-above) -->
    <g class="tl-event" data-category="closure">
    <line x1="660" y1="150" x2="660" y2="135" class="axis-line"></line>
    <circle class="chart-hit" tabindex="0" role="button" data-label="2010 — Land O'Lakes closes its Tulare cheese plant, Tulare County; 80 jobs" data-value="Closure" data-key-color="var(--chart-cat-1)" data-sourcing="Secondary WARN tracker, not independently verified; trade-press reporting." cx="660" cy="150" r="6" fill="var(--chart-cat-1)" stroke="#fff" stroke-width="2"></circle>
    <text x="660" y="108" text-anchor="middle" font-size="10">Tulare</text>
    <text class="mark-label" x="660" y="125" text-anchor="middle" fill="var(--chart-cat-1)" font-size="12">2010</text>
    </g>

    <!-- 2012 Dawn Foods Modesto (far-above) -->
    <g class="tl-event" data-category="closure">
    <line x1="673" y1="150" x2="673" y2="100" class="axis-line"></line>
    <circle class="chart-hit" tabindex="0" role="button" data-label="2012 — Dawn Foods closes its Modesto bakeries, Stanislaus County; 265 jobs" data-value="Closure" data-key-color="var(--chart-cat-1)" data-sourcing="Secondary WARN tracker, not independently verified; trade-press and local-news reporting." cx="673" cy="150" r="6" fill="var(--chart-cat-1)" stroke="#fff" stroke-width="2"></circle>
    <text class="mark-label" x="673" y="90" text-anchor="middle" fill="var(--chart-cat-1)" font-size="12">2012</text>
    <text x="673" y="73" text-anchor="middle" font-size="10">Dawn Foods</text>
    </g>

    <!-- 2012 Patterson Vegetable (close-below) -->
    <g class="tl-event" data-category="closure">
    <line x1="686" y1="150" x2="686" y2="165" class="axis-line"></line>
    <circle class="chart-hit" tabindex="0" role="button" data-label="2012 — Patterson Vegetable Company closes, Stanislaus County; 1,015 jobs (WARN total)" data-value="Closure" data-key-color="var(--chart-cat-1)" data-sourcing="Secondary WARN tracker, not independently verified; local-news reporting." cx="686" cy="150" r="6" fill="var(--chart-cat-1)" stroke="#fff" stroke-width="2"></circle>
    <text class="mark-label" x="686" y="180" text-anchor="middle" fill="var(--chart-cat-1)" font-size="12">2012</text>
    <text x="686" y="196" text-anchor="middle" font-size="10">Patterson</text>
    </g>

    <!-- 2012-13 Campbell Soup closes Sacramento (far-below, rust, end-anchor) -->
    <g class="tl-event" data-category="closure">
    <line x1="699" y1="150" x2="699" y2="200" class="axis-line"></line>
    <circle class="chart-hit" tabindex="0" role="button" data-label="2012–13 — Campbell Soup closes Sacramento plant; 700 jobs" data-value="Closure" data-key-color="var(--chart-cat-1)" data-sourcing="Company press release plus three independent local-news outlets." cx="699" cy="150" r="6" fill="var(--chart-cat-1)" stroke="#fff" stroke-width="2"></circle>
    <text x="699" y="231" text-anchor="end" font-size="10">Campbell</text>
    <text class="mark-label" x="699" y="215" text-anchor="end" fill="var(--chart-cat-1)" font-size="12">2012–13</text>
    </g>

    <!-- 2014 SGMA signed (close-above, denim, end-anchor) -->
    <g class="tl-event" data-category="bankruptcy">
    <line x1="712" y1="150" x2="712" y2="135" class="axis-line"></line>
    <circle class="chart-hit" tabindex="0" role="button" data-label="2014 — California's Sustainable Groundwater Management Act (SGMA) signed into law" data-value="Policy" data-key-color="var(--chart-cat-2)" data-sourcing="Public legislative record." cx="712" cy="150" r="6" fill="var(--chart-cat-2)" stroke="#fff" stroke-width="2"></circle>
    <text x="712" y="108" text-anchor="end" font-size="10">SGMA</text>
    <text class="mark-label" x="712" y="125" text-anchor="end" fill="var(--chart-cat-2)" font-size="12">2014</text>
    </g>

    <!-- 2016 ConAgra Helm (far-above, rust, anchor=start) -->
    <g class="tl-event" data-category="closure">
    <line x1="725" y1="150" x2="725" y2="100" class="axis-line"></line>
    <circle class="chart-hit" tabindex="0" role="button" data-label="2016 — ConAgra closes its Hunt-Wesson plant in Helm, Fresno County; 102 jobs" data-value="Closure" data-key-color="var(--chart-cat-1)" data-sourcing="Trade-press reporting on the company's state WARN filing, not independently verified." cx="725" cy="150" r="6" fill="var(--chart-cat-1)" stroke="#fff" stroke-width="2"></circle>
    <text class="mark-label" x="725" y="90" text-anchor="start" fill="var(--chart-cat-1)" font-size="12">2016</text>
    <text x="725" y="73" text-anchor="start" font-size="10">Helm</text>
    </g>

    <text x="70" y="222" text-anchor="start" font-size="10" fill="var(--chart-muted)">1912</text>
    <text x="740" y="222" text-anchor="end" font-size="10" fill="var(--chart-muted)">2020</text>

    <!-- Break / zoom annotation -- shifted right of its original 715-735
         position so it clears the new 2016 Helm point -->
    <line x1="745" y1="140" x2="755" y2="160" stroke="var(--chart-muted)" stroke-width="2"></line>
    <line x1="755" y1="140" x2="765" y2="160" stroke="var(--chart-muted)" stroke-width="2"></line>
    <text x="405" y="233" text-anchor="middle" font-size="12" font-weight="700" fill="var(--chart-text-secondary)">↓ zoomed in below: 2020–2026 ↓</text>
    <line x1="65" y1="290" x2="75" y2="310" stroke="var(--chart-muted)" stroke-width="2"></line>
    <line x1="75" y1="290" x2="85" y2="310" stroke="var(--chart-muted)" stroke-width="2"></line>

    <!-- Track 2: zoomed inset, 2020.0-2027.0, spine at y=330 -->
    <line class="axis-line" x1="70" y1="330" x2="740" y2="330"></line>

    <!-- 2020 Olam Lemoore tomato plant (below, rust, near-start) -->
    <g class="tl-event" data-category="closure">
    <line x1="117.9" y1="330" x2="117.9" y2="345" class="axis-line"></line>
    <circle class="chart-hit" tabindex="0" role="button" data-label="2020 — Olam closes Lemoore tomato plant, Kings County; 567 jobs" data-value="Closure" data-key-color="var(--chart-cat-1)" data-sourcing="WARN filing (confirmed directly against the official state WARN report) plus trade-press reporting." cx="117.9" cy="330" r="6" fill="var(--chart-cat-1)" stroke="#fff" stroke-width="2"></circle>
    <text class="mark-label" x="117.9" y="360" text-anchor="middle" fill="var(--chart-cat-1)" font-size="12">2020</text>
    <text x="117.9" y="376" text-anchor="middle" font-size="10">Lemoore (tomato)</text>
    </g>

    <!-- 2023 Lacey Milling Hanford (below, rust, close tier -- isolated,
         plenty of clear space before Prima Wawona Cutler) -->
    <g class="tl-event" data-category="closure">
    <line x1="429.0" y1="330" x2="429.0" y2="345" class="axis-line"></line>
    <circle class="chart-hit" tabindex="0" role="button" data-label="2023 — Lacey Milling Co. closes, Hanford, Kings County; founded 1887, the longest-running facility in this record" data-value="Closure" data-key-color="var(--chart-cat-1)" data-sourcing="Hanford Sentinel, confirmed directly, plus the Hanford Sentinel's own 1887-2023 historical archive." cx="429.0" cy="330" r="6" fill="var(--chart-cat-1)" stroke="#fff" stroke-width="2"></circle>
    <text class="mark-label" x="429.0" y="360" text-anchor="middle" fill="var(--chart-cat-1)" font-size="12">2023</text>
    <text x="429.0" y="376" text-anchor="middle" font-size="10">Hanford</text>
    </g>

    <!-- 2024 Prima Wawona Cutler (above, rust, close tier -- isolated,
         plenty of clear space between Olam Lemoore 2020 and the dense
         2024 cluster that starts at Tropicale) -->
    <g class="tl-event" data-category="closure">
    <line x1="471.5" y1="330" x2="471.5" y2="315" class="axis-line"></line>
    <circle class="chart-hit" tabindex="0" role="button" data-label="2024 — Prima Wawona closes its Cutler packing house, Tulare County; 5,411 jobs company-wide" data-value="Closure" data-key-color="var(--chart-cat-1)" data-sourcing="Extensive news coverage and company statements; no official WARN filing found in this project's archive." cx="471.5" cy="330" r="6" fill="var(--chart-cat-1)" stroke="#fff" stroke-width="2"></circle>
    <text x="471.5" y="288" text-anchor="middle" font-size="10">Cutler</text>
    <text class="mark-label" x="471.5" y="305" text-anchor="middle" fill="var(--chart-cat-1)" font-size="12">2024</text>
    </g>

    <!-- 2024 Tropicale Foods Modesto (above, rust, FAR tier -- close enough in
         time to Firebaugh and Reyes Coca-Cola below that it needs the outer
         slot to avoid colliding with either label) -->
    <g class="tl-event" data-category="closure">
    <line x1="503.5" y1="330" x2="503.5" y2="280" class="axis-line"></line>
    <circle class="chart-hit" tabindex="0" role="button" data-label="2024 — Tropicale Foods closes Modesto ice-cream plant, Stanislaus County; 168–290 jobs" data-value="Closure" data-key-color="var(--chart-cat-1)" data-sourcing="WARN filing, confirmed directly against the official state WARN report, plus local/national news coverage." cx="503.5" cy="330" r="6" fill="var(--chart-cat-1)" stroke="#fff" stroke-width="2"></circle>
    <text x="503.5" y="253" text-anchor="middle" font-size="10">Tropicale</text>
    <text class="mark-label" x="503.5" y="270" text-anchor="middle" fill="var(--chart-cat-1)" font-size="12">2024</text>
    </g>

    <!-- 2024 Olam/OFI Firebaugh (above, rust, close tier) -->
    <g class="tl-event" data-category="closure">
    <line x1="516.0" y1="330" x2="516.0" y2="315" class="axis-line"></line>
    <circle class="chart-hit" tabindex="0" role="button" data-label="2024 — Olam/OFI closes Firebaugh plant (dried onion/parsley), western Fresno County; 275 jobs" data-value="Closure" data-key-color="var(--chart-cat-1)" data-sourcing="WARN filing plus local/trade-press reporting." cx="516.0" cy="330" r="6" fill="var(--chart-cat-1)" stroke="#fff" stroke-width="2"></circle>
    <text x="516.0" y="288" text-anchor="middle" font-size="10">Firebaugh</text>
    <text class="mark-label" x="516.0" y="305" text-anchor="middle" fill="var(--chart-cat-1)" font-size="12">2024</text>
    </g>

    <!-- 2024 Reyes Coca-Cola Modesto (below, rust, FAR tier -- four
         events land within 11 months here, so this cluster uses all
         four vertical tiers instead of the usual two) -->
    <g class="tl-event" data-category="closure">
    <line x1="534.1" y1="330" x2="534.1" y2="362" class="axis-line"></line>
    <circle class="chart-hit" tabindex="0" role="button" data-label="2024 — Reyes Coca-Cola Bottling closes Modesto facility, Stanislaus County; 101 jobs" data-value="Closure" data-key-color="var(--chart-cat-1)" data-sourcing="WARN filing, confirmed directly against the official state WARN report." cx="534.1" cy="330" r="6" fill="var(--chart-cat-1)" stroke="#fff" stroke-width="2"></circle>
    <text class="mark-label" x="534.1" y="378" text-anchor="middle" fill="var(--chart-cat-1)" font-size="12">2024</text>
    <text x="534.1" y="394" text-anchor="middle" font-size="10">Coca-Cola</text>
    </g>

    <!-- 2025 Foster Farms Turlock (above, rust, far tier) -->
    <g class="tl-event" data-category="closure">
    <line x1="555.2" y1="330" x2="555.2" y2="280" class="axis-line"></line>
    <circle class="chart-hit" tabindex="0" role="button" data-label="2025 — Foster Farms ends fresh-turkey operations, Turlock, Stanislaus County; 478–519 jobs" data-value="Closure" data-key-color="var(--chart-cat-1)" data-sourcing="WARN filing, confirmed directly against the official state WARN report, plus trade-press reporting." cx="555.2" cy="330" r="6" fill="var(--chart-cat-1)" stroke="#fff" stroke-width="2"></circle>
    <text x="555.2" y="253" text-anchor="middle" font-size="10">Turlock</text>
    <text class="mark-label" x="555.2" y="270" text-anchor="middle" fill="var(--chart-cat-1)" font-size="12">2025</text>
    </g>

    <!-- 2025 Del Monte Hanford, effective 28 Mar 2025 (above, rust, close tier, start-anchored: the Turlock line sits just left) -->
    <g class="tl-event" data-category="closure">
    <line x1="571.2" y1="330" x2="571.2" y2="315" class="axis-line"></line>
    <circle class="chart-hit" tabindex="0" role="button" data-label="2025 — Del Monte closes Hanford tomato plant, Kings County; 378–500+ jobs" data-value="Closure" data-key-color="var(--chart-cat-1)" data-sourcing="WARN filing plus local/trade-press reporting." cx="571.2" cy="330" r="6" fill="var(--chart-cat-1)" stroke="#fff" stroke-width="2"></circle>
    <text class="mark-label" x="571.2" y="305" text-anchor="start" fill="var(--chart-cat-1)" font-size="12">2025</text>
    <text x="571.2" y="288" text-anchor="start" font-size="10">Hanford</text>
    </g>

    <!-- 2025 Del Monte Chapter 11 (below, denim, close tier) -->
    <g class="tl-event" data-category="bankruptcy">
    <line x1="596.4" y1="330" x2="596.4" y2="345" class="axis-line"></line>
    <circle class="chart-hit" tabindex="0" role="button" data-label="2025 — Del Monte Foods files Chapter 11" data-value="Bankruptcy" data-key-color="var(--chart-cat-2)" data-sourcing="Company bankruptcy filing, July 2025." cx="596.4" cy="330" r="6" fill="var(--chart-cat-2)" stroke="#fff" stroke-width="2"></circle>
    <text class="mark-label" x="596.4" y="360" text-anchor="middle" fill="var(--chart-cat-2)" font-size="12">2025</text>
    <text x="596.4" y="376" text-anchor="middle" font-size="10">Ch. 11</text>
    </g>

    <!-- 2025-26 Leprino Foods Lemoore East (above, rust, close tier) -->
    <g class="tl-event" data-category="closure">
    <line x1="647.1" y1="330" x2="647.1" y2="315" class="axis-line"></line>
    <circle class="chart-hit" tabindex="0" role="button" data-label="2025–26 — Leprino Foods closes Lemoore East mozzarella plant, Kings County; 368 jobs (268 effective Jan. 2026, 100 effective Dec. 2026)" data-value="Closure" data-key-color="var(--chart-cat-1)" data-sourcing="WARN filings (confirmed directly against the official state WARN report) plus local news (KMPH, Fresno Bee)." cx="647.1" cy="330" r="6" fill="var(--chart-cat-1)" stroke="#fff" stroke-width="2"></circle>
    <text x="647.1" y="288" text-anchor="middle" font-size="10">Lemoore (dairy)</text>
    <text class="mark-label" x="647.1" y="305" text-anchor="middle" fill="var(--chart-cat-1)" font-size="12">2025–26</text>
    </g>

    <!-- 2026 Del Monte Modesto/Hughson (above, rust, far tier, end-anchor) -->
    <g class="tl-event" data-category="closure">
    <line x1="668.1" y1="330" x2="668.1" y2="280" class="axis-line"></line>
    <circle class="chart-hit" tabindex="0" role="button" data-label="2026 — Del Monte closes Modesto/Hughson canneries, Stanislaus County; 765 jobs" data-value="Closure" data-key-color="var(--chart-cat-1)" data-sourcing="Multiple independent news outlets, federal aid records." cx="668.1" cy="330" r="6" fill="var(--chart-cat-1)" stroke="#fff" stroke-width="2"></circle>
    <text x="668.1" y="253" text-anchor="end" font-size="10">Modesto/Hughson</text>
    <text class="mark-label" x="668.1" y="270" text-anchor="end" fill="var(--chart-cat-1)" font-size="12">2026</text>
    </g>

    <text x="70" y="402" text-anchor="start" font-size="10" fill="var(--chart-muted)">2020</text>
    <text x="740" y="402" text-anchor="end" font-size="10" fill="var(--chart-muted)">2027</text>
  </svg>
  <div class="chart-legend">
    <span class="chart-legend-item"><span class="chart-legend-swatch" style="background:var(--chart-cat-3)"></span>Founding / ownership precedent</span>
    <span class="chart-legend-item"><span class="chart-legend-swatch" style="background:var(--chart-cat-2)"></span>Bankruptcy filing / policy</span>
    <span class="chart-legend-item"><span class="chart-legend-swatch" style="background:var(--chart-cat-1)"></span>Plant closure / mass layoff</span>
  </div>
  <div class="tl-detail" id="tl-detail">
    <p class="tl-detail-empty">Click or tap any point on the timeline above for its full description and sourcing.</p>
  </div>
  <details class="chart-table-toggle">
    <summary>View as table, with sourcing notes</summary>
    <table>
      <thead><tr><th>Year</th><th>Event</th><th>Sourcing</th></tr></thead>
      <tbody>
        <tr><td>1912</td><td>Libby, McNeill &amp; Libby cannery built, Sacramento</td><td>Well documented</td></tr>
        <tr><td>1931</td><td>Bercut-Richards cannery founded, Sacramento</td><td>Well documented</td></tr>
        <tr><td>1966–67</td><td>Forty Acres becomes UFW headquarters; Farm Worker Cooperative founded, Delano</td><td>NPS National Historic Landmark nomination (2008)</td></tr>
        <tr><td>~1982</td><td>Libby cannery closes, Sacramento</td><td><strong>Thin.</strong> No contemporaneous news source located; exact year unconfirmed (early-1980s range, building NRHP-listed March 1982)</td></tr>
        <tr><td>1992</td><td>Lindsay Olive Growers closes its olive cannery, Lindsay, Tulare County; the world's largest olive-packing operation at its peak (~500 jobs); closure-year headcount not confirmed</td><td>Sun-Gazette (Tulare County) retrospective coverage; employment at closure not independently confirmed</td></tr>
        <tr><td>1993</td><td>Bercut-Richards cannery closes, Sacramento</td><td><strong>Thin.</strong> No contemporaneous 1993 news source located; drawn from retrospective secondary sources</td></tr>
        <tr><td>2000</td><td>Tri Valley Growers files Chapter 11; ~11,000 Central Valley jobs lost</td><td>UC Davis Giannini Foundation (2004), Journal of Cooperatives (2009), cross-verified job figure</td></tr>
        <tr><td>2010</td><td>Land O'Lakes closes its Tulare cheese plant, Tulare County; 80 jobs</td><td>Secondary WARN tracker, not independently verified; trade-press reporting</td></tr>
        <tr><td>2012</td><td>Dawn Foods closes its Modesto bakeries, Stanislaus County; 265 jobs</td><td>Secondary WARN tracker, not independently verified; trade-press and local-news reporting</td></tr>
        <tr><td>2012–13</td><td>Campbell Soup closes Sacramento plant; 700 jobs</td><td>Company press release plus three independent local-news outlets</td></tr>
        <tr><td>2012</td><td>Patterson Vegetable Company closes, Stanislaus County; 1,015 jobs (WARN total)</td><td>Secondary WARN tracker, not independently verified; local-news reporting</td></tr>
        <tr><td>2014</td><td>California's Sustainable Groundwater Management Act (SGMA) signed into law</td><td>Public legislative record</td></tr>
        <tr><td>2016</td><td>ConAgra closes its Hunt-Wesson plant in Helm, Fresno County; 102 jobs</td><td>Trade-press reporting on the company's state WARN filing, not independently verified</td></tr>
        <tr><td>2020</td><td>Olam closes Lemoore tomato plant, Kings County; 567 jobs</td><td>WARN filing, confirmed directly against the official state WARN report, plus trade-press reporting</td></tr>
        <tr><td>2023</td><td>Lacey Milling Co. closes, Hanford, Kings County; founded 1887, the longest-running facility in this record</td><td>Hanford Sentinel, confirmed directly, plus the paper's own 1887-2023 historical archive</td></tr>
        <tr><td>2024</td><td>Prima Wawona closes its Cutler packing house, Tulare County; 5,411 jobs company-wide</td><td>Extensive news coverage and company statements; no official WARN filing found in this project's archive</td></tr>
        <tr><td>2024</td><td>Tropicale Foods closes Modesto ice-cream plant, Stanislaus County; 168–290 jobs</td><td>WARN filing, confirmed directly against the official state WARN report, plus local/national news coverage</td></tr>
        <tr><td>2024</td><td>Olam/OFI closes Firebaugh plant; 275 jobs</td><td>WARN filing plus local/trade-press reporting</td></tr>
        <tr><td>2024</td><td>Reyes Coca-Cola Bottling closes Modesto facility, Stanislaus County; 101 jobs</td><td>WARN filing, confirmed directly against the official state WARN report</td></tr>
        <tr><td>2025</td><td>Foster Farms ends fresh-turkey operations, Turlock, Stanislaus County; 478–519 jobs</td><td>WARN filing, confirmed directly against the official state WARN report, plus trade-press reporting</td></tr>
        <tr><td>2025</td><td>Del Monte closes Hanford tomato plant, Kings County; 378–500+ jobs</td><td>WARN filing (effective March 28, 2025) plus local/trade-press reporting</td></tr>
        <tr><td>2025</td><td>Del Monte Foods files Chapter 11</td><td>Company bankruptcy filing, July 2025</td></tr>
        <tr><td>2025–26</td><td>Leprino Foods closes Lemoore East mozzarella plant, Kings County; 368 jobs</td><td>WARN filings, confirmed directly against the official state WARN report, plus local news (KMPH, Fresno Bee)</td></tr>
        <tr><td>2026</td><td>Del Monte closes Modesto/Hughson canneries, Stanislaus County; 765 jobs</td><td>Multiple independent news outlets, federal aid records</td></tr>
      </tbody>
    </table>
    <p class="chart-source">* Flagged in our sourcing notes as thinly documented — see <a href="data.md">Data</a> for the full access-limitations writeup (pre-1995 regional newspaper archives are not freely web-indexed, which is the single biggest limiting factor for the two earliest closures above).</p>
  </details>
  <p class="chart-source">Sources: UC Davis Giannini Foundation of Agricultural Economics; company press releases and SEC filings; WARN Act filings; Modesto Focus, KTLA, ABC30, San Joaquin Valley Sun, and other local/trade reporting; National Park Service NHL nomination records. See <a href="data.md">Data</a> for the full citation list.</p>
</div>
<script>
(function () {
  var chart = document.getElementById("timeline-chart");
  var detail = document.getElementById("tl-detail");

  // Category filter: dim non-matching events rather than hiding them, so
  // the overall shape of the 114-year span stays visible.
  var filterBtns = chart.querySelectorAll(".layer-toggle-btn");
  var events = chart.querySelectorAll(".tl-event");
  filterBtns.forEach(function (btn) {
    btn.addEventListener("click", function () {
      filterBtns.forEach(function (b) {
        b.classList.toggle("active", b === btn);
        b.setAttribute("aria-pressed", b === btn ? "true" : "false");
      });
      var cat = btn.getAttribute("data-category");
      events.forEach(function (g) {
        var match = cat === "all" || g.getAttribute("data-category") === cat;
        g.classList.toggle("tl-dimmed", !match);
      });
    });
  });

  // Click-to-pin: hover already shows a quick tooltip (shared site-wide
  // script); clicking pins the full description, sourcing confidence, and
  // a jump-link to the matching photo where one exists on this page.
  function selectEvent(circle) {
    chart.querySelectorAll(".chart-hit").forEach(function (c) {
      c.classList.remove("tl-selected");
    });
    circle.classList.add("tl-selected");

    var label = circle.getAttribute("data-label");
    var sourcing = circle.getAttribute("data-sourcing");
    var photoId = circle.getAttribute("data-photo-id");
    var color = circle.getAttribute("data-key-color");

    detail.innerHTML = "";
    detail.style.borderLeftColor = color;

    var eventP = document.createElement("p");
    eventP.className = "tl-detail-event";
    eventP.textContent = label;
    detail.appendChild(eventP);

    var sourcingP = document.createElement("p");
    sourcingP.className = "tl-detail-sourcing";
    var strong = document.createElement("strong");
    strong.textContent = "Sourcing: ";
    sourcingP.appendChild(strong);
    sourcingP.appendChild(document.createTextNode(sourcing));
    detail.appendChild(sourcingP);

    if (photoId) {
      var link = document.createElement("a");
      link.className = "tl-detail-photo";
      link.href = "#" + photoId;
      link.textContent = "See the photograph ↓";
      detail.appendChild(link);
    }
  }

  chart.querySelectorAll(".chart-hit").forEach(function (circle) {
    circle.addEventListener("click", function () { selectEvent(circle); });
    circle.addEventListener("keydown", function (e) {
      if (e.key === "Enter" || e.key === " ") {
        e.preventDefault();
        selectEvent(circle);
      }
    });
  });
})();
</script>

<div class="figure-pair">
  <figure class="figure">
    <img src="/assets/photos/04-sacramento-cannery-family-1936.jpg" alt="A Tennessee migrant family's camp on the American River near Sacramento, 1936. The mother worked in a fruit cannery.">
    <figcaption class="figure-caption"><strong>American River camp, Sacramento, 1936.</strong> A Tennessee family who came to California in 1935 — the mother worked in a fruit cannery alongside walnut, tomato, and peach work. <span class="figure-source">Dorothea Lange, Farm Security Administration. Public domain, Library of Congress.</span></figcaption>
  </figure>
  <figure class="figure">
    <img src="/assets/photos/05-shafter-cannery-union-1938.jpg" alt="A night street meeting in Shafter, California, 1938, where an organizer for the United Cannery Agricultural Packing and Allied Workers of America addresses a crowd.">
    <figcaption class="figure-caption"><strong>Shafter, California, 1938.</strong> A cannery and agricultural workers' union organizer addresses a night street meeting — nearly three decades before the UFW's own Delano organizing a few miles away. The strike this meeting was part of failed. <span class="figure-source">Dorothea Lange, Farm Security Administration. Public domain, Library of Congress.</span></figcaption>
  </figure>
</div>

<figure class="figure" id="photo-forty-acres">
  <img src="/assets/photos/07-forty-acres-clinic-habs.jpg" alt="The Rodrigo Terronez Memorial Clinic building at the Forty Acres site in Delano, California, mission-style architecture with a red tile roof.">
  <figcaption class="figure-caption"><strong>Forty Acres, Delano — the Rodrigo Terronez Memorial Clinic.</strong> No public-domain photo of the 1966–67 opening itself survives in the archives we checked (the only images we found were rights-restricted). This federal historic-documentation photo of the site itself is the substitute: the building the United Farm Workers raised as an explicit attempt at cooperative economic ownership, not just collective bargaining. <span class="figure-source">Historic American Buildings Survey, National Park Service. Public domain, Library of Congress.</span></figcaption>
</figure>

### Groundwater: a different geography

Hanford and Corcoran are both Kings County — but they sit in two different **groundwater subbasins**, which follow hydrology, not county lines. A water map of this region has to use its own geography, not the county map above.

<script src="https://cdn.jsdelivr.net/npm/d3@7/dist/d3.min.js"></script>
<div class="chart" id="gw-map-chart">
  <p class="chart-title" id="gw-map-title">Depth to groundwater, by subbasin</p>
  <p class="chart-subtitle" id="gw-map-subtitle">Most recent reading, averaged across all wells with data since 2023</p>
  <div class="layer-toggle" role="group" aria-label="Choose which groundwater measure the map shows">
    <button type="button" class="layer-toggle-btn active" data-layer="depth">Depth to groundwater (by year)</button>
    <button type="button" class="layer-toggle-btn" data-layer="change">Change since 2015</button>
  </div>
  <div class="time-slider" id="gw-time-slider">
    <label for="gw-year-range">Year: <strong id="gw-year-label">2026</strong></label>
    <input type="range" id="gw-year-range" min="1950" max="2026" step="1" value="2026">
    <div class="time-slider-ends"><span>1950</span><span>2026</span></div>
  </div>
  <div id="gw-map-svg-container" style="min-height:300px; position:relative;">
    <div class="map-zoom-controls">
      <button type="button" class="map-zoom-btn" data-zoom="in" aria-label="Zoom in">+</button>
      <button type="button" class="map-zoom-btn" data-zoom="out" aria-label="Zoom out">&minus;</button>
      <button type="button" class="map-zoom-btn map-zoom-reset" data-zoom="reset" aria-label="Reset zoom">Reset</button>
    </div>
    <div id="gw-locator-container" class="map-locator">
      <div id="gw-locator-svg"></div>
      <p class="map-locator-caption">Where this sits in California</p>
    </div>
  </div>
  <div class="chart-legend map-legend" id="gw-map-legend"></div>
  <details class="chart-table-toggle">
    <summary>View as table</summary>
    <table>
      <thead><tr><th>Subbasin</th><th>Current depth to groundwater</th><th>Wells</th><th>Change since 2015</th><th>Paired wells</th></tr></thead>
      <tbody>
        <tr><td><strong>Kings Subbasin</strong> (Hanford)</td><td>131.0 ft</td><td>229</td><td>−11.2 ft (shallower)</td><td>71</td></tr>
        <tr><td><strong>Tulare Lake Subbasin</strong> (Corcoran)</td><td>176.6 ft</td><td>73</td><td>−2.6 ft (shallower)</td><td>23</td></tr>
      </tbody>
    </table>
  </details>
  <p class="chart-source" id="gw-map-source">Subbasin boundaries: DWR Bulletin 118, via CA GIS open-data portal. County lines shown for reference: U.S. Census Bureau via us-atlas. Terrain: Natural Earth 1:50m Gray Earth. Groundwater: DWR periodic groundwater level measurements. See <a href="data.md">Data</a>.</p>
</div>

**The long arc, scrub the slider to see it**: both subbasins have gotten dramatically deeper since 1950 — Kings Subbasin from 38 ft to 131 ft (roughly 3.4x), Tulare Lake Subbasin from 38 ft to 173 ft (roughly 4.6x) — a real, 76-year decline consistent with the broader SGMA story this section opened with.

**An honest complication, not smoothed over**: the "Change since 2015" layer (a careful, same-well paired comparison) shows both subbasins getting *shallower* in just the last decade, not deeper — and a simpler year-to-year average comparison using the slider above disagrees with that paired method about Kings Subbasin's recent *direction* entirely. The two methods use different, non-identical sets of wells (the monitoring network itself has shrunk over time — Kings Subbasin alone went from 544 reporting wells in 1950 to 193 in 2026), and we don't have a confident answer for which is closer to the truth. We'd rather show you the disagreement than quietly pick the number that fits the narrative. Full method and the real numbers behind both claims: [Data](data.md).

<div class="figure-pair">
  <figure class="figure" id="photo-corcoran-picket-line">
    <img src="/assets/photos/01-corcoran-picket-line-1933.jpg" alt="Trucks loaded with striking cotton workers in a 1933 picket line near Corcoran, California, one truck marked with a hand-lettered DON'T SCAB sign.">
    <figcaption class="figure-caption"><strong>Corcoran, California, October 1933.</strong> A picket line during that year's statewide cotton strike — the same town this section's Tulare Lake Subbasin map is named for. <span class="figure-source">Farm Security Administration. Public domain, Library of Congress.</span></figcaption>
  </figure>
  <figure class="figure" id="photo-corcoran-housing-sjv">
    <img src="/assets/photos/02-corcoran-cotton-housing-sjv-bg-1936.jpg" alt="Rows of wooden company housing for cotton pickers south of Corcoran, California, with the open San Joaquin Valley in the background, 1936.">
    <figcaption class="figure-caption"><strong>South of Corcoran, 1936.</strong> Company housing for cotton pickers, the San Joaquin Valley's open land running to the horizon behind it — the same land this groundwater map now tracks by the foot. <span class="figure-source">Dorothea Lange, Farm Security Administration. Public domain, Library of Congress.</span></figcaption>
  </figure>
</div>

<script>
(function () {
  var gwLayers = {
    depth: {
      title: "Depth to groundwater, by subbasin",
      subtitle: "Annual average, by year selected below",
      byId: {
        "5-022.08": {name: "Kings Subbasin", note: "Hanford", value: 131.4},
        "5-022.12": {name: "Tulare Lake Subbasin", note: "Corcoran", value: 173.2}
      },
      diverging: false,
      // Gold family, light->dark -- the project's third validated series hue.
      ramp: ["#f9ecd2", "#e8c87a", "#c9960f", "#9a7108", "#6b4e05"],
      domain: [30, 235],
      format: function (v) { return v.toFixed(1) + " ft"; },
      tooltipLabel: "Depth to groundwater",
      legendLow: "Shallower",
      legendHigh: "Deeper",
      source: 'Subbasin boundaries: DWR Bulletin 118, via CA GIS open-data portal. County lines shown for reference: U.S. Census Bureau via us-atlas. Terrain: Natural Earth 1:50m Gray Earth. Groundwater: DWR periodic groundwater level measurements, annual average by well. See <a href="data.md">Data</a>.'
    },
    change: {
      title: "Change in groundwater depth since 2015, by subbasin",
      subtitle: "Paired per-well comparison, 2015 vs. most recent reading since 2023 — negative = shallower = recovery",
      byId: {
        "5-022.08": {name: "Kings Subbasin", note: "Hanford", value: -11.2},
        "5-022.12": {name: "Tulare Lake Subbasin", note: "Corcoran", value: -2.6}
      },
      diverging: true,
      // Diverging: rust (decline) <-> neutral <-> denim (recovery) -- the
      // project's validated diverging pair.
      ramp: ["#7a2415", "#c23b1f", "#ece6d6", "#0e86a8", "#0a5c73"],
      domain: [-15, 15],
      format: function (v) { return (v > 0 ? "+" : "−") + Math.abs(v).toFixed(1) + " ft"; },
      tooltipLabel: "Change since 2015",
      legendLow: "Decline (deeper)",
      legendHigh: "Recovery (shallower)",
      source: 'Subbasin boundaries: DWR Bulletin 118, via CA GIS open-data portal. County lines shown for reference: U.S. Census Bureau via us-atlas. Terrain: Natural Earth 1:50m Gray Earth. Groundwater: DWR periodic groundwater level measurements, paired per-well comparison. See <a href="data.md">Data</a>.'
    }
  };

  var gwContainer = document.getElementById("gw-map-svg-container");
  var gwWidth = gwContainer.clientWidth || 700, gwHeight = 300;
  var gwSvg = null, gwZoomG = null, gwPath = null;

  // Shared zoom-button wiring: + / - step by a fixed factor, Reset
  // returns to the identity transform. Wheel-zoom is off (see the zoom
  // behavior's filter below) so scrolling past the map scrolls the
  // page, not the map.
  function setupZoomControls(container, svg, zoomBehavior) {
    var controls = container.querySelector(".map-zoom-controls");
    if (!controls) return;
    controls.querySelectorAll(".map-zoom-btn").forEach(function (btn) {
      btn.addEventListener("click", function () {
        var action = btn.getAttribute("data-zoom");
        if (action === "in") svg.transition().duration(200).call(zoomBehavior.scaleBy, 1.5);
        else if (action === "out") svg.transition().duration(200).call(zoomBehavior.scaleBy, 1 / 1.5);
        else svg.transition().duration(200).call(zoomBehavior.transform, d3.zoomIdentity);
      });
    });
  }

  function gwColorFor(layer, v) {
    if (layer.diverging) {
      var half = Math.max(Math.abs(layer.domain[0]), Math.abs(layer.domain[1]));
      var t = Math.max(-1, Math.min(1, v / half));
      var idx = Math.round((1 - t) / 2 * (layer.ramp.length - 1));
      return layer.ramp[idx];
    }
    var t2 = Math.max(0, Math.min(1, (v - layer.domain[0]) / (layer.domain[1] - layer.domain[0])));
    var idx2 = Math.min(layer.ramp.length - 1, Math.floor(t2 * layer.ramp.length));
    return layer.ramp[idx2];
  }

  function gwRender(layerKey) {
    var layer = gwLayers[layerKey];
    document.getElementById("gw-map-title").textContent = layer.title;
    document.getElementById("gw-map-subtitle").textContent = layer.subtitle;
    document.getElementById("gw-map-source").innerHTML = layer.source;
    document.querySelectorAll("#gw-map-chart .layer-toggle-btn").forEach(function (btn) {
      btn.classList.toggle("active", btn.getAttribute("data-layer") === layerKey);
      btn.setAttribute("aria-pressed", btn.getAttribute("data-layer") === layerKey ? "true" : "false");
    });

    gwSvg.selectAll("path.subbasin")
      .attr("fill", function (d) { return gwColorFor(layer, layer.byId[d.properties.Basin_Subbasin_Number].value); })
      .attr("data-label", function (d) {
        var info = layer.byId[d.properties.Basin_Subbasin_Number];
        return info.name + " (" + info.note + ")";
      })
      .attr("data-value", function (d) { return layer.tooltipLabel + ": " + layer.format(layer.byId[d.properties.Basin_Subbasin_Number].value); })
      .attr("data-key-color", function (d) { return gwColorFor(layer, layer.byId[d.properties.Basin_Subbasin_Number].value); });

    function textColorFor(d) {
      var v = layer.byId[d.properties.Basin_Subbasin_Number].value;
      var t = layer.diverging
        ? Math.abs(v) / Math.max(Math.abs(layer.domain[0]), Math.abs(layer.domain[1]))
        : (v - layer.domain[0]) / (layer.domain[1] - layer.domain[0]);
      return t > 0.55 ? "#fff" : null; // null -> fall back to the CSS default (ink)
    }

    gwSvg.selectAll("text.subbasin-label")
      .style("fill", function (d) { return textColorFor(d) || "var(--chart-text-primary)"; })
      .text(function (d) { return layer.byId[d.properties.Basin_Subbasin_Number].name; });

    gwSvg.selectAll("text.subbasin-value")
      .style("fill", function (d) { return textColorFor(d) || "var(--chart-text-secondary)"; })
      .text(function (d) { return layer.format(layer.byId[d.properties.Basin_Subbasin_Number].value); });

    var legend = document.getElementById("gw-map-legend");
    var swatches = "";
    for (var i = 0; i < layer.ramp.length; i++) {
      swatches += '<span style="display:inline-block;width:22px;height:14px;background:' + layer.ramp[i] + ';border:1px solid var(--ink);"></span>';
    }
    legend.innerHTML = '<span>' + layer.legendLow + '</span>' + swatches + '<span>' + layer.legendHigh + '</span>';
  }

  var gwAnnual = null; // {subbasin: {year: {depth, wells}}}, loaded below

  // Natural Earth 1:50m Gray Earth, pre-warped to true Web Mercator --
  // see the-index.md's TERRAIN constant for the full explanation. Same
  // source image and bounds reused here: the two-corner placement is
  // exact against this map's own projection regardless of its zoom.
  var GW_TERRAIN = {
    url: "/assets/data/ca-terrain.png",
    lon0: -125.21666666667213, lon1: -113.48333333333997,
    lat0: 32.183333333339114, lat1: 42.51666666667141
  };

  function addGwTerrain(svg, projection) {
    var topLeft = projection([GW_TERRAIN.lon0, GW_TERRAIN.lat1]);
    var bottomRight = projection([GW_TERRAIN.lon1, GW_TERRAIN.lat0]);
    svg.append("image")
      .attr("class", "map-terrain")
      .attr("href", GW_TERRAIN.url)
      .attr("x", topLeft[0]).attr("y", topLeft[1])
      .attr("width", bottomRight[0] - topLeft[0])
      .attr("height", bottomRight[1] - topLeft[1])
      .attr("preserveAspectRatio", "none");
  }

  function buildGwLocator(subbasinGeo, caGeo) {
    var mount = document.getElementById("gw-locator-svg");
    if (!mount) return;
    var size = 108;
    var locSvg = d3.select(mount).append("svg")
      .attr("viewBox", "0 0 " + size + " " + size)
      .attr("role", "img")
      .attr("aria-label", "Locator map showing where the Kings and Tulare Lake subbasins sit within California");

    var locProjection = d3.geoMercator().fitExtent([[5, 5], [size - 5, size - 5]], caGeo);
    var locPath = d3.geoPath(locProjection);

    locSvg.append("path")
      .datum(caGeo.features[0])
      .attr("d", locPath)
      .attr("fill", "var(--chart-surface)")
      .attr("stroke", "var(--ink)")
      .attr("stroke-width", 1);

    var center = d3.geoCentroid(subbasinGeo);
    var xy = locProjection(center);
    if (xy) {
      locSvg.append("circle")
        .attr("cx", xy[0]).attr("cy", xy[1])
        .attr("r", 5)
        .attr("fill", "var(--chart-cat-1)")
        .attr("stroke", "var(--ink)")
        .attr("stroke-width", 1.25);
    }
  }

  function gwApplyYear(year) {
    if (!gwAnnual) return;
    var idByKey = {"kings": "5-022.08", "tulare-lake": "5-022.12"};
    Object.keys(idByKey).forEach(function (key) {
      var rec = gwAnnual[key] && gwAnnual[key][year];
      if (rec) gwLayers.depth.byId[idByKey[key]].value = rec.depth;
    });
    gwLayers.depth.subtitle = "Annual average, " + year;
    document.getElementById("gw-year-label").textContent = year;
  }

  Promise.all([
    fetch("/assets/data/kings-tulare-lake-subbasins.geojson").then(function (r) { return r.json(); }),
    fetch("/assets/data/subbasin_annual_depth_to_groundwater.json").then(function (r) { return r.json(); }),
    fetch("/assets/data/california-counties.geojson").then(function (r) { return r.json(); })
  ])
    .then(function (results) {
      var geo = results[0];
      gwAnnual = results[1];
      var countyRef = results[2];
      gwApplyYear(document.getElementById("gw-year-range").value);

      gwSvg = d3.select(gwContainer).append("svg")
        .attr("viewBox", "0 0 " + gwWidth + " " + gwHeight)
        .attr("role", "img")
        .attr("aria-label", "Map of the Kings and Tulare Lake groundwater subbasins, shaded by a selectable groundwater measure, with county lines shown for reference. Scroll-wheel zoom is off; use the on-map zoom buttons, drag to pan, or pinch to zoom.");

      var gwProjection = d3.geoMercator().fitExtent([[20, 20], [gwWidth - 20, gwHeight - 20]], geo);
      gwPath = d3.geoPath(gwProjection);

      gwZoomG = gwSvg.append("g").attr("class", "zoom-g");

      addGwTerrain(gwZoomG, gwProjection);

      // Every California county, for reference only -- the whole point
      // of this map is that subbasins don't follow county lines. All 58
      // drawn equally (not just the four this case study currently
      // tracks); dashed, unfilled, no label.
      gwZoomG.selectAll("path.county-ref")
        .data(countyRef.features)
        .enter()
        .append("path")
        .attr("class", "county-ref")
        .attr("d", gwPath)
        .attr("vector-effect", "non-scaling-stroke")
        .attr("fill", "none")
        .attr("stroke", "var(--chart-text-secondary)")
        .attr("stroke-width", 1)
        .attr("stroke-dasharray", "4,3");

      gwZoomG.selectAll("path.subbasin")
        .data(geo.features)
        .enter()
        .append("path")
        .attr("class", "subbasin chart-hit")
        .attr("d", gwPath)
        .attr("vector-effect", "non-scaling-stroke")
        .attr("stroke", "var(--ink)")
        .attr("stroke-width", 2.5);

      gwZoomG.selectAll("text.subbasin-label")
        .data(geo.features)
        .enter()
        .append("text")
        .attr("class", "subbasin-label mark-label")
        .attr("x", function (d) { return gwPath.centroid(d)[0]; })
        .attr("y", function (d) { return gwPath.centroid(d)[1]; })
        .attr("text-anchor", "middle")
        .attr("font-size", 13)
        .attr("fill", "var(--chart-text-primary)");

      gwZoomG.selectAll("text.subbasin-value")
        .data(geo.features)
        .enter()
        .append("text")
        .attr("class", "subbasin-value")
        .attr("x", function (d) { return gwPath.centroid(d)[0]; })
        .attr("y", function (d) { return gwPath.centroid(d)[1] + 16; })
        .attr("text-anchor", "middle")
        .attr("font-size", 11)
        .attr("fill", "var(--chart-text-secondary)");

      gwSvg.append("rect")
        .attr("class", "map-frame")
        .attr("x", 0.75).attr("y", 0.75)
        .attr("width", gwWidth - 1.5).attr("height", gwHeight - 1.5)
        .attr("fill", "none")
        .attr("stroke", "var(--map-frame)")
        .attr("stroke-width", 1.5);

      var gwZoomBehavior = d3.zoom()
        .scaleExtent([1, 8])
        .translateExtent([[0, 0], [gwWidth, gwHeight]])
        .filter(function (event) { return event.type !== "wheel"; })
        .on("zoom", function (event) { gwZoomG.attr("transform", event.transform); });
      gwSvg.call(gwZoomBehavior);

      setupZoomControls(gwContainer, gwSvg, gwZoomBehavior);

      fetch("/assets/data/california-outline.geojson")
        .then(function (r) { return r.json(); })
        .then(function (caGeo) { buildGwLocator(geo, caGeo); });

      gwRender("depth");

      var slider = document.getElementById("gw-year-range");
      slider.addEventListener("input", function () {
        gwApplyYear(slider.value);
        gwRender("depth");
      });

      document.querySelectorAll("#gw-map-chart .layer-toggle-btn").forEach(function (btn) {
        btn.addEventListener("click", function () {
          var layerKey = btn.getAttribute("data-layer");
          document.getElementById("gw-time-slider").style.display = layerKey === "depth" ? "" : "none";
          if (layerKey === "depth") gwApplyYear(slider.value);
          gwRender(layerKey);
        });
      });
    });
})();
</script>

## Case studies, by county and year

Four counties, {{closures:words}} documented closures so far — each gets its own page: what happened, the full citation trail, and an honest accounting of what we know (and don't) about its aftermath. Five research passes built this list: a systematic review of every Fresno, Stanislaus, and Tulare County WARN filing since 2014 (which is how most of the 2024–2026 closures below were found, rather than news search alone), a second pass searching specifically for 2000–2020 closures (which turned up four previously undocumented events, proof the pattern didn't start in 2020), a third pass that found Prima Wawona's 5,411-job liquidation — the largest closure in this project's record, and one the WARN-filing review itself missed entirely, because no official WARN filing for it exists in the archive this project checked — a fourth pass, direct full-text search of the Hanford Sentinel's own historical archive, which found a 136-year-old flour mill no other method had turned up, and a fifth pass, direct full-text search of the Modesto Bee, Hanford Sentinel, and Visalia Times-Delta/Tulare Advance-Register archives, which pushed every county's documented record back to 1991–1993 and surfaced ten more closures, including this project's starkest unresolved job-count discrepancy (Seneca Foods, Modesto).

These are closures — individual plants going dark, and in most cases their capacity moving to a larger owner rather than disappearing. For what's happening to many of these same counties' communities *while the industry is still here*, see [Water Insecurity](water-insecurity.md), documenting the overlap between farm-labor reliance and unsafe or unreliable drinking water, [Environmental Impact](environmental-impact.md) for what commodity agriculture's operation has done to the land and water system itself, and [Consolidation](consolidation.md) for what's happening to who owns this industry while it closes these plants.

### Kings County

{{closures-kings:Words}} closures across thirty-three years, all landing on just two towns, Hanford and Lemoore, plus a third dairy-processing exit found in Hanford's own historical record — the clearest evidence in this project that the pattern compounds within a single place rather than just spreading across the region, and that it isn't new. Two of the {{closures-kings:words}} — a 136-year-old flour mill and a 1993 dairy plant — were found through direct historical-newspaper research, not the WARN-filing review that caught the others.

- **1993** — [Safeway closes its Hanford milk plant](case-studies/kings-1993-safeway-hanford.md) — 36 jobs
- **2020** — [Olam's Lemoore tomato plant closes](case-studies/kings-2020-olam-lemoore.md) — 567 jobs
- **2023** — [Lacey Milling Co. closes, Hanford](case-studies/kings-2023-lacey-milling-hanford.md) — founded 1887, the longest-running facility in this record
- **2025** — [Del Monte closes its Hanford tomato plant](case-studies/kings-2024-del-monte-hanford.md) — 378–500+ jobs
- **2025–26** — [Leprino Foods closes its Lemoore East plant](case-studies/kings-2025-leprino-lemoore.md) — 368 jobs

### Fresno County

{{closures-fresno:Words}} closures across eight years — two full exits a decade apart with the same two-stage shape (a partial downgrade years before the full closure), plus one consolidation where the plant stayed open under a new, Central-Valley-based owner.

- **2016** — [ConAgra closes its Hunt-Wesson plant in Helm](case-studies/fresno-2016-conagra-helm.md) — 102 jobs
- **2024** — [Cargill cuts 178 jobs in Fresno after selling its beef plant](case-studies/fresno-2024-cargill-fresno.md) — a consolidation, not a closure
- **2024** — [OFI closes its Firebaugh plant](case-studies/fresno-2024-ofi-firebaugh.md) — 275 jobs

### Stanislaus County

{{closures-stanislaus:Words}} closures across five distinct clusters spanning thirty-three years — more documented closures than any other county we track, and the deepest, most continuous closure record in this entire project.

- **1993** — [ConAgra closes its Banquet plant in Turlock](case-studies/stanislaus-1993-conagra-banquet-turlock.md) — 600 jobs
- **2007–08** — [Hershey closes its Oakdale candy plant](case-studies/stanislaus-2007-hershey-oakdale.md) — ~575 jobs, moved to Mexico
- **2012** — [Dawn Foods closes its Modesto bakeries](case-studies/stanislaus-2012-dawn-foods-modesto.md) — 265 jobs
- **2012** — [Patterson Vegetable Company closes](case-studies/stanislaus-2012-patterson-vegetable.md) — 1,015 jobs (WARN total), the largest single closure in this record
- **2013–14** — [Post closes its Grape-Nuts plant](case-studies/stanislaus-2013-post-foods-modesto.md) — ~140 jobs
- **2018** — [Seneca Foods closes its Modesto cannery](case-studies/stanislaus-2018-seneca-foods-modesto.md) — 265 or 1,975 jobs, an unresolved discrepancy
- **2024** — [Tropicale Foods closes its Modesto ice-cream plant](case-studies/stanislaus-2024-tropicale-foods-modesto.md) — 168–290 jobs
- **2024** — [Reyes Coca-Cola Bottling closes its Modesto facility](case-studies/stanislaus-2024-reyes-coca-cola-modesto.md) — 101 jobs
- **2025** — [Foster Farms ends fresh-turkey operations in Turlock](case-studies/stanislaus-2025-foster-farms-turlock.md) — 478–519 jobs
- **2025** — [Bronco Wine cuts about 230 jobs in Ceres](case-studies/stanislaus-2025-bronco-wine-ceres.md) — the first wine-industry case in this record
- **2026** — [Del Monte closes its Modesto/Hughson canneries](case-studies/stanislaus-2026-del-monte-modesto-hughson.md) — 765 jobs

### Tulare County

{{closures-tulare:Words}} closures spanning thirty-three years — from a world-class fruit ranch's quiet last act to the largest single job loss documented anywhere in this project.

- **1991** — [Tagus Ranch's raisin plant closes near Tulare](case-studies/tulare-1991-tagus-ranch.md) — 60 jobs
- **1992** — [Kraft closes its Louis Rich turkey plant](case-studies/tulare-1992-kraft-louis-rich-tulare.md) — 1,400 jobs, the largest closure in this county's record
- **1992** — [Lindsay Olive Growers' cannery closes](case-studies/tulare-1992-lindsay-olive-growers-lindsay.md) — once the largest olive-packing operation in the world; reopened and closed twice since under different names, employment figure at this closure not confirmed
- **2010** — [Land O'Lakes closes its Tulare cheese plant](case-studies/tulare-2010-land-olakes-tulare.md) — 80 jobs
- **2024** — [Ruiz Foods closes its Tulare plant](case-studies/tulare-2024-ruiz-foods-tulare.md) — 215 jobs, a consolidation to the company's Dinuba plant
- **2024** — [Prima Wawona closes its Cutler packing house](case-studies/tulare-2024-prima-wawona-cutler.md) — 5,411 jobs company-wide, the largest closure in this record

Tulare carries real, continuing exposure to the same sector beyond these {{closures-tulare:words}} case studies — it appears inside the broader ~60-closure wave that hit the region in 2024. Its current Sector Dependence Index (0.116, 2025) is published on [the Index](the-index.md) regardless of how many case studies exist; we're not waiting on the narrative to publish the number.

## Community studies, by county

The closures above are one half of this project's record. The other half documents what the same kind of community lives with *regardless* of whether a plant ever closes nearby: unsafe or unreliable drinking water, in the same four counties, often in the same towns that supply the region's farm labor. See [Water Insecurity](water-insecurity.md) for the pattern across all of them at once; each town below gets its own page — the full citation trail and an honest accounting of what's resolved and what isn't.

### Fresno County

- [A town of farmworkers, paying for water they won't drink — Cantua Creek](case-studies/fresno-cantua-creek.md) — fewer than 500 people, most of them farmworkers, paying monthly for water they don't trust to drink
- [A state-funded well to outrun arsenic — Caruthers](case-studies/fresno-caruthers.md) — a multi-year, state-funded arsenic-treatment project
- [Thirteen years of arsenic, a treatment plant that never ran — Lanare](case-studies/fresno-lanare.md) — roughly 300 people, 13+ years of contaminated water, 9 of them spent paying off a treatment plant that sat unused
- [A mobile-home park, a lawsuit, and a $200,000 settlement — Shady Lakes](case-studies/fresno-shady-lakes-mhp.md) — Indigenous Mexican farmworker families who sued over water and housing conditions and actually won

### Kings County

- [Two of three wells poisoned with arsenic — Armona](case-studies/kings-armona.md) — ~4,100 people, one well away from losing water supply entirely for years before a fix arrived
- [A farm town importing water through a crumbling pipe — Avenal](case-studies/kings-avenal.md) — surface water imported through aging transmission lines that have failed twice
- [The "Dairy Capital of the World" sues its neighbor — Corcoran](case-studies/kings-corcoran.md) — a city council suing a hundred-year-old neighboring dairy over nitrate contamination, a claim that grew from $8–9 million to $65 million
- [A birth-defect spike and a toxic-waste dump — Kettleman City](case-studies/kings-kettleman-city.md) — a 14-month stretch starting 2007 where the birth-defect rate spiked to roughly eight times baseline, next to the largest hazardous-waste landfill in the western U.S.
- [Black water from the tap — Stratford](case-studies/kings-stratford.md) — a recurring, not one-time, water crisis: discolored tap water, both town wells eventually failing

### Stanislaus County

- [In the worst 4% of the state for water-quality hazard — Cowan Tract](case-studies/stanislaus-cowan-tract.md) — no public water system at all; residents rely entirely on private wells
- [Four wells, four arsenic violations, one consolidation — Keyes](case-studies/stanislaus-keyes.md) — every well exceeded the arsenic limit before consolidation; a new contaminant, 1,2,3-TCP, followed
- [A $1-million-a-year bottled-water program, paid for by the polluters — Salida](case-studies/stanislaus-salida.md) — a state-ordered farm/dairy/city coalition funding bottled water for an estimated 50,000 households
- [Seventy years without drinkable water, at a public school — Westley](case-studies/stanislaus-westley-grayson.md) — Grayson Elementary, built 1952, still without suitable drinking water as of late 2024

### Tulare County

- [Founded by Black settlers in 1908, still fighting arsenic in 2025 — Allensworth](case-studies/tulare-allensworth.md) — California's first town built, financed, and governed entirely by Black settlers; the water fight still isn't finished. Full timeline and town comparison: [the Allensworth per-town page](allensworth.md)
- [A $5.7 million settlement, and the money still unspent — Earlimart](case-studies/tulare-earlimart.md) — 8,000+ residents, roughly 40% below the poverty line, settlement collected three years ago and still unspent on a new well
- [A thousand dry wells in four years — East Porterville](case-studies/tulare-east-porterville.md) — the public face of California's drought-era water crisis, a community roughly three-quarters Latino
- [A state-named "Nitrate Relief Project" — Plainview](case-studies/tulare-plainview.md) — documented almost entirely through the state's own environmental-review paperwork
- [Twenty gallons a month, while new wells get built — Richgrove](case-studies/tulare-richgrove.md) — arsenic, nitrates, and DBCP at once; a farmworker housing complex rationed while new wells are built
- [Nitrate removal records dating to 1986 — Strathmore](case-studies/tulare-strathmore.md) — the longest-documented contamination case in this entire project
- [Bottled water since 2014, now the wells are drying up too — Tooleville](case-studies/tulare-tooleville.md) — roughly 75 homes, hexavalent chromium contamination, and now the wells themselves running dry

## What we're documenting

- **The closures themselves** — company, location, job counts, and timing, sourced to original reporting and public filings wherever we can get a primary source rather than a secondhand account.
- **The longer arc** — how this round of closures fits into a pattern of commodity-processing consolidation that has been displacing Central Valley farmworkers for more than fifty years, not a single recent shock.
- **The structural drivers** — the groundwater and land-use pressures that are reshaping what can be grown, and processed, in the affected counties going forward.
- **Precedent** — real examples, in this region's own history and elsewhere, of worker- and community-ownership structures that changed who held the cost when an industry contracted.

## An honest limitation

This research documents consolidation and its effects — on wages, on the water system, and on the communities carrying the cost of both at once. The closures and the water crises in this record are not always caused by each other: we document both patterns landing on the same towns and the same farm-labor economy, not that any one specific closure caused any one specific contamination event. Where the record itself shows a direct link, we say so and cite it; where it doesn't, we don't assert one. We try to be precise about what our research does and doesn't establish, rather than overstating its reach.
