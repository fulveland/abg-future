path = require "path"
require "sweetbread"


# EVENTS (build-time card generation) ############################################################
# Reads source/data/*.json and expands tokens in pages:
#   {{EVENTS_UPCOMING}}      -> all upcoming event cards
#   {{EVENTS_UPCOMING:6}}    -> up to 6 upcoming event cards
#   {{EVENTS_PAST}}          -> past-event cards
# Cards reuse the same .card markup as the rest of the site; events with no
# photo (image: null) fall back to the willow placeholder.

esc = (s)->
  String(if s? then s else "")
    .replace(/&/g, "&amp;")
    .replace(/</g, "&lt;")
    .replace(/>/g, "&gt;")
    .replace(/"/g, "&quot;")

readJSON = (p)->
  try
    JSON.parse read p
  catch e
    null

buildDate = -> new Date().toISOString().slice(0, 10)

# DATA CHECK ####################################################################
# A schema guard for source/data/*.json, run as part of `cake build`.
#
# Why this exists as CODE and not as a note: the conventions it enforces were all
# written down somewhere and all drifted anyway — venue addresses crept back in,
# times appeared in three date strings while twenty went without, a photo was
# referenced with no alt text. A rule in a document is a rule nobody runs.
#
# A failure stops the build, which stops the deploy. Netlify keeps serving the
# last good version, so a typo delays a change rather than breaking the site.
# Run `cake check` on its own to see the problems without building.

EVENT_FIELDS    = "id workshopName type date area location teacher host image imageAlt category material soldOut registration contact".split " "
PAST_FIELDS     = EVENT_FIELDS.concat "highlight photoAlbums photographer".split " "
OPP_FIELDS      = "id title kind origin date area location organizer summary details image imageAlt contact".split " "
# Who is asking: the guild itself, or somebody outside it. The two are listed
# under separate headings on the opportunities page. Freyja, 2026-12-02.
OPP_ORIGINS     = ["guild", "community"]
DATE_KEYS       = "display start end recurring ongoing".split " "
EVENT_TYPES     = "Workshop Retreat Exhibit Other Open Weave".split " "
# What the thing is made of. The events page can group by material as well as
# by place, and only three sections show on the site for now — Willow, Brooms,
# and Misc for everything else — but the data keeps the real material so the
# sections can be split out later without re-tagging the back catalogue.
MATERIALS       = ["willow", "pine needle", "cattail", "bulrush", "reed", "seagrass", "birch bark", "bark", "textile", "broom", "mixed"]
# An art show is somebody else's exhibition. The guild lists one because a
# member has work in it, and nobody here can usually say what a whole juried
# show is made of — so `material` is not required on an Art Shows entry.
# Freyja, 2026-11-27. Nothing is lost by leaving it out: the sort-by-material
# view appends the foot-of-page sections whole and never files them under a
# material (see group.js), so an art show is not placed by its material even
# when it has one.
MATERIAL_OPTIONAL = (e)-> e?.category is "Art Shows"

REG_TYPES       = "link waitlist email instagram none".split " "
MONTHS          = "January February March April May June July August September October November December".split " "

checkData = ->
  problems = []
  add = (where, msg)-> problems.push "#{where}: #{msg}"

  checkEntry = (file, e, allowed, opts = {}) ->
    id = e.id or "(entry with no id)"
    where = "#{file} #{id}"

    # 1. No fields beyond the documented schema. This is the actual anti-creep rule.
    for own key of e
      add where, "unexpected field \"#{key}\"" unless key in allowed

    # 2. The fields every entry must carry.
    for req in (opts.required or [])
      continue if req is "material" and MATERIAL_OPTIONAL e
      add where, "missing \"#{req}\"" unless e[req]?

    d = e.date or {}
    for own key of d
      add where, "unexpected date key \"#{key}\"" unless key in DATE_KEYS

    # 3. ISO dates, and display text that agrees with them.
    for key in ["start", "end"]
      v = d[key]
      add where, "date.#{key} \"#{v}\" is not YYYY-MM-DD" if v? and not /^\d{4}-\d{2}-\d{2}$/.test v
    if d.start and d.end and d.end < d.start
      add where, "date.end is before date.start"

    if typeof d.display is "string"
      # No times. The cards carry a date; times live on the registration page.
      add where, "date.display carries a time (\"#{d.display}\") — dates only" if /\d\s*(am|pm)\b|\d:\d/i.test d.display
      # The words must match the ISO date, or one of them is wrong.
      if d.start and (m = d.display.match /^([A-Z][a-z]+)\s+(\d{1,2})/)
        [_, mon, day] = m
        if mon in MONTHS
          want = "#{MONTHS.indexOf(mon) + 1}-#{parseInt day, 10}"
          got  = "#{parseInt d.start.slice(5, 7), 10}-#{parseInt d.start.slice(8, 10), 10}"
          add where, "date.display \"#{d.display}\" disagrees with date.start #{d.start}" unless want is got
    else unless d.recurring or d.ongoing
      add where, "date.display is missing"

    # 4. Venue names, never street addresses. See CLAUDE.md.
    if typeof e.location is "string" and /\d+\s*[-–]?\s*\d*\s*\w*\s*(Street|St\.|Avenue|Ave\b|Drive|Dr\.|Road|Rd\.|Blvd|Way)\b/i.test e.location
      add where, "location \"#{e.location}\" looks like a street address — venue name only"

    # 5. A photo that is missing, or silent to a screen reader.
    if e.image
      add where, "image \"#{e.image}\" is not in source/assets/event-photos/" unless exists "source/assets/event-photos/#{e.image}"
      add where, "has an image but no imageAlt" unless e.imageAlt

    # 6. Known vocabulary only.
    add where, "unknown type \"#{e.type}\"" if e.type and e.type not in EVENT_TYPES
    add where, "unknown origin \"#{e.origin}\" \u2014 one of: #{OPP_ORIGINS.join ", "}" if e.origin and e.origin not in OPP_ORIGINS
    add where, "unknown category \"#{e.category}\"" if e.category and e.category not in CATEGORY_ORDER
    # Places order the events page north to south, so a new one needs a slot in
    # places.json. Until it has one it lands at the bottom of the towns, which is
    # wrong rather than merely unsorted, so say so.
    # material is a string or a list of them; every value must be known.
    for mat in materialsOf e
      add where, "unknown material \"#{mat}\" — one of: #{MATERIALS.join ", "}" unless mat in MATERIALS
    add where, "area \"#{e.area}\" is not in places.json — add { \"name\": \"#{e.area}\", \"lat\": <latitude>, \"note\": null } to source/data/places.json; the order sorts itself" if e.area and e.area not in SPECIAL_AREAS and e.area not in areaOrder()
    links = [e.registration]
    links = links.concat(if Array.isArray e.contact then e.contact else [e.contact])
    for link in links when link?.type
      add where, "unknown registration/contact type \"#{link.type}\"" unless link.type in REG_TYPES
      # Each type reads a different key, and the wrong one fails silently: an
      # email registration carrying `url` renders an empty mailto, and nobody
      # notices until someone clicks it. Caught here instead. 2026-11-06.
      switch link.type
        when "link", "waitlist", "instagram"
          add where, "#{link.type} needs \"url\"" unless link.url
          add where, "#{link.type} has an \"email\" — it reads \"url\"" if link.email
        when "email"
          add where, "email needs \"email\"" unless link.email
          add where, "email has a \"url\" — it reads \"email\"" if link.url
          add where, "email \"#{link.email}\" is not an address" if link.email and "@" not in link.email

  seen = {}
  for [file, key, allowed, required] in [
    ["events.json",        "events",        EVENT_FIELDS, ["id", "workshopName", "date", "area", "location", "category", "material", "registration"]]
    ["past-events.json",   "pastEvents",    PAST_FIELDS,  ["id", "workshopName", "date", "area", "material"]]
    # No "area": plenty of opportunities are not about a place. A call for
    # teachers, or an ask for work to be donated, is answered from anywhere, and
    # "Anywhere in Alberta" on the card is noise dressed as information.
    # Freyja, 2026-12-02. An area that IS given is still checked against
    # places.json. Opportunities are a flat list sorted by date and are never
    # grouped by area, so leaving it out costs nothing but the line on the card.
    ["opportunities.json", "opportunities", OPP_FIELDS,   ["id", "title", "date", "origin"]]
  ]
    data = readJSON "source/data/#{file}"
    unless data?
      problems.push "#{file}: missing or not valid JSON"
      continue
    for e in (data[key] or [])
      checkEntry file, e, allowed, required: required
      if e.id
        problems.push "#{file}: duplicate id \"#{e.id}\"" if seen[e.id] and seen[e.id] isnt file
        seen[e.id] = file

  # places.json is a different shape from the three above — no ids, no dates —
  # so it gets its own pass. It decides the order of the whole events page, and
  # a typo here is silent otherwise: the place simply sorts to the wrong end.
  places = readJSON "source/data/places.json"
  if not places?.places?
    problems.push "places.json: missing or not valid JSON"
  else
    namesSeen = {}
    for pl in places.places
      where = "places.json #{pl?.name or "(entry with no name)"}"
      for own key of pl
        problems.push "#{where}: unexpected field \"#{key}\"" unless key in ["name", "lat", "note"]
      if typeof pl?.name isnt "string" or pl.name.length is 0
        problems.push "#{where}: \"name\" must be a non-empty string"
      else
        problems.push "#{where}: listed twice" if namesSeen[pl.name]
        namesSeen[pl.name] = true
        problems.push "#{where}: \"#{pl.name}\" belongs to no latitude and is handled on its own — do not list it here" if pl.name in SPECIAL_AREAS
      if typeof pl?.lat isnt "number"
        problems.push "#{where}: \"lat\" must be a number — it is what puts the place in order, north to south"
      else unless 48 <= pl.lat <= 61
        problems.push "#{where}: latitude #{pl.lat} is outside Alberta (49 to 60) — check it is not a longitude"

  problems

reportData = ->
  problems = checkData()
  if problems.length
    console.log "\n  #{problems.length} data problem(s):\n"
    console.log "   - " + p for p in problems
    console.log ""
  problems

task "check", "Check source/data/*.json against the schema", ()->
  problems = reportData()
  if problems.length
    process.exitCode = 1
  else
    console.log "  Data OK."

# GOOGLE DOC LINKS ###############################################################
# The guild's shared docs (instructor list, promote-your-event, suppliers, the
# members survey) live outside the site, so they open in a new tab — following
# one used to replace the page you were reading and lose your place.
#
# Applied to the finished HTML rather than at each of the fifteen-odd places the
# build writes an <a>. One rule, it covers hand-written pages and data-driven
# cards alike, and nothing has to be remembered when the next doc link is added.
# rel="noopener" is implied by modern browsers for target="_blank"; it is spelled
# out so the intent survives.
googleNewTab = (html)->
  html.replace /<a\b([^>]*?)href="(https:\/\/(?:docs|drive)\.google\.com\/[^"]*)"([^>]*)>/g, (m, pre, url, post)->
    return m if /\btarget=/.test m
    '<a' + pre + 'href="' + url + '"' + post + ' target="_blank" rel="noopener">'

