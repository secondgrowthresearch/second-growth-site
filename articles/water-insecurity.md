# Water insecurity and farm labor occupy the same map

Our [case studies](case-studies.md) document individual plants closing and their capacity moving to fewer, larger owners. This page documents what the same communities live with the entire time, closure or no closure: the Central Valley towns that supply the region's farm labor are, disproportionately, the ones whose own drinking water isn't safe or reliable.

This isn't a coincidence we're asserting — it's a pattern we went and checked, town by town, the same way we built our closure record: pulling the public filings, news coverage, state water-board records, and legal filings behind each place, not a secondhand list.

<div class="stat-pair">
  <div class="stat-card">
    <p class="stat-number" data-target="{{towns}}" data-decimals="0">0</p>
    <p class="stat-label">Communities across four counties where we've independently confirmed both a farm-labor economy and a documented water-insecurity problem.</p>
  </div>
  <div class="stat-card">
    <p class="stat-number" data-target="70" data-decimals="0">0</p>
    <p class="stat-label">Years one of those communities — Westley, in Stanislaus County — has gone without a public school able to provide its own students drinkable water.</p>
  </div>
</div>

<figure class="figure">
  <img src="/assets/photos/10-tulare-irrigation-pump-1938.jpg" alt="A butane-powered irrigation pump mounted on a wooden platform, Tulare County, California, 1938, with pipes, tanks, and a timber support structure.">
  <figcaption class="figure-caption"><strong>Tulare County, November 1938.</strong> A Farm Security Administration irrigation pump, part of a federal program to cut small farmers' water costs — the same water infrastructure this region has run on for nearly a century, and whose modern reliability this page documents town by town. <span class="figure-source">Dorothea Lange, Farm Security Administration. Public domain, Library of Congress.</span></figcaption>
</figure>

<script src="https://cdn.jsdelivr.net/npm/d3@7/dist/d3.min.js"></script>
<div class="chart" id="wi-map-chart">
  <p class="chart-title">Where these {{towns}} communities sit</p>
  <p class="chart-subtitle">Real county boundaries and town locations — the same geographic data, terrain, and zoom behavior as every other map on this site.</p>
  <div id="wi-map-svg-container" style="min-height:420px; position:relative;">
    <div class="map-zoom-controls">
      <button type="button" class="map-zoom-btn" data-zoom="in" aria-label="Zoom in">+</button>
      <button type="button" class="map-zoom-btn" data-zoom="out" aria-label="Zoom out">&minus;</button>
      <button type="button" class="map-zoom-btn map-zoom-reset" data-zoom="reset" aria-label="Reset zoom">Reset</button>
    </div>
  </div>
  <div class="chart-legend" id="wi-map-legend"></div>
  <div class="tl-detail" id="wi-map-detail">
    <p class="tl-detail-empty">Click a town for what we found there, or tap a zoom button to get a closer look.</p>
  </div>
  <p class="chart-source">County boundaries: U.S. Census Bureau via us-atlas. Terrain: Natural Earth 1:50m Gray Earth. Town locations: OpenStreetMap contributors (ODbL), geocoded against each place's own name, 2026. One point — Cowan Tract, Stanislaus County — is an approximate match to a street in the subdivision's area, not a confirmed town centroid; it's marked accordingly.</p>
