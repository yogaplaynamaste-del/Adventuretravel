# Little Adventures / Version 2.0
Small feet. Big adventures.

## What you have
A responsive web app and Node.js server, with no npm dependencies. It creates a dated, populated itinerary automatically from a starter catalogue or a configured Google Places API. It is not a public website yet. No account, domain, subscription or API was purchased. The app is a prototype for testing, not a finished paid service.

### Try it locally on a Mac or PC
1. Install Node.js 22+ from https://nodejs.org/ if needed.
2. Unzip the package, open Terminal in the `little_adventures_web` folder, and run `npm start`.
3. Open http://localhost:3000 in a normal browser. Enter Rome, Italy; 7 days; ages 3, 3; click Generate my adventure. Try 14 days in Paris.
4. To run automated tests, use `npm test`.

The included `Little_Adventures_Desktop_Demo.html` is a standalone starter-catalogue preview for desktop browsers. It is not the hosted web app. iPhone Files preview may block JavaScript; use an HTTPS-hosted app on Safari instead.

### Put the prototype online for iPhone testing
1. Create a Git repository containing the contents of `little_adventures_web` (do not include API secrets). Connect it to a Render account, or another Node hosting provider. The supplied render.yaml is a starting point for Render's free web service. Alternatively choose a Node web service, build command `npm install --ignore-scripts`, start command `npm start`.
2. Deploy without any keys initially. Open the provider's HTTPS URL in Safari on a real iPhone. The free host may take time to wake up. Test the form, dates, map links, saving, reloading, editing, import/export, and printing. Use Add to Home Screen if desired; no offline service worker is supplied.
3. If satisfied, enable the optional live integrations below. Do not pay for anything until approved.

### Live destination research
Set GOOGLE_PLACES_API_KEY in the hosting service's environment, not in the frontend. Enable Places API (New) on a Google Cloud project, restrict the key to the API, and set hard quotas. Google also offers a limited demo key for prototyping; check its current eligibility. The server requests 3–5 Text Search Pro calls per generation and sends destination, interests and age range in search queries. No AI model or LLM subscription is used; a deterministic algorithm scores places by interests, child age, pace and budget preference and groups nearby suggestions using straight-line distance. It does not check opening hours on the chosen dates, ticket prices, travel times, age/height restrictions, weather or route accessibility. Live search is not guaranteed to return relevant results. Longer trips may include free days when unique places run out. The current model is one destination per trip, not a multi-city route planner.

Optional: set GOOGLE_MAPS_EMBED_KEY to a separate browser key restricted to your deployed domain and Maps Embed API. This enables an actual embedded map when the customer opens a day map. Without it, starter-catalogue plans have a relative-position sketch and all plans have Google Maps direction links. The sketch is not a road map. Actual routes and transit availability are determined externally by Google Maps.

### Costs (USD, checked 21 December 2026; verify before enabling)
- Render free demo: $0, may sleep. Always-on starter compute: $7/month, subject to provider terms and usage. https://render.com/pricing
- Places Text Search Pro: 5,000 no-cost calls per month per SKU on standard global pricing, then $32 per 1,000 calls at the first paid tier. At 3–5 calls per generation, roughly 1,000–1,666 generations fit within the cap if no other usage. https://developers.google.com/maps/billing-and-pricing/pricing
- Maps Embed: no-cost SKU, requires a configured key; check billing and restrictions. https://developers.google.com/maps/billing-and-pricing/pricing-categories
- Domain, authentication, payment processing, database and commercial compliance work are not included. No services have been purchased.
- MAX_DAILY_PLACES_CALLS defaults to 100 per server process; it resets on restart and is not a hard billing cap. Configure provider quotas before using a real key.

### Commercial launch gates (do not sell yet)
- Deploy and test on real iPhone Safari and Android Chrome; browser automation was blocked by the build environment. Verify date input, maps, export and local storage on device.
- Live Places and embedded maps were not called with real credentials. Verify the integration and error handling with actual responses.
- Add customer authentication, paid access/entitlement, secure checkout, server-side abuse protection and persistent quotas. Current saved trips are browser-local, not cloud synced; users can export JSON. A public URL is not paywalled.
- Review Google Maps Platform terms, Places policies and attribution requirements before commercial use. The prototype can persist provider content in local storage and exports; production must implement compliant storage/refresh, attribution and permitted use. Do not enable commercial live search until resolved. https://developers.google.com/maps/documentation/places/web-service/policies
- Add a privacy policy and terms, explain local storage and provider queries, avoid collecting sensitive information, and assess applicable consumer/privacy laws. Check Little Adventures name/domain/trademark availability. Verify starter catalogue details and age suitability independently.
- Add actual date-specific opening hours, route travel time, verified prices and event data if advertised. The app currently tracks user-entered costs only. Add multi-destination routing if needed.

### Tests performed
`npm test` passes: 40 city/duration combinations, date boundaries, age-sensitive pace, no duplicate named stops, map links, invalid inputs, HTTP serving and mocked live Places responses for a non-catalogue city. JavaScript syntax checked. The optional Playwright browser test is included, but the environment blocked localhost navigation (ERR_BLOCKED_BY_ADMINISTRATOR), and Safari/WebKit was not installed. No claim of completed iPhone testing or live provider verification.

### Files
- public/ : mobile-first app, styles, itinerary engine, eight-city starter catalogue
- server.js : static web server and optional live research endpoint
- tests/ : engine, HTTP/mocked API, and optional Playwright browser test
- render.yaml : free-host deployment configuration