# PAGE META ######################################################################
# Every page carries a leading <!--META ... --> block of `key: value` lines.
# The build strips it off and fills the placeholders in _template.html, so each
# page gets its own <title>, description, canonical URL and Open Graph tags.
# Without these a shared link renders as a bare grey box on Facebook, which is
# where most of our traffic comes from.

SITE_URL          = "https://albertabasketryguild.com"
DEFAULT_TITLE     = "Alberta Basketry Guild"
DEFAULT_IMAGE     = "/assets/og-card.jpg"
DEFAULT_IMAGE_ALT = "Alberta Basketry Guild \u2014 a community of weavers, teaching and learning across Alberta."

pageMeta = (html)->
  meta = {}
  body = html.replace /^\s*<!--\s*META\b([\s\S]*?)-->\s*/, (m, block)->
    for line in block.split("\n")
      i = line.indexOf ":"
      continue if i < 1
      key = line.slice(0, i).trim()
      val = line.slice(i + 1).trim()
      meta[key] = val if key and val
    ""
  { meta, body }

# "public/events/index.html" -> "https://albertabasketryguild.com/events/"
# The slash matters: stripping a bare "index.html$" turns "future-index.html"
# into "/future-", so only strip it when it is its own path segment.
canonicalFor = (dest)->
  p = dest.replace(/^public/, "").replace(/\/index\.html$/, "/")
  p = "/" if p is ""
  SITE_URL + p