</div>
<script>
(function () {
  var TOWNS = [
    {name: "Kettleman City", county: "Kings", lon: -119.9626738, lat: 36.0087178, desc: "A birth-defect rate spike next to the western U.S.'s largest hazardous-waste landfill, plus a separate, unrelated arsenic problem in the town's groundwater.", page: "case-studies/kings-kettleman-city.html"},
    {name: "Stratford", county: "Kings", lon: -119.8215654, lat: 36.19057, desc: "Recurring well failures and discolored water, going back to at least 2014.", page: "case-studies/kings-stratford.html"},
    {name: "Corcoran", county: "Kings", lon: -119.5603728, lat: 36.0981045, desc: "The self-proclaimed “Dairy Capital of the World” suing one of its own dairies for $65 million over nitrate contamination.", page: "case-studies/kings-corcoran.html"},
    {name: "Armona", county: "Kings", lon: -119.7024315, lat: 36.315894, desc: "Arsenic took two of three wells offline; a new well and treatment plant fixed it, but single-point-of-failure risk remains.", page: "case-studies/kings-armona.html"},
    {name: "Avenal", county: "Kings", lon: -120.1290272, lat: 36.0041223, desc: "Not contamination, but infrastructure: an imported-water pipeline that's failed outright twice, cutting off the town for up to 12 days.", page: "case-studies/kings-avenal.html"},
    {name: "Lanare", county: "Fresno", lon: -119.9321826, lat: 36.4381935, desc: "Thirteen years of arsenic, including nine years paying off a state-funded treatment plant that never worked.", page: "case-studies/fresno-lanare.html"},
    {name: "Cantua Creek", county: "Fresno", lon: -120.316113, lat: 36.5011795, desc: "A majority farm-worker town of fewer than 500 people, paying for water they won't drink.", page: "case-studies/fresno-cantua-creek.html"},
    {name: "Shady Lakes MHP", county: "Fresno", lon: -119.7368542, lat: 36.6537561, desc: "A lawsuit against the park's owner, settled for $200,000.", page: "case-studies/fresno-shady-lakes-mhp.html"},
    {name: "Caruthers", county: "Fresno", lon: -119.8450189, lat: 36.539914, desc: "A quieter, ongoing, state-funded arsenic-treatment project.", page: "case-studies/fresno-caruthers.html"},
    {name: "Allensworth", county: "Tulare", lon: -119.3905252, lat: 35.8635518, desc: "California's first Black-founded town, finally breaking ground in 2026 on its first sustainable water supply in 118 years.", page: "allensworth.html"},
    {name: "East Porterville", county: "Tulare", lon: -118.9792538, lat: 36.0577505, desc: "Roughly 1,000 household wells ran dry in the 2012–2016 drought, in a community about 75% Latino.", page: "case-studies/tulare-east-porterville.html"},
    {name: "Tooleville", county: "Tulare", lon: -119.1154395, lat: 36.2878269, desc: "Bottled water since 2014 for hexavalent chromium; now the wells are failing outright too.", page: "case-studies/tulare-tooleville.html"},
    {name: "Earlimart", county: "Tulare", lon: -119.2725961, lat: 35.8799715, desc: "A $5.7 million settlement against Dow, Shell, and Wilbur-Ellis over TCP contamination — money that sat unspent for years.", page: "case-studies/tulare-earlimart.html"},
    {name: "Strathmore", county: "Tulare", lon: -119.0598476, lat: 36.141569, desc: "Nitrate-removal project filings dating back to 1986, the longest documented history in this record.", page: "case-studies/tulare-strathmore.html"},
    {name: "Richgrove", county: "Tulare", lon: -119.1066216, lat: 35.7968056, desc: "Arsenic, nitrates, and the legacy fumigant DBCP, all at once; farmworker housing residents rationed to 20 gallons a month.", page: "case-studies/tulare-richgrove.html"},
    {name: "Plainview", county: "Tulare", lon: -119.1386712, lat: 36.1403117, desc: "A state “Nitrate Relief Project” we could document only through official filings, not independent reporting.", page: "case-studies/tulare-plainview.html"},
    {name: "Westley / Grayson", county: "Stanislaus", lon: -121.1864612, lat: 37.579063, desc: "A public school that has never, in 70 years, had reliably drinkable water.", page: "case-studies/stanislaus-westley-grayson.html"},
    {name: "Keyes", county: "Stanislaus", lon: -120.9072329, lat: 37.5604628, desc: "Four wells, four arsenic violations, resolved by a 2019 multi-system consolidation; a new TCP problem has since emerged.", page: "case-studies/stanislaus-keyes.html"},
    {name: "Cowan Tract (approximate)", county: "Stanislaus", lon: -120.989715, lat: 37.5603986, desc: "No public water system at all; private wells in the worst 4% of the state for water-quality hazard.", page: "case-studies/stanislaus-cowan-tract.html"},
    {name: "Salida", county: "Stanislaus", lon: -121.0866771, lat: 37.7151375, desc: "Part of a regional, polluter-funded bottled-water program covering an estimated 50,000 households.", page: "case-studies/stanislaus-salida.html"}
  ];
  var COUNTY_FIPS = {"06031": "Kings", "06019": "Fresno", "06107": "Tulare", "06099": "Stanislaus"};
  var COUNTY_COLOR = {Kings: "var(--chart-cat-1)", Fresno: "var(--chart-cat-2)", Tulare: "var(--chart-cat-3)", Stanislaus: "var(--chart-cat-4)"};

  // Same Natural Earth terrain raster, pre-warped and cropped identically
  // to every other map on this site -- see the-index.md / case-studies.md
  // for the source and build-step notes.
  var TERRAIN = {
    url: "/assets/data/ca-terrain.png",
    lon0: -125.21666666667213, lon1: -113.48333333333997,
    lat0: 32.183333333339114, lat1: 42.51666666667141
  };
  function addTerrain(svg, projection) {
    var topLeft = projection([TERRAIN.lon0, TERRAIN.lat1]);
    var bottomRight = projection([TERRAIN.lon1, TERRAIN.lat0]);
    svg.append("image")
      .attr("class", "map-terrain")
      .attr("href", TERRAIN.url)
      .attr("x", topLeft[0]).attr("y", topLeft[1])
      .attr("width", bottomRight[0] - topLeft[0])
      .attr("height", bottomRight[1] - topLeft[1])
      .attr("preserveAspectRatio", "none");
  }

  function selectTown(d) {
    var detail = document.getElementById("wi-map-detail");
    detail.innerHTML = "";
    detail.style.borderLeftColor = "var(--ink)";
    var nameP = document.createElement("p");
    nameP.className = "tl-detail-event";
    nameP.textContent = d.name + " (" + d.county + " County)";
    detail.appendChild(nameP);
    var descP = document.createElement("p");
    descP.className = "tl-detail-sourcing";
    descP.textContent = d.desc + " ";
    var link = document.createElement("a");
    link.href = d.page;
    link.textContent = "Full case study →";
    descP.appendChild(link);
    detail.appendChild(descP);
  }

  var container = document.getElementById("wi-map-svg-container");
  var width = container.clientWidth || 700, height = Math.round(width * 0.9);

  function isFocus(d) { return !!COUNTY_FIPS[d.id]; }

  Promise.all([
    fetch("/assets/data/california-counties.geojson").then(function (r) { return r.json(); })
  ]).then(function (results) {
    var allCounties = results[0];
    var focusFeatures = allCounties.features.filter(isFocus);
    var focusCollection = {type: "FeatureCollection", features: focusFeatures};

    var svg = d3.select(container).append("svg")
      .attr("viewBox", "0 0 " + width + " " + height)
      .attr("role", "img")
      .attr("aria-label", "A zoomable map of Kings, Fresno, Tulare, and Stanislaus counties with {{towns}} communities marked by real location, color-coded by county. Click a point for what was found there, or use the zoom controls to get a closer look.");

    // Fit tightly to just these four counties, not the whole state --
    // this map's job is distinguishing 20 close-together towns, not
    // showing where in California they sit (the-index.md's map already
    // does that job at state scale) -- kept even with zoom now added,
    // since it's still the more useful starting view for this page.
    var projection = d3.geoMercator().fitExtent([[20, 20], [width - 20, height - 20]], focusCollection);
    var path = d3.geoPath(projection);

    var zoomG = svg.append("g").attr("class", "zoom-g");

    addTerrain(zoomG, projection);

    zoomG.selectAll("path.county")
      .data(allCounties.features)
      .enter()
      .append("path")
      .attr("class", "county")
      .attr("d", path)
      .attr("vector-effect", "non-scaling-stroke")
      .attr("fill", "var(--chart-surface)")
      .attr("fill-opacity", function (d) { return isFocus(d) ? 0 : 0.55; })
      .attr("stroke", function (d) { return isFocus(d) ? "var(--ink)" : "var(--chart-baseline)"; })
      .attr("stroke-width", function (d) { return isFocus(d) ? 2 : 0.75; });

    var townGroups = zoomG.selectAll("g.town")
      .data(TOWNS)
      .enter()
      .append("g")
      .attr("class", "town")
      .attr("transform", function (d) {
        var p = projection([d.lon, d.lat]);
        return "translate(" + p[0] + "," + p[1] + ")";
      })
      .style("cursor", "pointer")
      .on("click", function (event, d) { selectTown(d); });

    townGroups.append("circle")
      .attr("class", "chart-hit")
      .attr("r", 6)
      .attr("fill", function (d) { return COUNTY_COLOR[d.county]; })
      .attr("stroke", "var(--ink)")
      .attr("stroke-width", 1.25)
      .attr("tabindex", 0)
      .attr("role", "button")
      .attr("data-label", function (d) { return d.name + " (" + d.county + " County)"; })
      .attr("data-value", "Click to see what was found here")
      .attr("data-key-color", function (d) { return COUNTY_COLOR[d.county]; })
      .append("title")
      .text(function (d) { return d.name + " (" + d.county + " County)"; });

    var legend = document.getElementById("wi-map-legend");
    ["Kings", "Fresno", "Tulare", "Stanislaus"].forEach(function (c) {
      legend.innerHTML += '<span class="chart-legend-item"><span class="chart-legend-swatch" style="background:' + COUNTY_COLOR[c] + '"></span>' + c + '</span>';
    });

    var zoomBehavior = d3.zoom()
      .scaleExtent([1, 8])
      .translateExtent([[0, 0], [width, height]])
      .filter(function (event) { return event.type !== "wheel"; })
      .on("zoom", function (event) {
        zoomG.attr("transform", event.transform);
        // Same fix as the Case Studies explorer map: counter-scale each
        // town marker by 1/k on every zoom tick so position tracks the
        // zoom/pan correctly but visual size stays constant, instead of
        // ballooning at high zoom.
        zoomG.selectAll("g.town").attr("transform", function (d) {
          var p = projection([d.lon, d.lat]);
          return "translate(" + p[0] + "," + p[1] + ") scale(" + (1 / event.transform.k) + ")";
        });
      });
    svg.call(zoomBehavior);

    var controls = container.querySelector(".map-zoom-controls");
    controls.querySelectorAll(".map-zoom-btn").forEach(function (btn) {
      btn.addEventListener("click", function () {
        var action = btn.getAttribute("data-zoom");
        if (action === "in") svg.transition().duration(200).call(zoomBehavior.scaleBy, 1.5);
        else if (action === "out") svg.transition().duration(200).call(zoomBehavior.scaleBy, 1 / 1.5);
        else svg.transition().duration(200).call(zoomBehavior.transform, d3.zoomIdentity);
      });
    });
  });
})();
</script>