applyMeta = (html, meta, dest)->
  title = meta.title or DEFAULT_TITLE
  img   = meta.image or DEFAULT_IMAGE
  img   = SITE_URL + img if img.charAt(0) is "/"
  html = html.replace /\{\{TITLE\}\}/g,       -> esc title
  html = html.replace /\{\{DESCRIPTION\}\}/g, -> esc(meta.description or "")
  html = html.replace /\{\{CANONICAL\}\}/g,   -> esc canonicalFor dest
  html = html.replace /\{\{IMAGE\}\}/g,       -> esc img
  html = html.replace /\{\{IMAGE_ALT\}\}/g,   -> esc(meta.imageAlt or DEFAULT_IMAGE_ALT)
  html

willowPlaceholder = '<div class="card-media" role="img" aria-label="Photo coming soon"><svg class="willow" aria-hidden="true"><use href="#willow"></use></svg></div>'

mediaHTML = (ev)->
  if ev.image
    # Prefer a hand-written imageAlt describing the photo; fall back to the
    # workshop name so the image is never announced as unlabelled.
    alt = ev.imageAlt or ev.workshopName or ""
    '<img src="/assets/event-photos/' + esc(ev.image) + '" alt="' + esc(alt) + '">'
  else
    willowPlaceholder

registrationHTML = (r)->
  return "" unless r
  switch r.type
    when "link"      then '<a class="reg" href="' + esc(r.url) + '">More info</a>'
    when "waitlist"  then '<a class="reg" href="' + esc(r.url) + '">Join waitlist</a>'
    when "instagram" then '<a class="reg" href="' + esc(r.url) + '">Send DM</a>'
    when "email"
      if r.host
        '<p class="reg">Register by contacting ' + esc(r.host) + ' at <a href="mailto:' + esc(r.email) + '">' + esc(r.email) + '</a></p>'
      else
        '<p class="reg">Register by emailing <a href="mailto:' + esc(r.email) + '">' + esc(r.email) + '</a></p>'
    else ""

# Names whoever is behind the entry. Workshops credit the instructor; entries
# with no instructor — a school's own listing, a gallery exhibit, a standing
# open weave — credit the host instead, the same fallback past cards use.
eventWhoHTML = (ev)->
  if ev.teacher
    '<p class="teacher">With ' + esc(ev.teacher) + '</p>'
  else if ev.host
    '<p class="teacher">Hosted by ' + esc(ev.host) + '</p>'
  else
    ""

eventCard = (ev)->
  teacher = eventWhoHTML ev
  badge = if ev.soldOut then '<span class="badge">Sold out</span>' else ""
  # data-type drives the Open weaves / Workshops / Retreats filter buttons.
  # Cards with no type (and the CTA cards) are left alone by the filter.
  typeAttr = if ev.type then ' data-type="' + esc(ev.type.toLowerCase()) + '"' else ""
  # data-until is the last day the event is still on. expire.js re-runs the
  # upcoming/past test in the visitor's browser and drops the card once that
  # day has gone by, so the list stays current between builds. Recurring
  # entries carry no data-until and are never dropped.
  lastDay = if ev.date?.recurring then null else (ev.date?.end or ev.date?.start)
  untilAttr = if lastDay then ' data-until="' + esc(lastDay) + '"' else ""
  # data-material is what the "Sort by material" view groups on in the browser.
  mats = materialsOf ev
  # Comma-separated, not space-separated: material names have spaces in them
  # ("pine needle", "birch bark").
  matAttr = if mats.length then ' data-material="' + esc(mats.join ",") + '"' else ""
  # data-tail marks a card belonging to one of the sections at the foot of the
  # page, so the browser does not have to work that out a second time.
  tks = tailKeys ev
  tailAttr = if tks.length then ' data-tail="' + tks.join(",") + '"' else ""
  ordAttr = if ev.id? and upcomingOrder[ev.id]? then ' data-order="' + upcomingOrder[ev.id] + '"' else ""
  # The same event can be rendered more than once, so the card carries its id
  # and the browser can tell a second copy from a second event.
  idAttr = if ev.id then ' data-event-id="' + esc(ev.id) + '"' else ""
  # A sold-out card is faded back, so the ones people can still book carry the
  # page. The badge and the waitlist link stay at full strength.
  soldClass = if ev.soldOut then " card--sold" else ""
  [
    '<article class="card' + soldClass + '"' + typeAttr + untilAttr + matAttr + tailAttr + idAttr + ordAttr + '>'
    mediaHTML ev
    '<div class="card-body">'
    badge
    '<h3>' + esc(ev.workshopName) + '</h3>'
    '<p>' + esc(ev.date.display) + '</p>'
    '<p>' + esc(ev.area) + '</p>'
    '<p>' + esc(ev.location) + '</p>'
    teacher
    registrationHTML ev.registration
    '</div>'
    '</article>'
  ].join "\n"

# Past cards name whoever ran the workshop, so people know who to approach
# about a repeat. Instructor first, then the host, then whoever was handling
# registration.
pastWhoHTML = (ev)->
  r = ev.registration or {}
  c = ev.contact or {}
  if ev.teacher
    '<p class="teacher">With ' + esc(ev.teacher) + '</p>'
  else if ev.host or c.name or r.host
    '<p class="teacher">Hosted by ' + esc(ev.host or c.name or r.host) + '</p>'
  else
    ""

# A way to actually reach them about a repeat. Prefers `contact`, which is who
# to approach NOW; `registration` is the historical record of how people signed
# up at the time, and is only used as a fallback. Only links an email that looks
# like an address — some entries carry a malformed one.
pastContactHTML = (ev)->
  c = ev.contact or {}
  r = ev.registration or {}
  if c.type is "email" and c.email
    '<a class="reg" href="mailto:' + esc(c.email) + '">' + esc(c.label or "Email about a repeat") + '</a>'
  else if c.type is "link" and c.url
    '<a class="reg" href="' + esc(c.url) + '">' + esc(c.label or "See their events") + '</a>'
  else if c.type is "instagram" and c.url
    '<a class="reg" href="' + esc(c.url) + '">Send DM</a>'
  else if r.type is "instagram" and r.url
    '<a class="reg" href="' + esc(r.url) + '">Send DM</a>'
  else if r.type is "email" and r.email and r.email.indexOf("@") > 0
    '<a class="reg" href="mailto:' + esc(r.email) + '">Email about a repeat</a>'
  else
    ""

pastCard = (ev)->
  albums = (ev.photoAlbums or []).map((a)-> '<a class="reg" href="' + esc(a.url) + '">' + esc(a.title) + '</a>').join "\n"
  [
    '<article class="card">'
    mediaHTML ev
    '<div class="card-body">'
    '<h3>' + esc(ev.workshopName) + '</h3>'
    '<p>' + esc(ev.date.display) + '</p>'
    '<p>' + esc(ev.area) + '</p>'
    pastWhoHTML ev
    albums
    pastContactHTML ev
    '</div>'
    '</article>'
  ].join "\n"

byStart = (a, b)->
  as = a.date?.start or "9999"
  bs = b.date?.start or "9999"
  if as < bs then -1 else if as > bs then 1 else 0

CATEGORY_ORDER = [
  "Guild Events"
  "Community Events"
  "Festivals"
  "Art Shows"
  "Craft Sale"
  "Calls for Submission"
]

# ---- Places, north to south ----------------------------------------------
# The events page groups by place, not by category. Someone scanning the list
# is asking "what is near me", and category grouping put almost everything
# under one "Community Events" heading anyway, which sorted nothing.
#
# Places run down the page by latitude, north first, because that is the way a
# map reads. The latitudes are town centres and are not used in code — the
# order of this list is what matters — but they are written down so a new place
# can be slotted into the right gap without anyone having to guess.
# Places live in source/data/places.json, not here, because new ones turn up
# often and adding one should not mean editing the build. A place is a name and
# a latitude; the order on the events page is that latitude, north first, worked
# out here rather than maintained by hand — so a new place cannot land in the
# wrong slot. Freyja, 2026-11-04.
#
# Read once per build and remembered, since every card asks for it.
areaOrderCache = null
areaOrder = ->
  return areaOrderCache if areaOrderCache?
  data = readJSON "source/data/places.json"
  rows = (data?.places or []).filter (pl)-> pl?.name and typeof pl.lat is "number"
  rows.sort (a, b)-> b.lat - a.lat          # north first
  areaOrderCache = rows.map (pl)-> pl.name

# Two sections sit below every place. Online belongs to no latitude, and broom
# workshops are their own thing wherever they happen, so they gather at the
# foot of the page rather than scattering through the towns. A workshop lands
# in Brooms by its name, so nothing has to be tagged by hand: call it a broom
# or a besom and it goes there, and it appears there INSTEAD of under its town,
# never in both.
ONLINE_AREA = "Online"

# An opportunity often belongs to no town — the next Weaving Connections has no
# venue yet, and a call for help does not need one. "Anywhere in Alberta" is a
# real value in opportunities.json (it always was, in the format doc) and must
# not be sent looking for a latitude. Freyja, 2026-11-04.
PROVINCE_WIDE = "Anywhere in Alberta"

# Areas that belong to no latitude and so are not in places.json.
SPECIAL_AREAS = [ONLINE_AREA, PROVINCE_WIDE]

# Sorting by material shows three sections for now, not ten: Willow, then
# Misc for everything else, then the tail below. Freyja's call, 2026-11-04 —
# most events are willow, so ten headings would be one long section and nine
# stubs. The data keeps the real material, so a section can be split out later
# without re-tagging anything. That grouping is done in the browser, so the
# list of sections lives in source/scripts/group.js.

# The event types that get a section of their own at the foot of the page, in
# this order, in both views. Everything else — workshops, open weaves, talks,
# demonstrations — is grouped by place, or by material when the visitor asks
# for that.
#
# These sections are ADDITIONAL in the place view: Baskets in the Garden is
# listed under Tofield and again under Retreats. In the material view they are
# not broken down by material, because sorting by material is a question about
# workshops. Freyja's calls, 2026-11-04.
#
# Brooms was a section here briefly. It is not any more: a broom workshop sits
# with the other workshops in its town, and has a material section of its own
# in the material view instead.
#
# Membership is decided here and written onto the card as data-tail, so the
# browser groups by the same rule rather than by a second copy of it that
# could drift out of step.
TAIL_SECTIONS = [
  { key: "openweave",  label: "Open Weave",  test: (e)-> e.type is "Open Weave" }
  { key: "retreats",   label: "Retreats",    test: (e)-> e.type is "Retreat" }
  { key: "festivals",  label: "Festivals",   test: (e)-> e.category is "Festivals" }
  { key: "artshows",   label: "Art Shows",   test: (e)-> e.category is "Art Shows" }
  { key: "craftsales", label: "Craft Sales", test: (e)-> e.category is "Craft Sale" }
]

# An event can be made of more than one thing — the Sheep Creek open weave is
# willow and whatever people bring — so `material` is either a string or a
# list of them. It then shows under each of those material sections.
materialsOf = (ev)->
  m = ev?.material
  return [] unless m
  if Array.isArray m then m else [m]

# Which foot-of-page sections an event belongs to. It can be in more than one,
# and being in one does NOT take it out of its town or its material: a card is
# allowed to appear twice. Freyja's call, 2026-11-04 — Baskets in the Garden
# belongs under Tofield and under Retreats both.
tailKeys = (ev)->
  sec.key for sec in TAIL_SECTIONS when sec.test ev

anchorSlug = (s)->
  String(s).toLowerCase().replace(/[^a-z0-9]+/g, "-").replace(/^-+|-+$/g, "")