## The state's own record: every water system in the same four counties

The towns above are the ones we researched by hand. The State Water Board also rates the state's community water systems, and many school systems, every year under its SAFER program. It labels each system Failing, At-Risk, Potentially At-Risk or Not At-Risk. The map below shows every system in the Board's assessment for Fresno, Kings, Tulare and Stanislaus counties, so the twenty towns can be seen against the full record.

A failing rating rests on a current violation, and the Board's file names it. For 63 of the 69 failing systems here it is a contaminant over a primary, health-based drinking water standard. The other six are listed for running short of water, a secondary (taste and appearance) standard, or a treatment requirement.

<div class="stat-pair">
  <div class="stat-card">
    <p class="stat-number" data-target="69" data-decimals="0">0</p>
    <p class="stat-label">Water systems in these four counties the State Water Board lists as failing: 54 serving communities and 15 serving schools or workplaces. Another 100 are rated at risk.</p>
  </div>
  <div class="stat-card">
    <p class="stat-number" data-target="161.1" data-decimals="1" data-suffix="K">0</p>
    <p class="stat-label">People served by those failing systems (161,119 by the Board's own population figures). This counts people a failing system serves, not people shown to be harmed.</p>
  </div>
</div>

<div class="chart" id="ws-map-chart">
  <p class="chart-title">Every rated water system in Fresno, Kings, Tulare and Stanislaus counties</p>
  <p class="chart-subtitle">Color shows the State Water Board's rating. Larger circles serve more people. Click a circle for the system's record. Drag to move the map, and use the + and &minus; buttons to zoom.</p>
  <div class="ws-filter" style="margin:0.5rem 0;">
    <label><input type="checkbox" id="ws-only-failing"> Show only failing and at-risk systems</label>
  </div>
  <div id="ws-map-svg-container" style="position:relative;">
    <div class="map-zoom-controls">
      <button type="button" class="map-zoom-btn" data-zoom="in" aria-label="Zoom in">+</button>
      <button type="button" class="map-zoom-btn" data-zoom="out" aria-label="Zoom out">&minus;</button>
      <button type="button" class="map-zoom-btn map-zoom-reset" data-zoom="reset" aria-label="Reset zoom">Reset</button>
    </div>
  </div>
  <div class="chart-legend" id="ws-map-legend"></div>
  <div class="tl-detail" id="ws-map-detail">
    <p class="tl-detail-empty">Click a circle for that system's rating, the contaminants behind it, and the people it serves.</p>
  </div>
  <p class="chart-source">Source: State Water Board, SAFER Dashboard drinking water risk assessment, public flat file on data.ca.gov, dated 24 December 2026. The map draws 330 systems: 261 serving communities and 69 serving schools or workplaces. Each circle sits at the location the Board records for the system, not across the area it serves. The file covers 265 of the 268 active community water systems in these counties. The largest city systems (Visalia, Modesto, Clovis) are listed as not assessed, and the City of Fresno's system does not appear. School systems are included only where the Board assessed them. Three systems whose recorded location falls outside their listed county are not drawn. County boundaries: U.S. Census Bureau via us-atlas. Terrain: Natural Earth.</p>
</div>
<script>
(function () {
  var STATUS = [
    {key: "Failing", color: "var(--chart-status-critical)"},
    {key: "At-Risk", color: "var(--chart-status-serious)"},
    {key: "Potentially At-Risk", color: "var(--chart-status-warning)"},
    {key: "Not At-Risk", color: "var(--chart-status-good)"},
    {key: "Not Assessed", color: "var(--chart-muted)"}
  ];
  var COLOR = {}; STATUS.forEach(function (s) { COLOR[s.key] = s.color; });
  var FOCUS = {"06031": 1, "06019": 1, "06107": 1, "06099": 1};
  var TERRAIN = {url: "/assets/data/ca-terrain.png", lon0: -125.21666666667213, lon1: -113.48333333333997, lat0: 32.183333333339114, lat1: 42.51666666667141};
  var container = document.getElementById("ws-map-svg-container");
  var width = container.clientWidth || 700, height = Math.round(width * 0.9);

  function titleCase(s) {
    return s.toLowerCase().replace(/\b([a-z])/g, function (m) { return m.toUpperCase(); });
  }
  function select(d) {
    var detail = document.getElementById("ws-map-detail");
    detail.innerHTML = "";
    detail.style.borderLeftColor = COLOR[d.status];
    var p1 = document.createElement("p");
    p1.className = "tl-detail-event";
    p1.textContent = titleCase(d.name) + " (" + d.county + " County)";
    detail.appendChild(p1);
    var lines = [];
    lines.push("Rating: " + d.status + (d.failing_since ? ", failing since " + d.failing_since : "") + ".");
    lines.push("Serves about " + d.pop.toLocaleString() + " people through " + d.conn.toLocaleString() + " connections (" + d.type + ").");
    if (d.analytes.length) lines.push("Contaminants over a primary drinking water standard: " + d.analytes.join(", ") + ".");
    if (d.other.length) lines.push("Other violations listed: " + d.other.join(", ") + ".");
    if (d.bottled) lines.push("The Board lists this system as relying on bottled or hauled water.");
    lines.push("The circle marks the system's recorded location, not the whole area it serves.");
    var p2 = document.createElement("p");
    p2.className = "tl-detail-sourcing";
    p2.textContent = lines.join(" ");
    detail.appendChild(p2);
  }

  Promise.all([
    fetch("/assets/data/california-counties.geojson").then(function (r) { return r.json(); }),
    fetch("/assets/data/water-systems-4county.json").then(function (r) { return r.json(); })
  ]).then(function (res) {
    var counties = res[0], systems = res[1].systems;
    var focus = {type: "FeatureCollection", features: counties.features.filter(function (f) { return FOCUS[f.id]; })};
    var svg = d3.select(container).append("svg")
      .attr("viewBox", "0 0 " + width + " " + height)
      .attr("role", "img")
      .attr("aria-label", "A zoomable map of " + systems.length + " water systems in Kings, Fresno, Tulare and Stanislaus counties, colored by the State Water Board's rating.");
    var projection = d3.geoMercator().fitExtent([[20, 20], [width - 20, height - 20]], focus);
    var path = d3.geoPath(projection);
    var zoomG = svg.append("g").attr("class", "zoom-g");
    var tl = projection([TERRAIN.lon0, TERRAIN.lat1]), br = projection([TERRAIN.lon1, TERRAIN.lat0]);
    zoomG.append("image").attr("class", "map-terrain").attr("href", TERRAIN.url)
      .attr("x", tl[0]).attr("y", tl[1]).attr("width", br[0] - tl[0]).attr("height", br[1] - tl[1]).attr("preserveAspectRatio", "none");
    zoomG.selectAll("path.county").data(counties.features).enter().append("path")
      .attr("class", "county").attr("d", path).attr("vector-effect", "non-scaling-stroke")
      .attr("fill", "var(--chart-surface)")
      .attr("fill-opacity", function (d) { return FOCUS[d.id] ? 0 : 0.55; })
      .attr("stroke", function (d) { return FOCUS[d.id] ? "var(--ink)" : "var(--chart-baseline)"; })
      .attr("stroke-width", function (d) { return FOCUS[d.id] ? 2 : 0.75; });
    var r = d3.scaleSqrt().domain([0, d3.max(systems, function (d) { return d.pop; })]).range([2.5, 11]);
    var g = zoomG.selectAll("g.ws").data(systems).enter().append("g").attr("class", "ws")
      .attr("transform", function (d) { var p = projection([d.lon, d.lat]); return "translate(" + p[0] + "," + p[1] + ")"; })
      .style("cursor", "pointer")
      .on("click", function (event, d) { select(d); });
    g.append("circle").attr("class", "chart-hit")
      .attr("r", function (d) { return r(d.pop); })
      .attr("fill", function (d) { return COLOR[d.status]; })
      .attr("fill-opacity", 0.85)
      .attr("stroke", "var(--ink)").attr("stroke-width", 0.75)
      .attr("tabindex", 0).attr("role", "button")
      .attr("data-label", function (d) { return titleCase(d.name); })
      .attr("data-value", function (d) { return d.status; })
      .attr("data-key-color", function (d) { return COLOR[d.status]; })
      .on("keydown", function (event, d) { if (event.key === "Enter" || event.key === " ") { event.preventDefault(); select(d); } })
      .append("title").text(function (d) { return titleCase(d.name) + ": " + d.status; });

    var legend = document.getElementById("ws-map-legend");
    STATUS.forEach(function (s) {
      var n = systems.filter(function (d) { return d.status === s.key; }).length;
      legend.innerHTML += '<span class="chart-legend-item"><span class="chart-legend-swatch" style="background:' + s.color + '"></span>' + s.key + " (" + n + ")</span>";
    });
    document.getElementById("ws-only-failing").addEventListener("change", function (e) {
      var only = e.target.checked;
      g.style("display", function (d) { return !only || d.status === "Failing" || d.status === "At-Risk" ? null : "none"; });
    });

    var zoomBehavior = d3.zoom().scaleExtent([1, 8]).translateExtent([[0, 0], [width, height]])
      .filter(function (event) { return event.type !== "wheel"; })
      .on("zoom", function (event) {
        zoomG.attr("transform", event.transform);
        zoomG.selectAll("g.ws").attr("transform", function (d) {
          var p = projection([d.lon, d.lat]);
          return "translate(" + p[0] + "," + p[1] + ") scale(" + (1 / event.transform.k) + ")";
        });
      });
    svg.call(zoomBehavior);
    container.querySelectorAll(".map-zoom-btn").forEach(function (btn) {
      btn.addEventListener("click", function () {
        var a = btn.getAttribute("data-zoom");
        if (a === "in") svg.transition().duration(200).call(zoomBehavior.scaleBy, 1.5);
        else if (a === "out") svg.transition().duration(200).call(zoomBehavior.scaleBy, 1 / 1.5);
        else svg.transition().duration(200).call(zoomBehavior.transform, d3.zoomIdentity);
      });
    });
  });
})();
</script>

**What the record adds.** Most failing systems in these counties are failing on nitrate (24) or 1,2,3-trichloropropane (22), a legacy fumigant contaminant. Disinfection byproducts (TTHM 12, haloacetic acids 11), arsenic (9) and uranium (8) follow. A system can fail on more than one. Twenty-five of the 69 failing systems are listed as relying on bottled or hauled water.

## What we found, county by county

### Kings County

- [Kettleman City](case-studies/kings-kettleman-city.md) — a birth-defect rate spike next to the western U.S.'s largest hazardous-waste landfill, plus a separate, unrelated arsenic problem in the town's groundwater.
- [Stratford](case-studies/kings-stratford.md) — recurring well failures and discolored water, going back to at least 2014.
- [Corcoran](case-studies/kings-corcoran.md) — the self-proclaimed "Dairy Capital of the World" suing one of its own dairies for $65 million over nitrate contamination.
- [Armona](case-studies/kings-armona.md) — arsenic took two of three wells offline; a new well and treatment plant fixed it, but single-point-of-failure risk remains.
- [Avenal](case-studies/kings-avenal.md) — not contamination, but infrastructure: an imported-water pipeline that's failed outright twice, cutting off the town for up to 12 days.

### Fresno County

- [Lanare](case-studies/fresno-lanare.md) — thirteen years of arsenic, including nine years paying off a state-funded treatment plant that never worked.
- [Cantua Creek](case-studies/fresno-cantua-creek.md) — a majority farm-worker town of fewer than 500 people, paying for water they won't drink.
- [Shady Lakes Mobile Home Park](case-studies/fresno-shady-lakes-mhp.md) — a lawsuit against the park's owner, settled for $200,000.
- [Caruthers](case-studies/fresno-caruthers.md) — a quieter, ongoing, state-funded arsenic-treatment project.

### Tulare County

- [Allensworth](allensworth.md) — California's first Black-founded town, finally breaking ground in 2026 on its first sustainable water supply in 118 years. Full environmental and labor/economic timeline, plus a town-by-town population comparison, on [its own page](allensworth.md); shorter version at [the case study](case-studies/tulare-allensworth.md).
- [East Porterville](case-studies/tulare-east-porterville.md) — roughly 1,000 household wells ran dry in the 2012–2016 drought, in a community about 75% Latino.
- [Tooleville](case-studies/tulare-tooleville.md) — bottled water since 2014 for hexavalent chromium; now the wells are failing outright too.
- [Earlimart](case-studies/tulare-earlimart.md) — a $5.7 million settlement against Dow, Shell, and Wilbur-Ellis over TCP contamination — money that sat unspent for years.
- [Strathmore](case-studies/tulare-strathmore.md) — nitrate-removal project filings dating back to 1986, the longest documented history in this record.
- [Richgrove](case-studies/tulare-richgrove.md) — arsenic, nitrates, and the legacy fumigant DBCP, all at once; farmworker housing residents rationed to 20 gallons a month.
- [Plainview](case-studies/tulare-plainview.md) — a state "Nitrate Relief Project" we could document only through official filings, not independent reporting.

### Stanislaus County

- [Westley / Grayson Elementary](case-studies/stanislaus-westley-grayson.md) — a public school that has never, in 70 years, had reliably drinkable water.
- [Keyes](case-studies/stanislaus-keyes.md) — four wells, four arsenic violations, resolved by a 2019 multi-system consolidation; a new TCP problem has since emerged.
- [Cowan Tract](case-studies/stanislaus-cowan-tract.md) — no public water system at all; private wells in the worst 4% of the state for water-quality hazard.
- [Salida](case-studies/stanislaus-salida.md) — part of a regional, polluter-funded bottled-water program covering an estimated 50,000 households.

## Who else is doing this work

This is a documentation project, not a remediation one. Our own contribution is narrower than full resolution: establishing, with sources, that the places carrying this region's water burden are overwhelmingly the same places carrying its farm-labor burden — and that the overlap is not incidental to how this region's economy was built. For readers looking to act on what's documented here, or to work with the underlying data directly, these organizations are already doing that work:

- **Leadership Counsel for Justice and Accountability** and **California Rural Legal Assistance** — litigation, advocacy, and state-complaint processes, active in several of the communities on this page.
- **The California Water Data Consortium** — the state's own open water-data infrastructure, built under California's Open and Transparent Water Data Act, for readers who want the underlying datasets rather than our summary of them.
- **Fresno State's WET Center** (Water, Energy, and Technology) — regional water and agricultural-technology research, incubation, and workforce development, based in the same San Joaquin Valley geography this page documents.

## The honest limitation

Several communities we researched for this pass — including Coalinga, Raisin City, Tranquillity, Biola, Riverdale, and Armona's neighbor towns of Home Garden and Kingston — turned up no town-specific water-crisis story despite repeated searches, even though some appear on official disadvantaged-community lists. We're not treating an official designation as proof of an undocumented crisis, and we're not filling those gaps with inference. They remain open questions, not findings. The state's own rating, mapped above, is a different kind of record: it lists Tranquillity's irrigation district system as failing on arsenic and Riverdale's public utility district as failing on fluoride. That is a regulatory status, not the documented town story we went looking for.

Full citation detail and source archive: [Data](data.md). See [Case Studies](case-studies.md) for the plant-closure side of this project's record, and [the Index](the-index.md) for the economic-dependence measure behind our overall thesis. For the regulatory side of the same groundwater, see [Probation in the Tule Subbasin](sgma-probation-tule.md) — what the state's fee regime requires of an individual well owner, in several of the same communities on this page — and [Unclassified Wells](unclassified-wells.md), our own count of how many wells in that subbasin have no recorded use at all.