# Every upcoming event, soonest first. Recurring entries ("Third Tuesday of
# each month") have no end date and never fall out.
# Where each event falls in the one true order, by id. The browser regroups
# these same cards by material, and would otherwise end up walking them in
# town order — all of Edmonton's dates, then all of Tofield's. Writing the
# position onto the card as data-order means the browser sorts by exactly the
# same rule as the build, rather than by a second copy of the date logic.
upcomingOrder = {}

upcomingList = ->
  data = readJSON "source/data/events.json"
  return [] unless data?.events
  today = buildDate()
  evs = data.events.filter (e)->
    e.date?.recurring or ((e.date?.end or e.date?.start or "9999") >= today)
  evs.sort byStart
  upcomingOrder[e.id] = i for e, i in evs when e.id
  evs

# The ordered sections of the events page. Shared by the grid and by the index
# of places above it, so the two can never disagree about what is on the page.
upcomingGroups = ->
  evs = upcomingList()
  return [] if evs.length is 0
  # Sections overlap rather than divide: every event is listed under its town,
  # and again under any foot-of-page section it belongs to.
  tails = TAIL_SECTIONS.map (sec)-> evs.filter (e)-> sec.key in tailKeys e
  rest  = evs

  present = []
  for e in rest
    a = e.area or ""
    present.push a unless a in present
  known   = areaOrder().filter (a)-> a in present
  # A place nobody has given a latitude yet still gets a heading, after the
  # ones we have placed. checkData nags about it so it does not stay that way.
  unknown = present.filter((a)-> a isnt ONLINE_AREA and a not in areaOrder()).sort()

  groups = []
  for a in known.concat unknown
    groups.push
      label:  a
      slug:   "area-" + anchorSlug(a)
      events: rest.filter (e)-> (e.area or "") is a
  online = rest.filter (e)-> (e.area or "") is ONLINE_AREA
  groups.push { label: ONLINE_AREA, slug: "area-online", events: online } if online.length
  for sec, i in TAIL_SECTIONS when tails[i].length
    groups.push { label: sec.label, slug: "tail-" + sec.key, events: tails[i] }
  groups

# What sits above the grid: the sort control, and an index of the sections
# below it. The page is one long list, so the index is the short way down to
# the part you want.
#
# The build renders the page grouped by place, and the index to match. The
# "Material" view is the browser's job (group.js): it regroups the cards that
# are actually on the page and rewrites this index to suit. The control is
# therefore rendered hidden and unhidden by that script, so a visitor without
# JavaScript is never shown a button that does nothing. They still get the
# whole list, grouped by place.
eventsNav = ->
  groups = upcomingGroups()
  return "" if groups.length is 0
  isTail = (g)-> g.slug.indexOf("tail-") is 0
  link = (g)->
    '<li><a href="#' + g.slug + '" data-area-link="' + g.slug + '">' + esc(g.label) + '</a></li>'
  shops = (link g for g in groups when not isTail g)

  # The other event types are always listed, in the same order, whether or not
  # anything is coming up. One with nothing behind it is a dead end, so it is
  # plain text rather than a link into an empty section — the same treatment
  # the type filters get. It wakes up on its own when an event of that kind is
  # listed. Freyja asked for the row to be there always, 2026-11-04.
  rest = for sec in TAIL_SECTIONS
    g = (x for x in groups when x.slug is "tail-" + sec.key)[0]
    if g
      link g
    else
      '<li><span class="nav-empty" data-area-empty="tail-' + sec.key + '">' + esc(sec.label) + '</span></li>'

  [
    '<div class="events-nav">'
    '<div class="events-nav-row">'
    '<span class="nav-label" id="nav-workshops">Workshops</span>'
    '<span class="sort-by" hidden>'
    '<span class="sort-by-label" id="sort-by-label">by</span>'
    '<span class="sort-by-buttons" role="group" aria-labelledby="sort-by-label">'
    '<button type="button" class="sort-opt" data-sort="place" aria-pressed="true">Place</button>'
    '<button type="button" class="sort-opt" data-sort="material" aria-pressed="false">Material</button>'
    '</span>'
    '</span>'
    '<nav class="area-index" data-nav="workshops" aria-labelledby="nav-workshops">'
    '<ul>' + shops.join("\n") + '</ul>'
    '</nav>'
    '</div>'
    '<div class="events-nav-row" data-row="other">'
    '<span class="nav-label" id="nav-other">Other events</span>'
    '<nav class="area-index" data-nav="other" aria-labelledby="nav-other">'
    '<ul>' + rest.join("\n") + '</ul>'
    '</nav>'
    '</div>'
    '</div>'
  ].join "\n"

upcomingCards = (limit)->
  evs = upcomingList()
  return '<p class="empty">No upcoming events right now &mdash; check back soon.</p>' if evs.length is 0
  # Limited call (the home page carousel) stays a flat run of cards, and drops
  # sold-out events — the carousel is a teaser, so it should only show things
  # people can still book. The full events page still lists them.
  if limit
    live = evs.filter (e)-> not e.soldOut
    return '<p class="empty">No upcoming events right now &mdash; check back soon.</p>' if live.length is 0
    return live.slice(0, limit).map(eventCard).join "\n"
  # Unlimited call (the events page grid) groups by place, with a full-width
  # heading before each group. .grid-head spans the grid row, so this still
  # lives inside the page's single .card-grid. The id is what the index links
  # to, and what expire.js and filter.js remove or hide along with the group.
  out = []
  for g in upcomingGroups()
    out.push '<h3 class="grid-head" id="' + g.slug + '">' + esc(g.label) + '</h3>'
    out.push g.events.map(eventCard).join("\n")
  out.join "\n"

# The Past grid is past-events.json PLUS anything still sitting in events.json
# whose date has gone by. Moving a finished event between the two files is a
# manual step, and it does not reliably happen — the "daily sync" that was meant
# to do it has never run, so finished events simply stopped appearing anywhere
# (gone from Upcoming by date, never added to Past by hand). The build now ages
# them over on its own.
#
# past-events.json remains the place for CURATION rather than mere existence: an
# entry moved there by hand can carry `highlight`, `photoAlbums` and a `contact`
# for approaching someone about a repeat. A past-events.json entry always wins
# over an events.json entry with the same id, so moving one by hand upgrades the
# card instead of duplicating it.
pastCards = ->
  data = readJSON "source/data/past-events.json"
  evs = (data?.pastEvents or []).slice()
  seen = {}
  seen[e.id] = true for e in evs when e.id
  today = buildDate()
  current = readJSON "source/data/events.json"
  for e in (current?.events or [])
    continue if e.date?.recurring          # "Third Tuesday of each month" never ends
    continue if seen[e.id]                 # already curated in past-events.json
    last = e.date?.end or e.date?.start
    evs.push e if last and last < today

  # A workshop that has run several times shows once, as its most recent
  # outing — eight Berry Baskets down the page told a visitor nothing the
  # first one did not. Same workshop means same name AND same person running
  # it: the teacher, or the host when there is no teacher, which is exactly
  # who the card names. Freyja, 2026-11-04.
  #
  # This is a display rule, not an edit. Every run stays in the data, so the
  # older ones come back if the rule ever changes, and the archiver can keep
  # filing them without having to know about any of this. Note that a curated
  # past-events.json entry does NOT outrank a later run of the same workshop:
  # if a highlight disappears, a newer outing has superseded it, and the
  # highlight belongs on that one instead.
  whoOf = (e)-> e.teacher or e.host or ""
  keyOf = (e)-> (e.workshopName or e.id or "") + "\u0000" + whoOf e
  newest = {}
  for e in evs
    k = keyOf e
    was = newest[k]
    newest[k] = e unless was and (was.date?.start or "") >= (e.date?.start or "")
  evs = (e for e in evs when newest[keyOf e] is e)

  return '<p class="empty">Past event highlights will appear here.</p>' if evs.length is 0
  evs.sort (a, b)->
    return -1 if a.highlight and not b.highlight
    return 1 if b.highlight and not a.highlight
    as = a.date?.start or ""
    bs = b.date?.start or ""
    if bs < as then -1 else if bs > as then 1 else 0
  evs.map(pastCard).join "\n"

# OPPORTUNITIES ##################################################################
# Reads source/data/opportunities.json. Same card markup as events, but the
# entries are calls for people rather than workshops to book.
#   {{OPPORTUNITIES}}    -> all current opportunities
#   {{OPPORTUNITIES:3}}  -> up to 3

# `contact` is one way to respond, or a list of them — Weaving Connections
# wants a form filled in but should still take an email, and the panel has room
# for both. A single object still works; a list renders in order, so put the
# one you most want clicked first. 2026-11-06.
contactHTML = (c) ->
  return "" unless c
  return (contactHTML x for x in c).filter((h)-> h isnt "").join("\n") if Array.isArray c
  switch c.type
    when "email"
      return "" unless c.email and c.email.indexOf("@") > 0
      '<a class="reg" href="mailto:' + esc(c.email) + '">' + esc(c.label or "Get in touch") + '</a>'
    when "link"
      return "" unless c.url
      '<a class="reg" href="' + esc(c.url) + '">' + esc(c.label or "More info") + '</a>'
    when "instagram"
      return "" unless c.url
      '<a class="reg" href="' + esc(c.url) + '">' + esc(c.label or "Send DM") + '</a>'
    else ""

# An opportunity is a different kind of thing from a workshop — it is someone
# asking, not something to book — so its card does not pretend to be an event
# card. No photo, a quieter note-like face, and the whole card opens a panel
# with the full ask and the way to answer it. Freyja, 2026-11-04.
#
# The panel is the HTML popover attribute: the browser opens it, puts it in the
# top layer, closes it on Esc or a click outside, and moves focus. No script of
# ours is involved, which is the house preference. Where popover is not
# supported the panel simply renders in place, below the card, which is a fair
# fallback: everything is still readable and the contact link still works.
oppPanel = (op)->
  pid = "opp-" + sluggify(op.id or op.title)
  rows = []
  rows.push '<p class="opp-row"><span>When</span> ' + esc(op.date.display) + '</p>' if op.date?.display
  rows.push '<p class="opp-row"><span>Where</span> ' + esc(op.area) + '</p>' if op.area
  rows.push '<p class="opp-row"><span>Venue</span> ' + esc(op.location) + '</p>' if op.location
  rows.push '<p class="opp-row"><span>From</span> ' + esc(op.organizer) + '</p>' if op.organizer
  body = if op.details then op.details else op.summary
  [
    '<div class="opp-panel" id="' + pid + '" popover>'
    '<div class="opp-panel-inner">'
    (if op.kind then '<span class="badge badge--kind">' + esc(op.kind) + '</span>' else "")
    '<h3>' + esc(op.title) + '</h3>'
    rows.join "\n"
    (if body then '<p class="opp-body">' + esc(body) + '</p>' else "")
    '<div class="opp-actions">'
    contactHTML op.contact
    '<button type="button" class="opp-close" popovertarget="' + pid + '" popovertargetaction="hide">Close</button>'
    '</div>'
    '</div>'
    '</div>'
  ].filter((s)-> s isnt "").join "\n"

opportunityCard = (op)->
  pid = "opp-" + sluggify(op.id or op.title)
  badge   = if op.kind then '<span class="badge badge--kind">' + esc(op.kind) + '</span>' else ""
  from    = if op.organizer then '<p class="opp-from">From ' + esc(op.organizer) + '</p>' else ""
  summary = if op.summary then '<p class="opp-summary">' + esc(op.summary) + '</p>' else ""
  meta    = [op.date?.display, op.area].filter((x)-> x).join " &middot; "
  # Same self-correcting date stamp the event cards carry. Ongoing calls have
  # no closing date, so they get no data-until and stay put.
  lastDay = if op.date?.ongoing then null else (op.date?.end or op.date?.start)
  untilAttr = if lastDay then ' data-until="' + esc(lastDay) + '"' else ""
  [
    '<article class="card card--opp"' + untilAttr + '>'
    '<div class="card-body">'
    badge
    '<h3>' + esc(op.title) + '</h3>'
    (if meta then '<p class="opp-meta">' + meta + '</p>' else "")
    from
    summary
    # The button is the real control; CSS stretches its hit area over the whole
    # card, so a click anywhere opens the panel without the card itself having
    # to be a button (a heading cannot live inside one).
    '<button type="button" class="opp-open" popovertarget="' + pid + '">Read the full ask<span class="visually-hidden">: ' + esc(op.title) + '</span></button>'
    '</div>'
    '</article>'
    oppPanel op
  ].filter((s)-> s isnt "").join "\n"

opportunityCards = (limit)->
  data = readJSON "source/data/opportunities.json"
  ops = data?.opportunities or []
  today = buildDate()
  ops = ops.filter (o)->
    o.date?.ongoing or ((o.date?.end or o.date?.start or "9999") >= today)
  # dated entries first, soonest first; ongoing ones last
  ops.sort (a, b)->
    ao = if a.date?.ongoing then 1 else 0
    bo = if b.date?.ongoing then 1 else 0
    return ao - bo if ao isnt bo
    byStart a, b
  ops = ops.slice(0, limit) if limit
  return "" if ops.length is 0        # the "post an opportunity" card carries the section
  # The home page shows a sample, so it stays one flat run of cards: headings
  # over a truncated list would promise sections the page does not have.
  return ops.map(opportunityCard).join "\n" if limit
  # The full page separates them. A call from the guild and an ask from someone
  # outside it are different things to answer, and the badge alone did not say
  # which was which. Freyja, 2026-12-02.
  out = []
  for [key, label] in [["guild", "From the guild"], ["community", "From the community"]]
    group = ops.filter (o)-> o.origin is key
    continue if group.length is 0
    out.push '<h3 class="grid-head" id="opps-' + key + '">' + esc(label) + '</h3>'
    out.push group.map(opportunityCard).join "\n"
  out.join "\n"

# NEWSLETTERS ####################################################################
# Reads source/data/newsletters.json — the Buttondown archive, listed by hand.
#   {{NEWSLETTERS}}     -> every issue
#   {{NEWSLETTERS:6}}   -> the most recent 6

newsletterItems = (limit)->
  data = readJSON "source/data/newsletters.json"
  items = data?.newsletters or []
  items.sort (a, b)->
    ap = a.date?.published or ""
    bp = b.date?.published or ""
    if bp < ap then -1 else if bp > ap then 1 else 0
  items = items.slice(0, limit) if limit
  return '<p class="empty">Past newsletters will appear here.</p>' if items.length is 0
  rows = items.map (n)->
    '<li><a href="' + esc(n.url) + '">' + esc(n.title) + '</a>' +
    '<span class="archive-date">' + esc(n.date?.display or "") + '</span></li>'
  '<ul class="archive">' + rows.join("\n") + '</ul>'

# RESOURCES ######################################################################
# Reads source/data/resources.json.
#   {{RESOURCES}}  -> the full list

resourceItems = ->
  data = readJSON "source/data/resources.json"
  items = data?.resources or []
  return '<p class="empty">Resources will appear here.</p>' if items.length is 0
  rows = items.map (r)->
    kind    = if r.kind then '<span class="resource-kind">' + esc(r.kind) + '</span>' else ""
    summary = if r.summary then '<p>' + esc(r.summary) + '</p>' else ""
    byline  = if r.byline then '<p class="resource-byline">' + esc(r.byline) + '</p>' else ""
    ext     = if r.external then ' <span class="resource-ext" aria-hidden="true">&#8599;</span>' else ""
    [
      '<li class="resource-item">'
      kind
      '<div class="resource-detail">'
      '<h3><a href="' + esc(r.url) + '">' + esc(r.title) + '</a>' + ext + '</h3>'
      summary
      byline
      '</div>'
      '</li>'
    ].filter((s)-> s isnt "").join "\n"
  '<ul class="resource-list">' + rows.join("\n") + '</ul>'

# SUPPLIERS ######################################################################
# Reads source/data/suppliers.json — grouped by what they supply.
#   {{SUPPLIERS}}

supplierEntry = (s)->
  title = if s.business and s.name then esc(s.business) + ' <span class="supplier-person">' + esc(s.name) + '</span>'
  else if s.business then esc(s.business)
  else esc(s.name or "")
  loc   = if s.location then '<p class="supplier-location">' + esc(s.location) + '</p>' else ""
  supp  = if s.supplies then '<p>' + s.supplies + '</p>' else ""
  note  = if s.note then '<p class="supplier-note">' + s.note + '</p>' else ""
  links = (s.links or []).map((l)-> '<a href="' + esc(l.url) + '">' + esc(l.label) + '</a>').join("\n")
  linkrow = if links then '<p class="supplier-links">' + links + '</p>' else ""
  [
    '<div class="supplier">'
    '<h4>' + title + '</h4>'
    loc
    supp
    note
    linkrow
    '</div>'
  ].filter((x)-> x isnt "").join "\n"

supplierList = ->
  data = readJSON "source/data/suppliers.json"
  groups = data?.groups or []
  return '<p class="empty">Suppliers will appear here.</p>' if groups.length is 0
  groups.map((g)->
    region = if g.region then ' <span class="supplier-region">' + esc(g.region) + '</span>' else ""
    intro  = if g.intro then '<p class="section-lead">' + g.intro + '</p>' else ""
    [
      '<section class="supplier-group">'
      '<h3>' + esc(g.heading) + region + '</h3>'
      intro
      (g.suppliers or []).map(supplierEntry).join("\n")
      '</section>'
    ].filter((x)-> x isnt "").join "\n"
  ).join "\n"

renderEvents = (html)->
  html = html.replace /\{\{EVENTS_INDEX\}\}/g, -> eventsNav()
  html = html.replace /\{\{EVENTS_UPCOMING:(\d+)\}\}/g, (m, n)-> upcomingCards parseInt(n, 10)
  html = html.replace /\{\{EVENTS_UPCOMING\}\}/g, -> upcomingCards null
  html = html.replace /\{\{EVENTS_PAST\}\}/g, -> pastCards()
  html = html.replace /\{\{OPPORTUNITIES:(\d+)\}\}/g, (m, n)-> opportunityCards parseInt(n, 10)
  html = html.replace /\{\{OPPORTUNITIES\}\}/g, -> opportunityCards null
  html = html.replace /\{\{NEWSLETTERS:(\d+)\}\}/g, (m, n)-> newsletterItems parseInt(n, 10)
  html = html.replace /\{\{NEWSLETTERS\}\}/g, -> newsletterItems null
  html = html.replace /\{\{RESOURCES\}\}/g, -> resourceItems()
  html = html.replace /\{\{SUPPLIERS\}\}/g, -> supplierList()
  html


task "build", "Compile everything", ()->
  dev = not process.env.NETLIFY

  # Bad data must not reach the site. Netlify keeps serving the last good deploy,
  # so this turns a silent publishing mistake into a build that simply does not ship.
  problems = reportData()
  throw new Error "#{problems.length} data problem(s) — run `cake check`. Nothing was built." if problems.length

  rm "public"

  template = read "source/pages/_template.html"

  compile "pages", "source/pages/**/[!_]*.html", (path)->
    dest = replace path, "source/pages/": "public/"
    dest = replace dest, ".html": "/index.html" unless dest.endsWith "index.html"
    parsed = pageMeta read(path)
    html = replace template, "PAGE CONTENT GOES HERE": parsed.body
    html = applyMeta html, parsed.meta, dest
    write dest, googleNewTab renderEvents html

  compile "scripts", ()->
    write "public/scripts.js", concat readAll "source/scripts/**/*.js"

  compile "styles", ()->
    write "public/styles.css", concat readAll "source/styles/**/*.css"

  compile "global assets", "source/assets/**/*.*", (path)->
    copy path, replace path, "source/":"public/"

  compile "data", "source/data/**/*.*", (path)->
    copy path, replace path, "source/":"public/"

  compile "page assets", "source/pages/**/*.!(html)", (path)->
    copy path, replace path, "source/pages/":"public/"


# FONTS CONFIG ####################################################################################

# This URL will be used to generate CSS @font-face rules
baseUrl = "/assets/fonts"

# These paths will be scanned for chars we want to include in font subsets.
pathsToScanForChars = [
  "source/pages/**/*.html"
]

# Add any extra chars to be included
extraChars = ""

# These weights will be used to generate CSS font-weight rules. We exclude "regular" because it's the default.
weights = hairline: 100, thin: 200, light: 300, medium: 500, semibold: 600, bold: 700, extrabold: 800, heavy: 800, black: 900

# These variants will be used to generate CSS font-style rules. We exclude "normal" because it's the default.
variants = { "italic" }

# Slug me
sluggify = (string)->
  string.toLowerCase()
        .replaceAll "'", "" # Remove apostrophes
        .replaceAll /[^a-z0-9\/]+/g, '-' # Replace all runs of non-alphanumeric chars with a single dash
        .replaceAll /-+\//g, "/" # Strip dashes before a slash
        .replaceAll /\/-+/g, "/" # Strip dashes after a slash
        .replace /^-+/, "" # Strip leading dashes
        .replace /-+$/, "" # Strip trailing dashes


# COUNT CHARS ####################################################################################

task "chars", "Scan a bunch of locations to figure out which chars we'll use for subsetting", ()->
  chars = {}

  for file in glob pathsToScanForChars
    for char in Array.from read file
      chars[char] ?= 0
      chars[char]++

  for char in Array.from extraChars
    chars[char] ?= 0
    chars[char]++

  text = Object.keys chars
               .sort()
               .join("")
               .toWellFormed()

  write "Chars.txt", text

  console.log "Updated the Chars.txt file with the following\n" + text

# SUBSET FONTS ####################################################################################

task "fonts", "Create optimized subsets of all fonts in the source folder", ()->

  return console.log "You need to run `cake chars` first" unless exists "Chars.txt"

  rm "source/assets/fonts"

  fontFaceRules = []
  fontClasses = []

  # For each typeface folder in the source folder
  for typefacePath in glob "fonts/*"
    [_, typeface] = typefacePath.split "/"

    mkdir "source/assets/fonts/" + sluggify typeface

    # For each file in this typeface folder
    for filePath in glob "fonts/#{typeface}/*"
      [_, _, file] = filePath.split "/"

      ext = path.extname file
      filename = file.replace ext, ""
      sourcePath = "fonts/#{typeface}/#{file}"
      outputPath = "source/assets/fonts/" + sluggify("#{typeface}/#{filename}") + ext

      # Non-font files, like a Readme or License, just need to be copied straight across and then we're done
      unless [".otf", ".ttf", ".woff", ".woff2"].includes ext
        copy sourcePath, outputPath
        continue

      # Generate a subset font
      execSync "hb-subset \"#{sourcePath}\" --text-file=Chars.txt --layout-features=kern -o #{outputPath}"

      # Convert the subset font to woff2
      unless ext is ".woff2"
        execSync "woff2_compress #{outputPath}"
        rm outputPath

      # We'll use this src in our @font-face rule(s)
      src = '  src: url("' + "#{baseUrl}/#{sluggify typeface}/#{sluggify filename}.woff2" + '") format("woff2");\n'

      # Generate a @font-face rule
      fontFaceRules.push fontFaceRule typeface, filename, src

  # Write out the CSS file
  write "source/assets/fonts.css", [fontFaceRules, fontClasses].flat().join "\n"

fontFaceRule = (typeface, fontname, src)->
  "@font-face {\n  font-display: block;\n" + fontCSS(typeface, fontname) + ";\n" + src + "}"

fontCSS = (typeface, fontname)->
  css = []
  css.push "  font-family:\"#{typeface}\""
  for part in sluggify(fontname).split "-"
    css.push "  font-weight:#{weights[part]}" if weights[part]?
    css.push "  font-style:#{variants[part]}" if variants[part]?
  css.join ";\n"

fontClassName = (typeface, fontname)->
  css = [typeface]
  for part in sluggify(fontname).split "-"
    css.push part if weights[part]? or variants[part]?
  sluggify css.join "-"


# TASKS ###########################################################################################

task "watch", "Recompile on changes.", ()->
  watch "source", "build", reload

task "serve", "Spin up a live reloading server.", ()->
  serve "public"

task "start", "Build, watch, and serve.", ()->
  invoke "chars"
  invoke "fonts"
  invoke "build"
  invoke "watch"
  invoke "serve"
