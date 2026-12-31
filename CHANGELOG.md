# 3.112.0

## Ghostfolio 3.112.0 Release Notes

### Added

- Set up the language localization for Russian (`ru`)

### Changed

- Upgraded `@nestjs/throttler` from version `6.5.0` to `6.8.0`

### Fixed

- Fixed the error message in the _Live Demo_ if the language of the URL differs from the language in the user settings
- Fixed the missing reset of the user on logout (e.g. after an expired session or the creation of an account from the _Live Demo_)
- Fixed the missing reset of the impersonation mode on logout (e.g. after an expired session)
- Fixed the localization of the month in the tooltip of the dividend and investment timeline
- Fixed the validation of the start date in the endpoint to get the market data of a benchmark
- Fixed the redaction of the values in the dividend timeline in a restricted view
- Fixed the redaction of the values in the investment timeline in a restricted view
- Fixed the date shift of the splits in the asset profile dialog of the admin control panel for users in a time zone behind UTC (experimental)
- Fixed the missing validation of dates in the future in the endpoint to add a split of an asset profile (experimental)

### Special Thanks

- @dtslvr
- @resenorlando

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.111.0

## Ghostfolio 3.111.0 Release Notes

### Added

- Added a warning indicator to the net worth in the portfolio summary if the exchange rate is missing
- Set up the language localization for Hungarian (`hu`)
- Added support for _Docker Secrets_ via the `_FILE` suffix of the secret environment variables in the _Docker_ image

### Changed

- Harmonized the style of various buttons
- Deprecated the `api/v1/portfolio/holding` endpoints in favor of the `api/v1/portfolio/holdings` endpoints
- Improved the language localization for German (`de`)
- Upgraded `countries-and-timezones` from version `3.11.0` to `3.13.0`
- Upgraded `ngx-skeleton-loader` from version `14.0.0` to `14.1.0`
- Upgraded `stripe` from version `23.3.0` to `23.4.0`

### Fixed

- Fixed the unrequested switch to an experimental language for logged-in users
- Fixed the missing 200-Day trend in the benchmarks of the markets overview and in the watchlist
- Fixed the warning indicator in the overview if the exchange rate is missing

### Special Thanks

- @dtslvr
- @jellyfishing2346
- @KenTandrian
- @robot2006

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.110.1

## Ghostfolio 3.110.1 Release Notes

### Added

- Added a confirmation dialog to the close holding button of the holding detail dialog

### Changed

- Improved the style of the action buttons in the benchmark detail dialog on mobile
- Improved the style of the action buttons in the holding detail dialog on mobile
- Improved the get quotes functionality of the _Financial Modeling Prep_ service by setting the market state based on the timestamp of the quote
- Improved the language localization for German (`de`)
- Upgraded `papaparse` from version `5.7.0` to `5.7.2`

### Fixed

- Fixed the visibility of the close holding button in the holding detail dialog
- Fixed the parsing of text columns and dates with a time zone in the import of activities from CSV files
- Fixed the value of the accounts if the exchange rate is missing
- Fixed the buying power in the portfolio summary if the exchange rate is missing
- Fixed the allocations on the public page if the exchange rate is missing
- Fixed the status of the Ghostfolio data provider if the subscription has expired

### Special Thanks

- @divitperiwal
- @dtslvr
- @KenTandrian

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.109.0

## Ghostfolio 3.109.0 Release Notes

### Changed

- Harmonized the default expiration date to one month in the create or update access dialog
- Harmonized the default expiration date to one month on the authorization consent screen of OAuth 2.1 for the server of the Model Context Protocol (MCP) (experimental)
- Extended the user detail dialog in the users section of the admin control panel to include the date of the first activity and the number of holdings
- Extended the _Storybook_ stories of the portfolio proportion chart component
- Improved the performance of the portfolio snapshot calculation by loading the historical market data per asset profile
- Improved the language localization for Spanish (`es`)
- Improved the language localization for Swedish (`sv`)
- Upgraded `prettier` from version `3.10.1` to `3.10.3`

### Fixed

- Fixed the portfolio totals and currency conversions if the exchange rate is missing
- Fixed the values in base currency of the activities and the fees if the exchange rate is missing
- Fixed the empty state of the portfolio proportion chart component (with 2 levels) if a value is zero

### Special Thanks

- @dtslvr
- @KenTandrian
- @MeHalogen
- @RamiNoodle733

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.108.0

## Ghostfolio 3.108.0 Release Notes

### Added

- Set up the language localization for Swedish (`sv`)
- Added a confirmation message to the authorization consent screen of OAuth 2.1 for the server of the Model Context Protocol (MCP) (experimental)
- Added a tool to get the scratchpad to the server of the Model Context Protocol (MCP) (experimental)

### Changed

- Improved the usability of the splits table in the asset profile dialog of the admin control panel by adding an actions menu and a confirmation dialog for the deletion (experimental)
- Skipped the _EOD Historical Data_ and _Financial Modeling Prep_ services without an API key in the get quotes and get historical functionality of the data provider service
- Improved the language localization for German (`de`)
- Upgraded `@rekog/mcp-nest` from version `2.0.9` to `2.3.0`
- Upgraded `Nx` from version `23.3.1` to `24.1.1`

### Fixed

- Fixed the values in base currency in the holding detail dialog if the exchange rate is missing
- Fixed the missing localization of the portfolio proportion charts in the asset profile details dialog of the admin control panel
- Fixed the cash balance update in the transfer between accounts and in the creation of an activity if the exchange rate is missing

### Special Thanks

- @0xNorin
- @dtslvr
- @KenTandrian

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.107.0

## Ghostfolio 3.107.0 Release Notes

### Added

- Added the note to the overview tab of the account detail dialog
- Added a scratchpad to the user account page (experimental)

### Changed

- Localized the number formatting of the proportion of net worth and the markets on the allocations page
- Localized the number formatting of the safe withdrawal rate selector on the _FIRE_ page (experimental)
- Localized the number formatting of the y-axis labels in the benchmark comparator
- Localized the number formatting of the percentage in the tooltip of the portfolio proportion chart component
- Localized the number formatting in the tooltip of the world map chart component
- Improved the usability of the dialogs by setting the initial focus to the dialog instead of the close button
- Extended the _Storybook_ stories of the line chart component
- Improved the language localization for Chinese (`zh`)
- Improved the language localization for German (`de`)
- Improved the language localization for Portuguese (`pt`)
- Improved the language localization for Ukrainian (`uk`)
- Upgraded `@internationalized/number` from version `3.6.9` to `3.6.10`
- Upgraded `chart.js` from version `4.6.2` to `4.6.3`

### Fixed

- Fixed the gradient of the line chart component for negative values
- Fixed the deletion of the market data of a currency in the historical market data table of the admin control panel
- Fixed the investment of a holding which is bought and sold on the same day in the portfolio calculation

### Special Thanks

- @dtslvr
- @EuJotaj
- @isihussain
- @KenTandrian
- @ohad6k

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.106.0

## Ghostfolio 3.106.0 Release Notes

### Changed

- Localized the number formatting of the y-axis labels in the investment chart component
- Localized the number formatting of the y-axis labels in the _FIRE_ calculator
- Skipped the data providers that cannot handle a symbol in the get quotes functionality of the data provider service
- Removed the deprecated `api/v1/admin/user`, `api/v1/user/:id` and `api/v1/user/:id/access-token` endpoints in favor of the `api/v1/users` endpoints
- Improved the language localization for Japanese (`ja`)
- Improved the language localization for Portuguese (`pt`)
- Upgraded `stripe` from version `23.1.0` to `23.3.0`
- Upgraded `undici` from version `8.12.4` to `8.14.1`

### Fixed

- Fixed an issue with the empty holdings section of a portfolio without holdings in the _Copy AI prompt to clipboard_ actions on the analysis page and in the tool to get the portfolio of the server of the Model Context Protocol (MCP) (experimental)
- Fixed an issue with the algebraic sign of a percentage rounded to zero in the _Copy AI prompt to clipboard_ actions on the analysis page and in the tools of the server of the Model Context Protocol (MCP) (experimental)
- Fixed the status code of the endpoint to add an asset profile if the asset profile already exists

### Special Thanks

- @davidcelekli
- @dtslvr
- @EuJotaj
- @jellyfishing2346
- @KenTandrian
- @yuk1-kondo

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.105.0

## Ghostfolio 3.105.0 Release Notes

### Added

- Added the authorization consent screen of OAuth 2.1 for the server of the Model Context Protocol (MCP) (experimental)

### Changed

- Improved the style of the loading indicators in the tables
- Moved the tags in the overview tab of the account detail dialog from experimental to general availability
- Migrated _Storybook_ from `@storybook/angular` to `@storybook/angular-vite` and removed `@angular-devkit/build-angular`
- Deprecated the `api/v1/admin/profile-data` endpoints in favor of the `api/v1/asset-profiles` endpoints
- Extended the endpoint to update the asset profile data (`PATCH api/v1/asset-profiles/:dataSource/:symbol`) in the _Public API_ to support all the fields of the asset profile (experimental)
- Hardened the validation of the countries and the sectors in the endpoint to update the asset profile data
- Hardened the validation of the request body in the endpoint to test the scraper configuration
- Improved the language localization for French (`fr`)
- Improved the language localization for German (`de`)
- Upgraded `@trivago/prettier-plugin-sort-imports` from version `6.0.2` to `6.0.3`
- Upgraded `chartjs-chart-treemap` from version `4.2.2` to `5.0.2`

### Fixed

- Fixed the rendering of the country flags in _Chromium_-based browsers on _Windows_
- Fixed an internal server error in the endpoints with an invalid data source parameter

### Special Thanks

- @dtslvr
- @fchatterji
- @KenTandrian

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.104.0

## Ghostfolio 3.104.0 Release Notes

### Added

- Added the authorization preview and consent endpoints of OAuth 2.1 to the server of the Model Context Protocol (MCP) (experimental)

### Changed

- Extended the benchmark detail dialog to include the minimum and the maximum price (experimental)
- Extended the content of the pricing page
- Changed the serve executor of the client from `@nx/angular:dev-server` to `@angular/build:dev-server`
- Hardened the authentication with _Google_
- Hardened the authentication with _OpenID Connect_ (`OIDC`) (experimental)
- Hardened the validation of the request bodies in the authentication endpoints
- Hardened the validation of the request bodies in the subscription endpoints
- Improved the language localization for Korean (`ko`)
- Upgraded the `Node.js` engine from version `>=22.23.5` to `>=22.24.0` (`package.json`)
- Upgraded `ionicons` from version `8.1.0` to `8.1.1`

### Fixed

- Fixed the validation of the holdings in the asset profile endpoints
- Fixed the allocation of the holdings in imported asset profiles
- Fixed the exposed `X-Powered-By` header in the responses of _Bull Board_

### Special Thanks

- @CokeRoach
- @dtslvr
- @KenTandrian
- @ofri-peretz

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.103.0

## Ghostfolio 3.103.0 Release Notes

- Added an empty state to the benchmark detail dialog
- Added `oauthRefreshTokenHash` to the `Access` database schema

### Changed

- Moved the refresh tokens of OAuth 2.1 in the server of the Model Context Protocol (MCP) from _Redis_ to the database (experimental)
- Improved the language localization for French (`fr`)
- Upgraded the _Docker_ actions in the _Docker image CD_ _GitHub Action_
- Upgraded `bootstrap` from version `5.3.8` to `5.3.9`
- Upgraded `bull-board` from version `9.10.4` to `9.14.0`
- Upgraded `chart.js` from version `4.6.1` to `4.6.2`

### Fixed

- Fixed the missing error state in the benchmark detail dialog
- Fixed the keyboard selection of the _Manage Benchmarks_ option in the benchmark comparator on the analysis page
- Fixed the swapped percentages in the static portfolio analysis rule: _Fees_ (Fee Ratio)
- Fixed the missing historical market data of watchlist items before the date of the first activity
- Fixed the missing mapping for Congo in the country weightings of the _Financial Modeling Prep_ service
- Fixed an internal server error in the authentication with _OpenID Connect_ (`OIDC`) if it is disabled (experimental)

### Special Thanks

- @Catsuri33
- @dtslvr
- @KenTandrian

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.102.0

## Ghostfolio 3.102.0 Release Notes

### Added

- Added a _Manage Asset Profile_ button for administrators to the benchmark detail dialog
- Added a _Manage Currencies_ option for administrators to the base currency selector in the user settings of the user account page
- Added the token endpoint of OAuth 2.1 to the server of the Model Context Protocol (MCP) (experimental)

### Changed

- Extended the coupon system to support the duration extension of the current subscription offer
- Pinned the _Node.js_ version in `.nvmrc` and reused it in the _Build code_ _GitHub Action_
- Improved the language localization for German (`de`)
- Improved the language localization for Spanish (`es`)
- Upgraded `@ionic/angular` from version `8.8.12` to `8.8.19`
- Upgraded `ionicons` from version `8.0.13` to `8.1.0`

### Fixed

- Fixed the date shift of the market data in the portfolio calculation in time zones behind UTC
- Fixed the date shift of the historical market data in the asset profile dialog and the holding detail dialog for users in a time zone behind UTC
- Fixed the dates of manually entered historical market data in time zones other than UTC
- Fixed the missing labels of the docker image

### Special Thanks

- @CoderVJain
- @dtslvr
- @jfjauvin
- @KenTandrian
- @Manavagg2003
- @piggei

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.101.0

## Ghostfolio 3.101.0 Release Notes

### Changed

- Improved the language localization for Chinese (`zh`)
- Upgraded `dotenv` from version `18.0.9` to `18.0.10`
- Upgraded `ng-extract-i18n-merge` from version `3.4.0` to `3.5.0`
- Upgraded `prettier` from version `3.9.10` to `3.10.1`
- Upgraded `prisma` from version `7.10.0` to `7.10.1`
- Upgraded `yahoo-finance2` from version `4.0.5` to `4.0.6`

### Fixed

- Fixed the duplicate data point of today in the chart of the holding detail dialog
- Fixed the case-insensitive sorting in the platform management of the admin control panel
- Fixed the case-insensitive sorting in the tag management of the admin control panel
- Fixed the missing localization of the range label in the paginator
- Fixed the requests of the twitter bot service with dummy credentials

### Special Thanks

- @dtslvr
- @KenTandrian

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.100.0

## Ghostfolio 3.100.0 Release Notes

### Changed

- Upgraded the `Node.js` engine from version `>=22.23.4` to `>=22.23.5` (`package.json`)
- Upgraded `@modelcontextprotocol/core` and `@modelcontextprotocol/server` from version `2.3.1` to `2.4.0`
- Upgraded `@modelcontextprotocol/node` from version `2.1.1` to `2.1.2`
- Upgraded `@rekog/mcp-nest` from version `2.0.8` to `2.0.9`
- Upgraded `dotenv` from version `18.0.3` to `18.0.9`
- Upgraded `stripe` from version `23.0.1` to `23.1.0`
- Upgraded `undici` from version `8.12.3` to `8.12.4`

### Special Thanks

- @dtslvr
- @KenTandrian
- @ZainnQureshii

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.99.0

## Ghostfolio 3.99.0 Release Notes

### Added

- Added `comment` to the `AccountBalance` database schema as a preparation for notes in the account balances
- Added the discovery endpoints of OAuth 2.1 to the server of the Model Context Protocol (MCP) (experimental)

### Changed

- Improved the _Storybook_ stories of the accounts table component
- Improved the _Storybook_ stories of the activities table component
- Changed the build executor of the client from `@nx/angular:browser-esbuild` to `@nx/angular:application`
- Improved the language localization for German (`de`)
- Improved the language localization for Polish (`pl`)
- Improved the language localization for Spanish (`es`)
- Upgraded `ngx-skeleton-loader` from version `13.0.0` to `14.0.0`

### Special Thanks

- @dtslvr
- @KenTandrian
- @kodzonko
- @Lyndros

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.98.0

## Ghostfolio 3.98.0 Release Notes

### Changed

- Improved the content of the pricing page
- Changed the viewport to resize the content when the on-screen keyboard opens on _Android_ (`interactive-widget=resizes-content`)
- Improved the meta descriptions of the public pages and the blog posts
- Disabled the biometric authentication on all devices when generating a new _Security Token_
- Improved the language localization for German (`de`)

### Fixed

- Fixed the flickering of the navigation items in the header for logged-in users
- Fixed the height of the dialogs on mobile
- Fixed the description of the `ROOT_URL` requirement for the server of the Model Context Protocol (MCP) (experimental)

### Special Thanks

- @dtslvr
- @KenTandrian

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.97.0

## Ghostfolio 3.97.0 Release Notes

### Changed

- Improved the content of the pricing page
- Improved the language localization for German (`de`)
- Upgraded `stripe` from version `23.0.0` to `23.0.1`

### Fixed

- Fixed the value of zero in the portfolio performance for date ranges starting after the end of an expired portfolio snapshot

### Special Thanks

- @dtslvr
- @KenTandrian

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.96.0

## Ghostfolio 3.96.0 Release Notes

### Changed

- Extended the sectors mapping in the data enhancer for asset profile data via _Trackinsight_
- Improved the logging of the `web_fetch` tool in the `FetchService`
- Improved the validation of the `WEB_FETCH_ROUTES` setting in the `FetchService`
- Improved the validation of the response of the `web_fetch` tool in the `FetchService`
- Deprecated the `api/v1/admin/user`, `api/v1/user/:id` and `api/v1/user/:id/access-token` endpoints in favor of the `api/v1/users` endpoints
- Improved the language localization for German (`de`)
- Upgraded `chart.js` from version `4.5.1` to `4.6.1`

### Fixed

- Fixed the overwrite of `countries`, `holdings` and `sectors` with empty values in the data gathering of asset profiles
- Fixed the validation of the responses in the data enhancer for asset profile data via _Trackinsight_

### Special Thanks

- @dtslvr
- @KenTandrian

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.94.0

## Ghostfolio 3.94.0 Release Notes

### Changed

- Improved the data source filter in the historical market data table of the admin control panel to only list the data providers in use
- Restricted the health check endpoint of the AI service (`GET api/v1/health/ai`) to administrators
- Increased the timeout in the health check endpoint of the AI service to 30 seconds
- Deprecated the `api/v1/access` endpoints in favor of the `api/v1/accesses` endpoints
- Deprecated the `api/v1/account` and `api/v1/account-balance` endpoints in favor of the `api/v1/accounts` endpoints
- Improved the performance of the code style check in the build workflow by skipping the warning-level rules of _ESLint_
- Refreshed the cryptocurrencies list
- Upgraded `undici` from version `8.12.2` to `8.12.3`

### Fixed

- Fixed the double submission of forms in the account detail dialog, the create or update access dialog, the historical market data editor, the import activities dialog, the coupon system and the create asset profile dialog of the admin control panel
- Fixed an issue where the benchmarks in the markets overview were not updated after adding or deleting a benchmark
- Fixed an issue where users could grant a private access to themselves
- Fixed the status code of the endpoints to add and delete a benchmark if the asset profile does not exist
- Fixed the git-hook via `husky` to lint and check the formatting of the uncommitted changes before a commit

### Special Thanks

- @dtslvr
- @slagiewka

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.93.0

## Ghostfolio 3.93.0 Release Notes

### Changed

- Moved the support for filtering by activity type on the activities page from experimental to general availability
- Moved the allocation in the accounts tab of the holding detail dialog from experimental to general availability
- Moved the quantity in the accounts tab of the holding detail dialog from experimental to general availability
- Improved the style of the menu button in the asset profile details dialog of the admin control panel
- Improved the style of the menu button in the user detail dialog of the admin control panel
- Improved the consistency of the import of activities with _Ghostfolio AI_ (experimental)

### Fixed

- Fixed a race condition in the creation of an account balance
- Fixed the handling of an output of the model which does not agree with the schema in the import of activities with _Ghostfolio AI_ (experimental)

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.92.0

## Ghostfolio 3.92.0 Release Notes

### Changed

- Extended the creation and the import of activities to support the asset profiles of a premium data provider which the user already has
- Improved the performance of the historical market data table of the admin control panel by counting the market data per asset profile
- Improved the performance of the historical market data table of the admin control panel by querying subscription usage in a single database query
- Improved the matching of assets in the import of activities with _Ghostfolio AI_ to include closed positions and excluded accounts (experimental)
- Hardened the `POST api/v1/import` endpoint by hiding internal error messages
- Upgraded `Nx` from version `23.2.1` to `23.3.1`
- Upgraded `zod` from version `4.6.5` to `4.6.7`

### Fixed

- Fixed the width of the content in the overview tab of the account detail dialog, the asset profile details dialog of the admin control panel and the holding detail dialog
- Fixed the state of the market data in the historical market data gathering endpoint for a specific date

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.91.0

## Ghostfolio 3.91.0 Release Notes

### Added

- Added a link to the holdings tab in the holdings table on the overview tab of the home page (experimental)

### Changed

- Extended the account detail dialog to include the change and the performance (experimental)
- Improved the market price in the benchmark detail dialog by adding the currency and reducing the precision on mobile
- Improved the style of the close button in the dialog footer component
- Improved the style of the close button in the dialog header component
- Restricted the asset endpoint (`GET api/v1/asset/:dataSource/:symbol`) to authenticated users
- Refined the MCP server instructions based on the user’s subscription (experimental)
- Improved the language localization for German (`de`)
- Upgraded `prettier` from version `3.9.9` to `3.9.10`

### Fixed

- Fixed a transaction timeout for presets in the historical market data table of the admin control panel
- Added the missing permission check in the `GET api/v1/import/dividends/:dataSource/:symbol` endpoint

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.90.0

## Ghostfolio 3.90.0 Release Notes

### Changed

- Extended the variations of the interstitials for the subscription by a trial
- Deprecated the `api/v1/auth-device` endpoint in favor of the `api/v1/auth-devices` endpoint
- Deprecated the `api/v1/exchange-rate` endpoint in favor of the `api/v1/exchange-rates` endpoint
- Upgraded the `Node.js` engine from version `>=22.22.3` to `>=22.23.4` (`package.json`)
- Upgraded `@modelcontextprotocol/core` and `@modelcontextprotocol/server` from version `2.0.0` to `2.3.1`
- Upgraded `@modelcontextprotocol/node` from version `2.0.0` to `2.1.1`
- Upgraded `@rekog/mcp-nest` from version `2.0.7` to `2.0.8`
- Upgraded `undici` from version `8.11.2` to `8.12.2`

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.89.0

## Ghostfolio 3.89.0 Release Notes

### Added

- Added a _Storybook_ story for the file drop area component

### Changed

- Improved the layout of the user account settings on mobile
- Improved the usability of the activities page by eliminating the reload on canceling the import activities dialog
- Improved the loading state of the file drop area component
- Improved the accessibility of the _Buy me a coffee_ button on the about page
- Improved the accessibility of the entity logo component
- Extracted the file drop area of the import activities dialog to a reusable component
- Improved the performance of the historical market data table of the admin control panel by loading only the latest market price per asset profile
- Introduced a cooldown of 12 hours for the asset profile and exchange rate gathering on activity creation by retaining the completed jobs
- Deprecated the `api/v1/platform` endpoints in favor of the `api/v1/platforms` endpoints

### Fixed

- Fixed the missing localization of the date picker in the _FIRE_ calculator
- Fixed the missing localization of the date picker in the asset profile details dialog of the admin control panel
- Fixed the missing tooltip of the client of the last request in the users table of the admin control panel

### Special Thanks

- @dtslvr
- @pcbeingused333

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.88.0

## Ghostfolio 3.88.0 Release Notes

### Added

- Added the _Return on Investment_ (ROI) performance calculation type (experimental)
- Added a tool to update the cash balance of an account to the server of the Model Context Protocol (MCP) (experimental)
- Exposed the `REDIS_TLS` environment variable to enable the TLS connection to _Redis_

### Changed

- Improved the accessibility of the _Google_ icon in the login with access token dialog
- Improved the accessibility of the _Google_ icon on the registration page
- Improved the search by ISIN number in the _Financial Modeling Prep_ service
- Upgraded `bull-board` from version `9.10.1` to `9.10.4`

### Fixed

- Fixed the alignment of the bars in the investment chart component
- Fixed the data source mapping in the data provider service to apply only to the mapped data source

### Special Thanks

- @dtslvr
- @KenTandrian

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.87.0

## Ghostfolio 3.87.0 Release Notes

### Added

- Added a _Storybook_ story for the investment chart component

### Changed

- Highlighted the negative values in the performance timeline chart on the analysis page (experimental)
- Moved the investment chart component to `@ghostfolio/ui`
- Improved the matching of assets in the import of activities with _Ghostfolio AI_ to prefer the holdings of the user (experimental)
- Extended the holdings table by the ISIN in the _Copy AI prompt to clipboard_ actions on the analysis page and in the tool to get the portfolio of the server of the Model Context Protocol (MCP) (experimental)
- Hardened the validation of the date in the endpoint to create an account balance
- Improved the language localization for German (`de`)
- Upgraded `bootstrap` from version `4.6.2` to `5.3.8`
- Upgraded `stripe` from version `22.6.2` to `23.0.0`

### Fixed

- Fixed an exception in the authentication interceptor when the time zone of the browser is not available
- Fixed the missing `userId` in the unique constraint of the `AccountBalance` database schema

### Special Thanks

- @Asymtode712
- @dtslvr
- @KenTandrian

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.86.0

## Ghostfolio 3.86.0 Release Notes

### Added

- Added support to paste a file in the import activities dialog

### Changed

- Improved the style of the stepper in the user account registration dialog
- Improved the labels of the client of the last request in the users section of the admin control panel
- Improved the language localization for German (`de`)

### Fixed

- Fixed the missing platform icon in the preview step of the activities import
- Fixed the start date of the date range filter on the activities page and in the dividend timeline chart on the analysis page
- Fixed the link of the _Manage Asset Profile_ button in the holding detail dialog before the holding has loaded

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.85.0

## Ghostfolio 3.85.0 Release Notes

### Added

- Added an option to enable _Ghostfolio AI_ in the user settings of the user account page (experimental)
- Added an icon to indicate the client of the last request in the users table of the admin control panel

### Changed

- Removed the deprecated `SymbolProfile` field from the endpoint `POST api/v1/activities`
- Upgraded `ai` from version `7.0.114` to `7.0.127`

### Fixed

- Fixed the border color of the drop area in the import activities dialog (dark mode)
- Fixed the start date of the investment timeline chart on the analysis page
- Fixed the matching of assets and accounts in the import of activities with _Ghostfolio AI_ (experimental)
- Fixed an issue where the update of an activity could change the asset class and asset sub class of an asset profile which does not belong to the user

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.84.2

## Ghostfolio 3.84.2 Release Notes

### Added

- Added the endpoint to read the activities of a CSV, JPEG, PDF or PNG file with _Ghostfolio AI_ (`POST api/v1/ai/activities`) (experimental)

### Changed

- Simplified the portfolio performance on the overview tab of the home page by hiding the currency on mobile
- Extended the user detail dialog in the users section of the admin control panel to include the client of the last request
- Updated the _Privacy Policy_
- Extended the import of activities to support CSV files of other brokers, images and PDF files with _Ghostfolio AI_ (experimental)
- Extended the access to share the portfolio with the Model Context Protocol (MCP) to support the _View_ and the _View and manage_ permissions (experimental)
- Improved the performance of getting the historical market data by selecting only the required columns
- Improved the language localization for German (`de`)

### Fixed

- Fixed the _Copy AI prompt to clipboard_ actions on the analysis page in impersonation mode to be based on the impersonated user (experimental)
- Fixed the start date of the date ranges for instances in time zones with a negative UTC offset
- Fixed the dates of the benchmark in the benchmark comparator on the analysis page for instances in time zones with a negative UTC offset
- Fixed the value of the accounts by excluding the cash balance when filtering by an asset class other than liquidity on the accounts page and the allocations page
- Fixed the value of the accounts by excluding the cash balance when filtering by an asset class other than liquidity in the server of the Model Context Protocol (MCP) (experimental)
- Fixed the missing check of the inactive role and of the daily request limit in the server of the Model Context Protocol (MCP) (experimental)

### Special Thanks

- @dtslvr
- @KenTandrian

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.82.0

## Ghostfolio 3.82.0 Release Notes

### Added

- Extended the content of the _General_ section by information about the import of activities from _Interactive Brokers_ on the Frequently Asked Questions (FAQ) page

### Changed

- Extended the user account deletion flow in the user settings of the user account page to users without a _Security Token_ within 14 days after the registration
- Improved the _Storybook_ stories of the account selector, accounts table, activities table and holdings table components
- Removed an unnecessary index from the market data database table
- Refreshed the cryptocurrencies list
- Improved the language localization for Spanish (`es`)

### Fixed

- Fixed the missing list numbers in the top and bottom holdings on the analysis page in Safari
- Fixed the missing first data point in the portfolio evolution chart on the analysis page
- Fixed the end date of calendar year date ranges in the portfolio performance calculation for instances in time zones with a negative UTC offset
- Fixed the missing mapping for Korea in the country weightings of the _Financial Modeling Prep_ service

### Special Thanks

- @dtslvr
- @jellyfishing2346
- @KenTandrian
- @Lyndros

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.81.0

## Ghostfolio 3.81.0 Release Notes

### Changed

- Moved the performance calculation including dividends (total return) from experimental to general availability
- Improved the language localization for German (`de`)
- Improved the language localization for Turkish (`tr`)

### Fixed

- Fixed the visibility of the asset class, asset sub class, fee and quantity fields of a valuable in the create activity dialog
- Fixed the missing mapping for Aland Islands in the country weightings of the _Financial Modeling Prep_ service
- Fixed the net performance percentage of date ranges in the portfolio performance calculation by weighting the average investment by the number of days between the chart dates
- Fixed the start date of calendar year date ranges in the portfolio performance calculation
- Fixed an issue where the Content Security Policy in HTTP security headers blocked the status check of the Ghostfolio data provider when `ENABLE_FEATURE_SECURITY_HEADERS` was enabled (experimental)

### Special Thanks

- @dtslvr
- @erenemrearik
- @KenTandrian

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.80.2

## Ghostfolio 3.80.2 Release Notes

### Added

- Exposed the `ENABLE_FEATURE_SECURITY_HEADERS` environment variable to enable HTTP security headers (experimental)

### Changed

- Improved the portfolio snapshot calculation to get the quotes of active holdings only
- Improved the performance of getting the latest market data by optimizing the indexes of the market data table
- Deprecated `SymbolProfile` in favor of `assetProfile` in the endpoint `POST api/v1/activities`
- Upgraded `Nx` from version `23.1.1` to `23.2.1`

### Fixed

- Fixed a layout issue in the top and bottom holdings of the analysis page by truncating long names
- Fixed the missing thousands separator of 4-digit numbers in certain locales
- Fixed an issue where holdings without a market price have been valued at the unit price of a dividend, a fee, an interest or a liability
- Fixed the check for today in the current rate service for instances running in a time zone behind UTC

### Special Thanks

- @antoniodgonzalez
- @dtslvr
- @KenTandrian

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.79.0

## Ghostfolio 3.79.0 Release Notes

### Added

- Extended the _Public API_ with the liveness probe endpoint (`GET api/v1/health/liveness`) (experimental)
- Added the graceful shutdown of the server on `SIGINT` and `SIGTERM`
- Added `stop_grace_period` to the _Ghostfolio_ service in the `docker-compose` file (`docker-compose.yml`)

### Changed

- Localized the number formatting in the chart of the holdings tab on the home page
- Moved the dividend and the dividend yield in the holding detail dialog from experimental to general availability
- Changed the installation of the dependencies from `npm install` to `npm ci` in the `Dockerfile`
- Upgraded `@simplewebauthn/browser` and `@simplewebauthn/server` from version `13.3` to `14.0`
- Upgraded `nestjs` from version `11.2.3` to `11.2.6`

### Fixed

- Fixed an issue with the algebraic sign in the tooltip of the chart of the holdings tab on the home page
- Fixed the asset profile of the activities after a fee, an interest or a liability with the same symbol in the activities import

### Todo

- Add `stop_grace_period: 1m` to the _Ghostfolio_ service in your `docker-compose` file (see `docker-compose.yml`)

### Special Thanks

- @dtslvr
- @KenTandrian

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.78.0

## Ghostfolio 3.78.0 Release Notes

### Added

- Added the server of the Model Context Protocol (MCP) to the features page (experimental)

### Changed

- Improved the label of the cash positions in the holdings charts and table
- Excluded the cash position in the base currency from the holdings table on the overview tab of the home page (experimental)
- Extended the tools to get the activities, the portfolio and the watchlist in the server of the Model Context Protocol (MCP) to include the data source (experimental)
- Removed the deprecated `SymbolProfile` field from the endpoints `GET api/v1/activities`, `GET api/v1/activities/:id` and `POST api/v1/import`
- Improved the language localization for German (`de`)
- Upgraded `@openrouter/ai-sdk-provider` from version `3.0.0` to `3.1.0`
- Upgraded `ai` from version `7.0.37` to `7.0.114`
- Upgraded `dotenv` from version `17.4.2` to `18.0.3`

### Fixed

- Fixed the calculation of the interest in the account detail dialog for activities with a quantity other than one
- Fixed the positive performance from the all time high in the watchlist
- Fixed the portfolio calculation for holdings with historical market prices between the chart dates
- Fixed the asset profile identifier in the historical market data gathering of the `POST api/v1/activities` endpoint

### Special Thanks

- @dtslvr
- @KenTandrian

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.77.0

## Ghostfolio 3.77.0 Release Notes

### Added

- Added a tool to get the performance to the server of the Model Context Protocol (MCP) (experimental)

### Changed

- Upgraded `prettier` from version `3.9.6` to `3.9.9`
- Upgraded `undici` from version `8.10.0` to `8.11.2`

### Fixed

- Fixed the filtering by holding in the server of the Model Context Protocol (MCP) (experimental)

### Special Thanks

- @dtslvr
- @KenTandrian

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.76.0

## Ghostfolio 3.76.0 Release Notes

### Added

- Added a loading indicator to the platform management of the admin control panel
- Added a loading indicator to the tag management of the admin control panel
- Added a _Refresh_ action to the user detail dialog menu in the admin control panel
- Added the total column to the table of the tag management in the admin control panel

### Changed

- Improved the charts to update their colors if the appearance is set to auto and the operating system switches between light and dark mode
- Extended the emergency fund dialog in the portfolio summary to include the currency suffix
- Extended the user detail dialog in the users section of the admin control panel to include the last request
- Migrated the client to the code generated by the new `prisma-client` generator of _Prisma_
- Improved the language localization for German (`de`)
- Migrated from `lodash` to `lodash-es`

### Fixed

- Fixed the colors of the investment chart component (dark mode)
- Fixed the colors of the charts if the appearance is set to light and the operating system uses dark mode
- Fixed the allocation column of the top holdings of ETFs on the allocations page after a change of the user settings
- Fixed the allocation column of the top holdings of funds other than ETFs on the allocations page
- Fixed the value column of the top holdings of ETFs on the allocations page in the _Presenter View_
- Fixed the projected sustainable retirement income on the _FIRE_ page for a projected total amount of zero (experimental)
- Fixed the sustainable retirement income on the _FIRE_ page for redacted values
- Fixed the emergency fund in the portfolio summary for redacted values
- Fixed the redaction of `valueInBaseCurrency` in the holdings of ETFs in a restricted view
- Fixed the redaction of `comment`, `scraperConfiguration` and `symbolMapping` in the asset profile relation of the activities in a restricted view
- Resolved the data source transformation in the asset profile relation of the activities

### Special Thanks

- @dtslvr
- @KenTandrian
- @slagiewka

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.75.0

## Ghostfolio 3.75.0 Release Notes

### Changed

- Extended the net performance on the analysis page to include the dividends (experimental)
- Extended the net performance in the portfolio summary to include the dividends (experimental)
- Improved the get quotes functionality of the _Manual_ service
- Migrated the historical market data editor dialog from `ngModel` to form control
- Migrated the _ESLint_ configuration to the flat config format without `FlatCompat`
- Upgraded `chartjs-chart-treemap` from version `4.2.0` to `4.2.2`

### Fixed

- Fixed an issue where holdings without a quote have been valued at the unit price of the latest activity instead of the latest market price
- Fixed the discovery of the _OpenID Connect_ (`OIDC`) configuration for issuer URLs with a trailing slash (experimental)

### Special Thanks

- @DavidReque
- @dtslvr
- @KenTandrian
- @yar01110

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.74.0

## Ghostfolio 3.74.0 Release Notes

### Added

- Added the dividend performance to the analysis page (experimental)

### Changed

- Simplified the portfolio summary by hiding the currency on mobile
- Improved the performance of the logo endpoints by enabling the browser cache
- Improved the language localization for Catalan (`ca`)
- Improved the language localization for German (`de`)

### Fixed

- Fixed the wrapping of the name column in the accounts table component on mobile
- Fixed the sorting of the watchlist for asset profiles without a name

### Special thanks

- @Ahson-Shaikh
- @dtslvr
- @Nfreakz

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.72.0

## Ghostfolio 3.72.0 Release Notes

### Added

- Added a tool to get the watchlist to the server of the Model Context Protocol (MCP) (experimental)

### Changed

- Extended the cache key of the portfolio snapshot by the performance calculation type
- Hardened the validation of the device id in the biometric authentication
- Upgraded `stripe` from version `22.5.0` to `22.6.2`

### Fixed

- Fixed the net performance percentage of date ranges in the portfolio performance calculation by including the gross performance at the start date

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.71.0

## Ghostfolio 3.71.0 Release Notes

### Added

- Added a hint for the performance calculation type to the analysis page
- Added support for country codes to the entity logo component and used it for cash holdings and currency selectors

### Changed

- Localized the default account name created during user registration
- Improved the performance of the watchlist by removing an unnecessary index from the market data table
- Improved the performance of deleting a watchlist item
- Extended the `POST api/v1/user` endpoint by the language code
- Improved the language localization for German (`de`)
- Upgraded `@internationalized/number` from version `3.6.7` to `3.6.8`
- Upgraded `bull-board` from version `9.8.0` to `9.9.0`
- Upgraded `marked` from version `17.0.2` to `18.0.12`
- Upgraded `ngx-markdown` from version `22.0.0` to `22.0.2`

### Fixed

- Fixed the missing account balance of the current day for users in a time zone ahead of the instance

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.70.1

## Ghostfolio 3.70.1 Release Notes

### Added

- Added the holdings table to the overview tab of the home page on desktop (experimental)
- Added a tool to search for asset profiles to the server of the Model Context Protocol (MCP) (experimental)

### Changed

- Improved the style of the activity type filter on the activities page (experimental)
- Improved the style of the no activities info component
- Improved the style of the selector in the benchmark comparator
- Improved the responsive layout of the holdings table in simplified mode
- Improved the language localization for Chinese (`zh`)
- Improved the language localization for German (`de`)
- Upgraded `@codewithdan/observable-store` from version `2.2.15` to `3.0.0`
- Upgraded `bull-board` from version `9.5.0` to `9.8.0`
- Upgraded `papaparse` from version `5.5.3` to `5.7.0`
- Upgraded `zone.js` from version `0.16.2` to `0.16.3`

### Fixed

- Hardened the authentication with _OpenID Connect_ (`OIDC`) (experimental)

### Special Thanks

- @asyncAndChill
- @dtslvr
- @KenTandrian
- @shreyy27

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.69.0

## Ghostfolio 3.69.0 Release Notes

### Changed

- Improved the loading state of the activity count in the portfolio summary
- Migrated the create dialog of the watchlist to a dedicated route
- Changed the holdings endpoint to return active and closed holdings by default and reuse a single snapshot for both types
- Upgraded `countries-and-timezones` from version `3.9.0` to `3.10.0`
- Upgraded `bull-board` from version `9.0.1` to `9.5.0`
- Upgraded `zod` from version `4.4.3` to `4.5.4`

### Fixed

- Resolved an issue when opening an asset profile from the watchlist

### Special Thanks

- @dtslvr
- @slagiewka

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.68.0

## Ghostfolio 3.68.0 Release Notes

### Added

- Added a simplified mode to the holdings table component

### Changed

- Made the details of holdings excluded from analysis accessible via the activities table
- Migrated the asset profile dialogs of the market data management in the admin control panel to dedicated routes

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.67.1

## Ghostfolio 3.67.1 Release Notes

### Added

- Introduced a DTO for the query parameters of the asset profiles endpoint
- Introduced a DTO for the query parameters of the symbol lookup endpoints

### Changed

- Improved the server of the Model Context Protocol (MCP) (experimental)
- Introduced a maximum length for the comment in the API endpoints
- Introduced a maximum length for the search query and the symbol in the API endpoints
- Hardened the validation of the query parameters (`accounts`, `assetClasses`, `dataSource` and `tags`) in the API endpoints with filters
- Upgraded `nestjs` from version `11.1.28` to `11.2.3`
- Upgraded `ngx-skeleton-loader` from version `12.0.0` to `13.0.0`

### Fixed

- Fixed the missing icon of the expiration date picker in the create or update access dialog
- Fixed the data provider information in the holding detail dialog
- Fixed the storage of the market data in the data provider service to only include the newly fetched quotes
- Fixed the immediate expiration of a portfolio snapshot with errors
- Fixed the missing country mapping of _Congo (Dem. Rep. of the)_ and _Congo (Rep. of)_ in the _Financial Modeling Prep_ service

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.66.0

## Ghostfolio 3.66.0 Release Notes

### Changed

- Moved the details of the granted access from the table to the dialog on the access page (experimental)
- Restricted the _Restricted view and manage_ permission of the access to share the portfolio to the Model Context Protocol (MCP) (experimental)
- Migrated the transfer cash balance dialog to a dedicated route
- Improved the language localization for Italian (`it`)
- Upgraded `@rekog/mcp-nest` from version `2.0.0` to `2.0.2`
- Upgraded `prisma` from version `7.9.1` to `7.10.0`

### Fixed

- Fixed the loading state of the accounts table on the accounts page
- Fixed the loading state of the holdings table on the portfolio holdings page

### Special Thanks

- @dtslvr
- @Lyndros
- @Pial-Al-Mamun

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.65.0

## Ghostfolio 3.65.0 Release Notes

### Added

- Added a tool to import activities into the portfolio to the server of the Model Context Protocol (MCP) (experimental)

### Changed

- Extended the access to share the portfolio to support the _Restricted view and manage_ permission (experimental)
- Extended the tool to get the accounts of the portfolio in the server of the Model Context Protocol (MCP) to support the filtering by account (experimental)
- Upgraded `replace-in-file` from version `8.4.0` to `9.0.0`
- Upgraded `stripe` from version `22.3.2` to `22.5.0`
- Upgraded `undici` from version `8.5.0` to `8.10.0`
- Upgraded `uuid` from version `14.0.1` to `14.0.2`

### Fixed

- Fixed the cash positions being included in the by continent, by country and by sector charts on the allocations page and the public page
- Fixed the allocations in percentage exceeding 100% in the restricted view
- Fixed the portfolio calculation for holdings with activities before the first known historical market price by falling back to the unit price of the activity
- Fixed the additional data point at the start of the chart in the holding detail dialog for instances running in a time zone other than UTC
- Fixed the missing country mapping of _Virgin Islands (British)_ in the _Financial Modeling Prep_ service

### Special Thanks

- @dtslvr
- @KenTandrian

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.64.0

## Ghostfolio 3.64.0 Release Notes

### Added

- Added the support for the filters of the assistant to the accounts page
- Added a tool to get the accounts of the portfolio to the server of the Model Context Protocol (MCP) (experimental)
- Extended the `GET api/v1/account` endpoint by the filters `accounts`, `assetClasses` and `tags`

### Changed

- Restricted the support for filtering to the public access to share the portfolio (experimental)
- Improved the language localization for German (`de`)
- Upgraded `twitter-api-v2` from version `1.29.0` to `1.29.1`
- Upgraded `zone.js` from version `0.16.1` to `0.16.2`

### Fixed

- Fixed the redaction of `fee`, `quantity`, `value` and `valueInBaseCurrency` in the latest activities of the public page (experimental)

### Special Thanks

- @dtslvr
- @KenTandrian

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.62.0

## Ghostfolio 3.62.0 Release Notes

### Added

- Added an expiration date to the access to share the portfolio
- Added the date of the last usage to the access to share the portfolio
- Added support for a dedicated _OpenRouter_ engine for the `web_fetch` tool in the `FetchService`

### Changed

- Improved the language localization of the asset classes and asset sub classes in the holdings table of the _Copy AI prompt to clipboard for analysis_ action on the analysis page (experimental)
- Improved the language localization of the asset classes and asset sub classes in the holdings table of the _Copy portfolio data to clipboard for AI prompt_ action on the analysis page (experimental)
- Improved the logging of the `web_fetch` tool in the `FetchService`
- Improved the language localization for German (`de`)

### Fixed

- Fixed the date of the exchange rates for instances running in a time zone other than UTC
- Fixed the date of the chart in the holding detail dialog for instances running in a time zone other than UTC
- Fixed the date of the historical market data gathering endpoint for a specific date for instances running in a time zone other than UTC
- Fixed the validation of the date in the historical market data gathering endpoint for a specific date

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.61.0

## Ghostfolio 3.61.0 Release Notes

### Changed

- Harmonized the icons and labels in the access table to share the portfolio
- Improved the data source column in the historical market data table of the admin control panel by showing the name of the data provider
- Migrated the create and edit access dialogs to dedicated routes
- Improved the validation of activities and asset profiles when combining a custom asset profile symbol with a data source other than `MANUAL`
- Improved the response of the historical market data gathering endpoint for a specific date
- Introduced a timeout for the asset profile and the historical market data gathering jobs
- Reduced the number of attempts of the asset profile and the historical market data gathering jobs
- Improved the historical market data gathering by loading the asset profiles with recent market data in a single database query per run
- Upgraded `bull-board` from version `8.6.0` to `9.0.1`

### Fixed

- Fixed the missing benchmark in the performance chart for calendar year date ranges on the analysis page
- Fixed the country mapping of Macau in the _Financial Modeling Prep_ service
- Fixed the asset profile and historical market data gathering of a symbol getting blocked permanently by a failed job by discarding the failed jobs
- Fixed the asset profile data gathering of a symbol in the admin control panel by removing an existing job before enqueueing a new one
- Fixed the date of the gathered historical market data for instances running in a time zone other than UTC
- Fixed the repeated historical market data gathering for instances running in a time zone other than UTC

### Special Thanks

- @AaryamanVyas
- @dtslvr

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.59.1

## Ghostfolio 3.59.1 Release Notes

### Added

- Added support to remove a received access on the access page
- Extended the holdings table by the activities count in the _Copy AI prompt to clipboard for analysis_ action on the analysis page (experimental)
- Extended the holdings table by the activities count in the _Copy portfolio data to clipboard for AI prompt_ action on the analysis page (experimental)
- Extended the holdings table by the date of first activity in the _Copy AI prompt to clipboard for analysis_ action on the analysis page (experimental)
- Extended the holdings table by the date of first activity in the _Copy portfolio data to clipboard for AI prompt_ action on the analysis page (experimental)
- Added a server of the Model Context Protocol (MCP) with a tool to get the holdings of the portfolio (experimental)
- Added the `type` to the `Access` database schema
- Improved the language localization for German (`de`)

### Fixed

- Fixed an issue in the create or update access dialog where a public access could not be updated (experimental)
- Fixed the performance calculation for dates without historical market data by carrying forward the market price from dates with activities

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.58.0

## Ghostfolio 3.58.0 Release Notes

### Changed

- Improved the type filter of the activities table on the activities page to only list the activity types in use (experimental)
- Improved the permission selector with icons in the create or update access dialog
- Extracted the access level icon to a reusable component
- Disabled the telemetry in the _Storybook_ setup
- Improved the indexes of the order database table
- Upgraded the `Node.js` engine from version `>=22.18.0` to `>=22.22.3` (`package.json`)

### Fixed

- Fixed the benchmark label in the tooltip of the benchmark comparator on the analysis page
- Fixed the _Storybook_ setup by loading the `@angular/localize` polyfill centrally
- Fixed an issue in the activities import where an unused custom asset profile was created if the related activities were not imported
- Fixed the missing close price in the historical market data of the _Yahoo Finance_ service by falling back to the market price of the quote
- Fixed the historical market data gathering by no longer storing the last known market price for the most recent dates without data from the data provider

### Special Thanks

- @dtslvr
- @KenTandrian

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.57.0

## Ghostfolio 3.57.0 Release Notes

### Added

- Added the permission to manage data to the grant access dialog and to the access table to share the portfolio (experimental)

### Changed

- Extended the account selector options to include the platform and currency
- Improved the error handling of the `AuthGuard`
- Improved the language localization for German (`de`)
- Improved the language localization for Japanese (`ja`)
- Upgraded `yahoo-finance2` from version `4.0.0` to `4.0.2`

### Special Thanks

- @dtslvr
- @nyxst4ck

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.56.0

## Ghostfolio 3.56.0 Release Notes

### Changed

- Improved the sorting to be case-insensitive in the account selector component
- Refactored the services to use the `@Service()` decorator of _Angular_
- Removed the deprecated `permissions` attribute of the access in favor of the scopes

### Special Thanks

- @dtslvr
- @KenTandrian
- @RaghavShubham

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.55.0

## Ghostfolio 3.55.0 Release Notes

### Added

- Added the write scopes to the access
- Added support to merge an asset profile into an existing asset profile in the asset profile dialog of the admin control panel (experimental)

### Changed

- Improved the usability of the account selectors in the transfer cash balance dialog
- Improved the performance of the portfolio snapshot calculation by indexing the activities
- Improved the language localization for German (`de`)
- Improved the language localization for Spanish (`es`)
- Updated `angular-developer` skills
- Upgraded `angular` from version `21.2.19` to `22.1.2`
- Upgraded `ngx-device-detector` from version `11.0.0` to `12.0.0`
- Upgraded `ngx-markdown` from version `21.2.0` to `22.0.0`

### Special Thanks

- @dtslvr
- @KenTandrian
- @Lyndros

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.54.0

## Ghostfolio 3.54.0 Release Notes

### Changed

- Improved the style of the toggle component
- Moved the improved symbol lookup results by removing the currency from the name of cryptocurrencies from experimental to general availability
- Extracted the account selector to a reusable component
- Upgraded `ng-extract-i18n-merge` from `3.3.0` to `3.4.0`

### Fixed

- Fixed the missing mapping for Macau in the data enhancer for asset profile data via _Trackinsight_

### Special Thanks

- @dtslvr
- @KenTandrian

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.53.0

## Ghostfolio 3.53.0 Release Notes

### Changed

- Upgraded `angular` from version `21.2.7` to `21.2.19`
- Upgraded `Nx` from version `23.0.2` to `23.1.1`
- Upgraded `storybook` from version `10.1.10` to `10.5.7`

### Fixed

- Fixed the internal server error on a failed social login by redirecting to the login page

### Special Thanks

- @dtslvr
- @KenTandrian

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.52.0

## Ghostfolio 3.52.0 Release Notes

### Added

- Added the business logic and tests for stock splits of an asset profile (experimental)
- Added the scopes to the access
- Added an index for `symbolProfileId` to the order database table

### Changed

- Restricted the creation of tags to unique names in the tags selector component
- Changed the redaction of the monetary values in impersonation mode to be based on the scopes of the access
- Deprecated the `permissions` attribute of the access in favor of the scopes
- Extended the `GET api/v1/access` endpoint by the scopes
- Extended the `GET api/v1/user` endpoint by the scopes
- Improved the performance of deleting activities by loading only the required data

### Fixed

- Fixed the missing currency conversion of the dividends on the analysis page
- Fixed the missing error state in the watchlist
- Fixed the missing loading indicator in the benchmarks of the markets overview
- Fixed the incorrect error log output when deleting activities

### Special Thanks

- @DavidReque
- @dtslvr

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.51.0

## Ghostfolio 3.51.0 Release Notes

### Changed

- Simplified the error log output of the data provider and queue services by omitting the stack trace
- Improved the language localization for German (`de`)

### Fixed

- Fixed the cash balance update related to activities in a custom currency
- Fixed the empty historical market data of the asset profile dialog of the admin control panel for asset profiles without activities
- Fixed the missing mapping for Czech Republic in the country weightings of the _Financial Modeling Prep_ service
- Fixed the missing mapping for Macau in the data enhancer for asset profile data via _Yahoo Finance_
- Fixed the outdated exchange rates of currency pairs which are calculated indirectly via the base currency

### Special Thanks

- @dtslvr
- @vicbentu

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.50.0

## Ghostfolio 3.50.0 Release Notes

### Changed

- Refreshed the cryptocurrencies list
- Upgraded `countries-list` from version `3.4.0` to `3.4.1`

### Fixed

- Fixed the performance of closed positions in the portfolio calculator caused by a rounding remainder in the investment
- Fixed the missing mapping for Turkey in the country weightings of the _Financial Modeling Prep_ service
- Fixed the missing mapping for Czech Republic and Turkey in the data enhancer for asset profile data via _Yahoo Finance_
- Resolved an error when fetching dividends from _Yahoo Finance_ for date ranges without events

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.49.0

## Ghostfolio 3.49.0 Release Notes

### Changed

- Improved the wording of the _X-ray_ page to use a neutral form
- Improved the style of the disabled base currency in the user account settings
- Moved the support to clone an activity in the account detail dialog from experimental to general availability
- Moved the support to clone an activity in the holding detail dialog from experimental to general availability
- Moved the support to edit an activity in the account detail dialog from experimental to general availability
- Moved the support to edit an activity in the holding detail dialog from experimental to general availability
- Removed the deprecated `isDraft` attribute of the activity in favor of the _Draft_ tag
- Improved the language localization for German (`de`)

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.48.1

## Ghostfolio 3.48.1 Release Notes

### Added

- Added the quantity to the accounts tab of the holding detail dialog (experimental)

### Changed

- Improved the performance of the _X-ray_ page by resolving the user only once per request
- Refactored the impersonation mode to resolve the impersonated user once per request in a guard instead of in every endpoint
- Restricted the modification of data in impersonation mode to the data of the authenticated user
- Restricted the update of the user settings in impersonation mode to the settings of the authenticated user

### Fixed

- Fixed the allocation in the accounts tab of the holding detail dialog caused by floating-point rounding
- Fixed the allocation in the accounts tab of the holding detail dialog by excluding the cash balance of the account
- Fixed the account aggregations in impersonation mode to be based on the impersonated user
- Fixed the base currency of the activities in impersonation mode to be based on the impersonated user
- Fixed the base currency of the dividends in impersonation mode to be based on the impersonated user
- Fixed the base currency of the user account settings in impersonation mode to be disabled
- Fixed the benchmark of the performance chart in impersonation mode to be based on the authenticated user
- Fixed the emergency fund of the _X-ray_ page in impersonation mode to be based on the impersonated user
- Fixed the redaction of the emergency fund, projected total amount and savings rate in a restricted view
- Fixed the rules of the _X-ray_ page to be withheld in a restricted view
- Fixed the savings rate of the _FIRE_ calculator in impersonation mode to be presented
- Fixed the user settings in impersonation mode to be based on the impersonated user
- Fixed the validation of the impersonation identifier of an unknown user

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.47.0

## Ghostfolio 3.47.0 Release Notes

### Changed

- Extended the toggle component to support a disabled state
- Extended the toggle component to support icons
- Reused the toggle component on the portfolio holdings page
- Reused the currency selector component in the user account settings

### Fixed

- Fixed the handling of the disabled state in the currency selector and symbol autocomplete components
- Fixed the restoration of the current selection in the currency selector component when leaving the field without picking an option

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.46.0

## Ghostfolio 3.46.0 Release Notes

### Added

- Added the _Draft_ tag, assigned automatically to activities dated in the future

### Changed

- Deprecated the `isDraft` attribute of the activity in favor of the _Draft_ tag
- Changed the activities count of an account to include draft activities
- Extended the _Draft_ tag to activities with a custom asset profile of type `BUY`
- Improved the language localization for German (`de`)
- Upgraded `bull-board` from version `8.1.2` to `8.6.0`

### Fixed

- Fixed the dividend and interest of an account by excluding draft activities
- Resolved an issue with unknown country names in the country weightings of the _Financial Modeling Prep_ service
- Resolved an issue with unknown country names in the data enhancer for asset profile data via _Trackinsight_

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.45.0

## Ghostfolio 3.45.0 Release Notes

### Added

- Added a _Coverage_ rule to the _Emergency Fund_ section on the _X-ray_ page

### Changed

- Aligned the x-axis of the dividend and investment timeline charts on the analysis page
- Improved the check for duplicates in the preview step of the activities import (regardless of the account)
- Improved the check for duplicates in the preview step of the import dividends dialog (regardless of the account)
- Extended the activities import to reuse an existing account of the user by name and currency
- Extended the activities import to resolve an ISIN to the symbol of the data provider
- Improved the style of the placeholder in the entity logo component
- Migrated the create, detail and edit account dialogs to dedicated routes
- Improved the language localization for German (`de`)

### Fixed

- Fixed the check for duplicates in the preview step of the activities import for activities without a comment
- Fixed the holdings mock data in the _Storybook_ story of the portfolio filter form component

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.44.0

## Ghostfolio 3.44.0 Release Notes

### Added

- Added a live preview of the date and number format to the user settings
- Added the country flag to the currency selector
- Added a _Storybook_ story for the currency selector component
- Added the platform logo to the account selectors in the transfer cash balance dialog
- Extended the entity logo component by a `hasPlaceholder` attribute to reserve the space of a missing logo
- Warmed up the portfolio snapshot calculation in the background during the biometric authentication

### Changed

- Improved the usability of the create watchlist item dialog by setting the initial focus to the search field
- Migrated the abstract _Material_ form field from a component to a directive
- Removed the redundant `balance` attribute of the account in favor of the account balances

### Fixed

- Fixed the values of the charts and tables in impersonation mode with an unrestricted access to show absolute values instead of percentages
- Fixed the savings rate of the investment timeline chart and the streaks on the analysis page in impersonation mode to be based on the impersonated user
- Fixed the savings rate of the _FIRE_ calculator in impersonation mode to not be based on the impersonating user

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.42.0

## Ghostfolio 3.42.0 Release Notes

### Changed

- Improved the usability of the portfolio summary by collapsing the _Holdings_ and _Cash_ breakdowns by default
- Extended the support of the _Exclude from Analysis_ tag from accounts to activities
- Optimized the performance of the search in the assistant by reusing the cached portfolio snapshot
- Improved the validation of the import functionality when referencing an asset profile with the data source `MANUAL`
- Improved the validation of the endpoint to add a custom asset profile in the admin control panel

### Fixed

- Fixed the fuzzy search for the holdings in the assistant

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.41.0

## Ghostfolio 3.41.0 Release Notes

### Added

- Added support for the account platforms in the activities import
- Added the database model and endpoints to manage the stock splits of an asset profile (experimental)

### Changed

- Improved the usability of the admin control panel by eliminating the page reload on changing a setting
- Improved the usability of the admin control panel by eliminating the page reload on deleting an asset profile
- Improved the usability of the admin control panel by eliminating the page reload on flushing the cache
- Improved the usability of the admin control panel by eliminating the page reload on gathering historical market data
- Improved the language localization for German (`de`)

### Fixed

- Fixed the loading state in the user detail dialog of the admin control panel’s users section
- Fixed a race condition where the portfolio snapshot computation was completed before its result had been cached, causing a redundant recomputation
- Fixed an endless loop in the portfolio snapshot computation if the computed result could not be read from the cache

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.40.0

## Ghostfolio 3.40.0 Release Notes

### Changed

- Improved the style of the read-only tags in the tags selector component
- Improved the language localization for Chinese (`zh`)
- Upgraded `nestjs` from version `11.1.27` to `11.1.28`

### Fixed

- Fixed the handling of the _Exclude from Analysis_ tag in the activities table
- Fixed the persistence of an empty comment in the create or update account dialog
- Resolved a validation error caused by empty strings in the asset profile details dialog of the admin control panel

### Special Thanks

- @dtslvr
- @KenTandrian

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.39.0

## Ghostfolio 3.39.0 Release Notes

### Changed

- Harmonized the data format of the export functionality
- Removed the deprecated `firstOrderDate` attribute from the `GET api/v2/portfolio/performance` endpoint response
- Removed the deprecated `isExcluded` attribute of the account in favor of the _Exclude from Analysis_ tag including a data migration
- Improved the language localization for German (`de`)
- Upgraded `prisma` from version `7.8.0` to `7.9.1`

### Fixed

- Fixed the scroll behavior of the page content behind an open dialog
- Fixed the export functionality to only include the accounts of the exported activities if a filter is applied

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.38.0

## Ghostfolio 3.38.0 Release Notes

### Added

- Added support for the date range filter in the export functionality
- Added support for the date range filter on the portfolio activities page

### Changed

- Improved the style of the tabs in the account detail dialog on mobile
- Improved the style of the tabs in the holding detail dialog on mobile
- Improved the style of the tabs in the asset profile dialog of the admin control panel on mobile
- Improved the style of the empty state in the _Fear & Greed Index_ component
- Added the activity count to the delete menu item of the activities table
- Added the activity count to the deletion confirmation dialog of the activities table
- Improved the style of the type filter in the activities table component (experimental)
- Improved the search functionality by trimming the query
- Improved the log output in the search functionality of the _Yahoo Finance_ service for unsupported queries
- Improved the performance of the property service by caching the properties in memory
- Improved the validation of the query parameters in the activities endpoints
- Improved the language localization for German (`de`)

### Fixed

- Fixed the calendar year date range in time zones with a negative _UTC_ offset
- Fixed the deletion of activities to respect the activity type filter on the activities page (experimental)
- Fixed the deletion of activities to respect the date range filter on the activities page
- Fixed the static portfolio analysis rule for a portfolio with no holdings: _Asset Class Cluster Risks_ (Equity)
- Fixed the static portfolio analysis rule for a portfolio with no holdings: _Asset Class Cluster Risks_ (Fixed Income)
- Fixed the static portfolio analysis rule for a portfolio with no holdings: _Currency Cluster Risks_ (Investment)
- Fixed the static portfolio analysis rule for a portfolio with no holdings: _Currency Cluster Risks_ (Investment: Base Currency)
- Fixed the static portfolio analysis rule for a portfolio with no holdings: _Economic Market Cluster Risks_ (Developed Markets)
- Fixed the static portfolio analysis rule for a portfolio with no holdings: _Economic Market Cluster Risks_ (Emerging Markets)
- Fixed the static portfolio analysis rule for a portfolio with no holdings: _Regional Market Cluster Risks_ (Asia-Pacific)
- Fixed the static portfolio analysis rule for a portfolio with no holdings: _Regional Market Cluster Risks_ (Emerging Markets)
- Fixed the static portfolio analysis rule for a portfolio with no holdings: _Regional Market Cluster Risks_ (Europe)
- Fixed the static portfolio analysis rule for a portfolio with no holdings: _Regional Market Cluster Risks_ (Japan)
- Fixed the static portfolio analysis rule for a portfolio with no holdings: _Regional Market Cluster Risks_ (North America)

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.37.0

## Ghostfolio 3.37.0 Release Notes

### Added

- Added an empty state to the _Fear & Greed Index_ component
- Added a _Storybook_ story for the _Fear & Greed Index_ component

### Changed

- Moved the tags to the overview tab of the account detail dialog (experimental)
- Moved the tags to the overview tab of the holding detail dialog
- Consolidated the markets pages into a single route where the _Fear & Greed Index_ is controlled by permission
- Refactored the line chart components to share the common chart configuration
- Improved the language localization for Spanish (`es`)
- Improved the language localization for Ukrainian (`uk`)

### Fixed

- Ignored future-dated account balances in the portfolio calculation

### Special Thanks

- @CoderVJain
- @dtslvr
- @santichausis

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.36.0

## Ghostfolio 3.36.0 Release Notes

### Added

- Added an overview tab to the account detail dialog
- Added the tags (read-only) to the account detail dialog (experimental)

### Changed

- Improved the portfolio summary tab on the home page
- Improved the language localization for German (`de`)
- Upgraded `@openrouter/ai-sdk-provider` from version `2.9.1` to `3.0.0`
- Upgraded `ai` from version `6.0.174` to `7.0.37`

### Fixed

- Fixed the time in market of the portfolio summary to be empty if there is no activity
- Fixed an issue with the delete button in the activities filter component
- Fixed the tags in the read-only mode of the tags selector component

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.35.0

## Ghostfolio 3.35.0 Release Notes

### Added

- Added a loading indicator to the access table to share the portfolio

### Changed

- Improved the portfolio summary by presenting the cash and the holdings as a breakdown of the total assets
- Improved the _FIRE_ calculator by including the cash which is not part of the emergency fund
- Improved the performance calculation and the value of the portfolio by excluding cash denominated in the base currency
- Extended the portfolio details endpoint to include the total assets and the total cash in the portfolio summary
- Deprecated `firstOrderDate` in favor of `dateOfFirstActivity` in the `GET api/v2/portfolio/performance` endpoint
- Improved the log output in the get asset profile functionality of the _Financial Modeling Prep_ service for delisted asset profiles
- Refreshed the cryptocurrencies list
- Upgraded `prettier` from version `3.8.4` to `3.9.6`

### Fixed

- Resolved an exception in the user service when getting a non-existent user
- Fixed the missing currency in the get quotes functionality of the _Financial Modeling Prep_ service for cryptocurrencies without an asset profile

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.33.0

## Ghostfolio 3.33.0 Release Notes

### Added

- Added the stack trace logging for `MaxListenersExceededWarning` occurrences

### Changed

- Moved the support to create custom tags from experimental to general availability
- Recomputed the portfolio snapshot calculation in the background on a portfolio change
- Improved the deduplication of the portfolio snapshot calculation jobs by considering the filters
- Refactored the deprecated animation providers (`provideAnimations()` and `provideNoopAnimations()`)
- Improved the language localization for German (`de`)
- Improved the language localization for Polish (`pl`)

### Fixed

- Fixed an issue with the localization in the _FIRE_ page
- Improved the spacing in the testimonial section on the landing page

### Special Thanks

- @cyptrix12
- @dtslvr

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.32.0

## Ghostfolio 3.32.0 Release Notes

### Changed

- Upgraded `chartjs-chart-treemap` from version `3.1.0` to `4.2.0`

### Fixed

- Skipped opening the holding detail dialog for cash positions on the allocations page, the analysis page and the portfolio holdings page
- Resolved an exception in the `GET api/v1/portfolio/holding/:dataSource/:symbol` endpoint for cash positions
- Improved the error handling in the access endpoints (`POST` and `PUT`) to return `400 Bad Request` when granting access to a non-existent user

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.31.0

## Ghostfolio 3.31.0 Release Notes

### Changed

- Removed the deprecated `SymbolProfile` field from the activity interface
- Refactored the language redirect of the root path from the static file serving configuration to a dedicated middleware
- Upgraded `yahoo-finance2` from version `3.15.4` to `4.0.0`

### Fixed

- Fixed the `RangeNotSatisfiableError` for requests with a `Range` header to the root path caused by the empty `index.html` placeholder
- Fixed the unresolved template literal in the page title while the app is loading from the service worker cache

### Special Thanks

- @dtslvr
- @gadicc

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.29.0

## Ghostfolio 3.29.0 Release Notes

### Added

- Added support for the _Fear & Greed Index_ (market mood) via the `GHOSTFOLIO` data provider in self-hosted environments
- Added a _Storybook_ story for the copy-to-clipboard functionality in the value component

### Changed

- Improved the copy-to-clipboard functionality in the value component by providing a visual confirmation
- Improved the language localization for German (`de`)
- Upgraded `stripe` from version `22.2.3` to `22.3.2`

### Fixed

- Fixed an issue with the delete button in the tags selector component

### Special Thanks

- @DavidReque
- @dtslvr
- @kdxgautam
- @KenTandrian
- @roian6

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.28.0

## Ghostfolio 3.28.0 Release Notes

### Changed

- Migrated the clone, create and edit activity dialogs to dedicated routes
- Improved the language localization in the historical market data table of the admin control panel
- Improved the language localization in the tag management of the admin control panel

### Fixed

- Fixed the missing validation of the tags when creating or updating an activity
- Fixed the missing validation of the tags when updating the tags of a holding
- Fixed an issue where the tags of an activity were lost if updating the activity failed
- Fixed an issue where the dividends, the interest and the liabilities of asset profiles without market data have been valued at zero in the portfolio calculation
- Fixed an issue where an error has been reported for asset profiles without market data which do not hold any units
- Fixed an issue with removing a linked account from a buy, sell or dividend activity

### Special Thanks

- @dtslvr
- @KenTandrian

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.27.0

## Ghostfolio 3.27.0 Release Notes

### Changed

- Hardened the validation of the URL in the logo endpoint
- Set the change detection strategy to `OnPush` in the about pages
- Set the change detection strategy to `OnPush` in the accounts page
- Set the change detection strategy to `OnPush` in the demo page
- Set the change detection strategy to `OnPush` in the features page
- Set the change detection strategy to `OnPush` in the Frequently Asked Questions (FAQ) pages
- Set the change detection strategy to `OnPush` in the landing page
- Set the change detection strategy to `OnPush` in the markets page
- Set the change detection strategy to `OnPush` in the _Open Startup_ (`/open`) page
- Set the change detection strategy to `OnPush` in the pricing page
- Set the change detection strategy to `OnPush` in the public page
- Set the change detection strategy to `OnPush` in the registration page
- Set the change detection strategy to `OnPush` in the resources pages

### Fixed

- Fixed an issue where the symbol was not selected when cloning an activity
- Resolved a startup error in data gathering caused by uninitialized data provider mappings
- Improved the error handling in the `HtmlTemplateMiddleware`
- Improved the error handling in the get quotes functionality of the _Financial Modeling Prep_ service

### Special thanks

- @dtslvr
- @KenTandrian

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.26.0

## Ghostfolio 3.26.0 Release Notes

### Added

- Added the markets endpoint for the _Fear & Greed Index_ (market mood) to the `GHOSTFOLIO` data provider

### Changed

- Hardened the validation of the countries in the asset profile endpoints
- Hardened the validation of the holdings in the asset profile endpoints
- Hardened the validation of the scraper configuration in the asset profile endpoint
- Hardened the validation of the sectors in the asset profile endpoints
- Rounded the value of the _Fear & Greed Index_ (market mood) in the twitter bot service
- Set the change detection strategy to `OnPush` in the _X-ray_ page
- Deprecated `SymbolProfile` in favor of `assetProfile` in the activity interface
- Upgraded `countries-list` from version `3.3.0` to `3.4.0`
- Upgraded `Nx` from version `23.0.1` to `23.0.2`

### Special Thanks

- @DavidReque
- @dtslvr
- @KenTandrian

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.25.0

## Ghostfolio 3.25.0 Release Notes

### Changed

- Changed the default value of the `DATA_SOURCE_FEAR_AND_GREED_INDEX_STOCKS` environment variable from `RAPID_API` to `MANUAL`
- Improved the language localization for Dutch (`nl`)
- Upgraded `helmet` from version `7.0.0` to `8.2.0`

### Fixed

- Fixed the layout of the page tabs component by truncating long labels
- Fixed the display of assets without a currency in the search results of the assistant
- Fixed the display of assets without a currency in the symbol autocomplete component

### Todo

- **Breaking Change**: Set the environment variable `DATA_SOURCE_FEAR_AND_GREED_INDEX_STOCKS=RAPID_API` to keep using _Rapid API_ as the data source of the _Fear & Greed Index_ (market mood)

### Special Thanks

- @dtslvr
- @KenTandrian
- @munzzyy
- @RED-ROSE515

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.24.0

## Ghostfolio 3.24.0 Release Notes

### Added

- Exposed the `DATA_SOURCE_FEAR_AND_GREED_INDEX_STOCKS` environment variable to set the data source of the _Fear & Greed Index_ (market mood)
- Exposed the `ENABLE_FEATURE_RATE_LIMITING` environment variable to control rate limiting for authentication and sign-up endpoints
- Exposed the `TRUST_PROXY` environment variable to determine the client IP address when running behind a reverse proxy

### Changed

- Rounded the value of the _Fear & Greed Index_ (market mood)
- Improved the language localization for Korean (`ko`)

### Special Thanks

- @dtslvr
- @KenTandrian
- @moduvoice

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.23.0

## Ghostfolio 3.23.0 Release Notes

### Changed

- Migrated the deprecated `@nx/webpack:webpack` executor to `@nx/webpack/plugin`
- Set the change detection strategy to `OnPush` in the about page
- Set the change detection strategy to `OnPush` in the admin control panel
- Set the change detection strategy to `OnPush` in the blog page components
- Set the change detection strategy to `OnPush` in the Frequently Asked Questions (FAQ) page
- Set the change detection strategy to `OnPush` in the home page
- Set the change detection strategy to `OnPush` in the markets overview
- Set the change detection strategy to `OnPush` in the resources page
- Set the change detection strategy to `OnPush` in the user account page
- Set the change detection strategy to `OnPush` in the _Zen Mode_
- Improved the language localization for Chinese (`zh`)
- Improved the language localization for German (`de`)

### Special Thanks

- @Arjun8242
- @dtslvr
- @KenTandrian
- @qiukui666

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.22.0

## Ghostfolio 3.22.0 Release Notes

### Added

- Added support for a copy-to-clipboard action in the alert dialog component

### Changed

- Improved the user account deletion flow in the user settings of the user account page
- Improved the date formatting of the first activity in the historical market data table of the admin control panel
- Set the change detection strategy to `OnPush` in the activities page
- Set the change detection strategy to `OnPush` in the allocations page
- Set the change detection strategy to `OnPush` in the analysis page
- Set the change detection strategy to `OnPush` in the portfolio holdings page
- Set the change detection strategy to `OnPush` in the activities page
- Set the change detection strategy to `OnPush` in the _FIRE_ page
- Set the change detection strategy to `OnPush` in the users section of the admin control panel
- Hardened the endpoint to update a property of the admin control panel by validating the `key` path parameter
- Renamed the `SymbolProfileOverrides` _Prisma_ data model to `AssetProfileOverrides` while keeping the database table name
- Improved the language localization for Dutch (`nl`)
- Improved the language localization for French (`fr`)
- Improved the language localization for German (`de`)

### Special Thanks

- @Aftab3008
- @archit-goyal
- @Arjun8242
- @DavidReque
- @dtslvr
- @KenTandrian
- @munzzyy
- @SlavaDoroshenko
- @youdie006

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.21.0

## Ghostfolio 3.21.0 Release Notes

### Added

- Added support for tags in the account (experimental)
- Exposed the `PROCESSOR_PORTFOLIO_SNAPSHOT_COMPUTATION_REMOVE_ON_FAIL` environment variable to control the removal of failed jobs in the portfolio snapshot computation queue

### Changed

- Set the change detection strategy to `OnPush` in the alert dialog component
- Set the change detection strategy to `OnPush` in the confirmation dialog component
- Set the change detection strategy to `OnPush` in the prompt dialog component
- Set the change detection strategy to `OnPush` in the overview of the admin control panel
- Set the change detection strategy to `OnPush` in the portfolio page
- Deprecated the `isExcluded` attribute of the account in favor of the _Exclude from Analysis_ tag
- Improved the language localization in the users table of the admin control panel
- Improved the language localization for German (`de`)
- Upgraded `envalid` from version `8.1.1` to `8.2.0`
- Upgraded `stripe` from version `21.0.1` to `22.2.3`

### Fixed

- Fixed an issue with the custom tags of the user in the import functionality
- Fixed the creation of the _Stripe_ checkout session for languages not supported by _Stripe_ (`ca` and `uk`)
- Fixed the error handling in the endpoint to create a _Stripe_ checkout session

### Special Thanks

- @Aftab3008
- @AkashNegi1
- @DavidReque
- @dtslvr
- @ylink-lfs

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.20.0

## Ghostfolio 3.20.0 Release Notes

### Changed

- Refactored the rounding logic in the holding detail dialog
- Refactored the rounding logic in the treemap chart component
- Restricted the modification of activity tags in the impersonation mode
- Hardened the endpoint of the public access for portfolio sharing by restricting it to public accesses
- Improved the parsing of integer query parameters (`skip` and `take`) in the `GET api/v1/admin/user` endpoint
- Improved the parsing of integer query parameters (`skip` and `take`) in the `GET api/v1/asset-profiles` endpoint
- Improved the parsing of the integer query parameter (`includeHistoricalData`) in the `GET api/v1/market-data/markets` endpoint
- Improved the parsing of the integer query parameter (`includeHistoricalData`) in the `GET api/v1/symbol/:dataSource/:symbol` endpoint
- Harmonized the filter parsing using `groupBy` across various services
- Improved the language localization by translating various tooltips across the application
- Improved the language localization for German (`de`)
- Improved the language localization for Ukrainian (`uk`)
- Upgraded `yahoo-finance2` from version `3.14.3` to `3.15.4`

### Fixed

- Resolved an issue in the treemap chart component when the holdings list is empty
- Fixed the handling of cash positions in the portfolio calculations when filtering by holding or tag
- Fixed the handling of cash positions in the portfolio details when filtering
- Fixed the market condition of the benchmarks in the twitter bot service when values round to zero

### Special Thanks

- @Aftab3008
- @Arjun8242
- @dtslvr
- @KenTandrian

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.19.1

## Ghostfolio 3.19.1 Release Notes

### Added

- Added support for routing outgoing requests through a per-domain proxy via the `PROXY_ROUTES` setting in the `FetchService`
- Added `@prisma/config` as a development dependency used by the _Prisma Configuration File_

### Changed

- Harmonized the date picker styling across various components
- Updated the _Privacy Policy_
- Updated the _Terms of Service_
- Improved the parsing of integer query parameters (`skip` and `take`) in the `GET api/v1/activities` endpoint
- Improved the language localization for German (`de`)
- Improved the language localization for Japanese (`ja`)
- Upgraded `@ionic/angular` from version `8.8.5` to `8.8.12`
- Upgraded `nestjs` from version `11.1.21` to `11.1.27`

### Fixed

- Fixed an issue where values incorrectly rounded to negative zero in the value component
- Fixed the colorization of the change from all time high in the benchmark component when values round to zero
- Fixed the market condition of the benchmarks when values round to zero
- Fixed the validation of the data source field of an asset profile with market data
- Fixed a recurring issue where single-value fields were incorrectly validated as arrays in various endpoints

### Special Thanks

- @Aftab3008
- @AkashNegi1
- @dtslvr
- @KenTandrian
- @SeineEloquenz
- @slagiewka

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.19.0

## Ghostfolio 3.19.0 Release Notes

### Added

- Added support for routing outgoing requests through a per-domain proxy via the `PROXY_ROUTES` setting in the `FetchService`
- Added `@prisma/config` as a development dependency used by the _Prisma Configuration File_

### Changed

- Updated the _Privacy Policy_
- Updated the _Terms of Service_
- Improved the parsing of integer query parameters (`skip` and `take`) in the `GET api/v1/activities` endpoint
- Improved the language localization for German (`de`)
- Improved the language localization for Japanese (`ja`)
- Upgraded `@ionic/angular` from version `8.8.5` to `8.8.12`
- Upgraded `nestjs` from version `11.1.21` to `11.1.27`

### Fixed

- Fixed the validation of the data source field of an asset profile with market data
- Fixed a recurring issue where single-value fields were incorrectly validated as arrays in various endpoints

### Special Thanks

- @Aftab3008
- @AkashNegi1
- @dtslvr
- @KenTandrian
- @SeineEloquenz
- @slagiewka

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.18.0

## Ghostfolio 3.18.0 Release Notes

### Added

- Added support for filtering in the public access for portfolio sharing (experimental)
- Set up the language localization for Japanese (`ja`)

### Changed

- Improved the alias display in the access table to share the portfolio
- Improved the language localization for German (`de`)

### Fixed

- Fixed a phantom `UNKNOWN` slice in the portfolio proportion chart component caused by floating-point rounding
- Fixed the base currency for the total value calculation in the public access for portfolio sharing
- Fixed an issue in the public access for portfolio sharing that exposed absolute values of the top holdings of ETFs
- Fixed the time zone handling in the `api` test suite for deterministic execution in `UTC`

### Special Thanks

- @dtslvr
- @gmag11
- @greymoth-jp

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.17.0

## Ghostfolio 3.17.0 Release Notes

### Added

- Added `zod` as a root dependency to resolve peer dependency warnings

### Changed

- Improved the error message styling in the import activities dialog
- Improved the grantee display in the access table to share the portfolio
- Improved the country mapping for data providers
- Upgraded `bull-board` from version `7.2.1` to `8.0.1`
- Upgraded `Nx` from version `22.7.5` to `23.0.1`
- Upgraded `prettier` from version `3.8.3` to `3.8.4`

### Fixed

- Improved the table headers’ alignment in the queue jobs table of the admin control panel

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.16.0

## Ghostfolio 3.16.0 Release Notes

### Added

- Extended the user account settings with a copy-to-clipboard button for the user id
- Added pagination to the platform management of the admin control panel
- Added pagination to the tag management of the admin control panel
- Extended the asset profile details dialog of the admin control panel with a copy-to-clipboard button for the ISIN number
- Extended the asset profile details dialog of the admin control panel with a copy-to-clipboard button for the symbol

### Changed

- Improved the throughput of the market data gathering queue by applying the rate limit per data source
- Decreased the rate limiter duration of the market data gathering queue jobs from 4 to 3 seconds
- Removed the deprecated `SymbolProfile` field from the endpoint `GET api/v1/portfolio/holding/:dataSource/:symbol`
- Upgraded `@simplewebauthn/browser` and `@simplewebauthn/server` from version `13.2.2` to `13.3`

### Fixed

- Fixed an issue with hourly market data updates not refreshing prices for asset profiles with `MANUAL` data source
- Fixed an issue with the log context formatting in the performance logging service

### Special Thanks

- @AkashNegi1
- @dtslvr

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.15.1

## Ghostfolio 3.15.1 Release Notes

### Changed

- Improved the dynamic numerical precision for various values in the account detail dialog on mobile
- Improved the dynamic numerical precision for various values in the holding detail dialog on mobile
- Upgraded `@internationalized/number` from version `3.6.6` to `3.6.7`

### Fixed

- Fixed an issue where symbols with special characters caused API request failures by URL encoding the symbol
- Fixed the disabled state of the delete action in the asset profiles actions menu of the historical market data table in the admin control panel
- Fixed the persistence of an empty `locale` string in the scraper configuration
- Fixed a transaction timeout that prevented gathering historical market data for symbols with a long history
- Fixed an exception in various portfolio endpoints when historical exchange rate data is missing

### Special Thanks

- @dtslvr
- @KenTandrian

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.14.0

## Ghostfolio 3.14.0 Release Notes

### Added

- Exposed the `ENABLE_FEATURE_CRON` environment variable to control scheduled cron job execution
- Exposed the `PROCESSOR_GATHER_STATISTICS_CONCURRENCY` environment variable to control the concurrency of the statistics gathering queue processor

### Changed

- Consolidated the exchange rates to be gathered with hourly market data
- Improved the language localization for German (`de`)
- Upgraded `@openrouter/ai-sdk-provider` from version `2.9.0` to `2.9.1`
- Upgraded `undici` from version `7.24.4` to `8.5.0`

### Fixed

- Fixed an issue in the data provider service where asset profiles and historical data could be missing for symbols that exist in multiple data sources by keying the responses by the asset profile identifier
- Resolved an exception in the benchmarks service when the current market price is unavailable

### Special Thanks

- @dtslvr
- @KenTandrian

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.13.0

## Ghostfolio 3.13.0 Release Notes

### Added

- Added an icon to indicate external links in the page tabs component
- Added the Korean (`ko`) language to the footer
- Added a data gathering frequency (`DAILY` or `HOURLY`) to the asset profile to control the market data gathering interval

### Changed

- Changed the _Fear & Greed Index_ (market mood) in the markets overview to use the stored market data instead of a live quote
- Moved the endpoint to get the asset profiles from `GET api/v1/admin/market-data` to `GET api/v1/asset-profiles`
- Added the selected asset profile count to the delete menu item of the historical market data table in the admin control panel
- Added the selected asset profile count to the deletion confirmation dialog of the historical market data table in the admin control panel
- Improved the sorting to be case-insensitive in the platform management of the admin control panel
- Improved the sorting to be case-insensitive in the tag management of the admin control panel
- Improved the language localization for German (`de`)
- Upgraded `yahoo-finance2` from version `3.14.2` to `3.15.3`

### Fixed

- Fixed an issue with the localization of the country names
- Fixed an issue in the data provider service where quotes could be missing for symbols that exist in multiple data sources by keying the quotes response by the asset profile identifier

### Special Thanks

- @AkashNegi1
- @DavidReque
- @dtslvr
- @KenTandrian
- @Sjohn21

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.12.0

## Ghostfolio 3.12.0 Release Notes

### Changed

- Improved the styling of the checkboxes to consistently use the primary color in their states
- Improved the account name display in the accounts table
- Improved the name display in the activities table
- Improved the last activity display in the users table of the admin control panel
- Improved the registration display in the users table of the admin control panel
- Improved the user id display in the users table of the admin control panel
- Deprecated `SymbolProfile` in favor of `assetProfile` in the endpoint `GET api/v1/portfolio/holding/:dataSource/:symbol`
- Improved the language localization for German (`de`)
- Upgraded `svgmap` from version `2.19.3` to `2.21.0`

### Fixed

- Fixed a chart error on interaction by registering the annotation plugin early
- Fixed an issue on the allocations page where clicking an account in the _By Account_ chart did not open the detail dialog
- Restricted the maximum height of the import activities dialog
- Fixed the dark mode styling of the safe withdrawal rate selector in the _FIRE_ section (experimental)

### Special Thanks

- @dtslvr
- @jhernaezayuso
- @KenTandrian
- @MannXo

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.11.0

## Ghostfolio 3.11.0 Release Notes

### Added

- Added support for a click handler in the page tabs component

### Changed

- Improved the styling of the tabs across various dialogs
- Improved the styling of the page tabs component on desktop
- Enabled the _Bull Dashboard_ tab in the admin control panel (experimental)
- Migrated the settings dialog to customize the rule thresholds of the _X-ray_ page from `ngModel` to form control
- Improved the language localization for Spanish (`es`)
- Upgraded `bull-board` from version `7.1.5` to `7.2.1`
- Upgraded `date-fns` from version `4.1.0` to `4.4.0`

### Fixed

- Improved the loading state when customizing the rule thresholds on the _X-ray_ page

### Special Thanks

- @dtslvr
- @jhernaezayuso

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.10.0

## Ghostfolio 3.10.0 Release Notes

### Changed

- Improved the dynamic numerical precision for various values in the account detail dialog on mobile
- Improved the dynamic numerical precision for various values in the holding detail dialog on mobile
- Improved the account name display in the activities table
- Optimized the endpoint `GET api/v1/portfolio/holding/:dataSource/:symbol` by improving the processing of the historical market data

### Fixed

- Fixed an issue in the import dividends dialog
- Fixed an issue where certain symbols were incorrectly identified as currencies in various data providers
- Fixed the last request date in the users table of the admin control panel

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.9.0

## Ghostfolio 3.9.0 Release Notes

### Added

- Extended the _Public API_ with the endpoint to update the asset profile data (`PATCH api/v1/asset-profiles/:dataSource/:symbol`) (experimental)
- Added support for a dedicated _OpenRouter_ model for the `web_fetch` tool in the `FetchService`

### Changed

- Prefilled the form in the account balance management with the current cash balance
- Disabled the selection of future dates in the account balance management
- Grouped commodities and cryptocurrencies into the unknown bucket of the allocations by continent, country, currency, market and sector charts on the allocations page
- Moved the support for specific calendar year date ranges (`2025`, `2024`, `2023`, etc.) in the assistant from experimental to general availability
- Migrated various components from `NgStyle` to style bindings
- Improved the language localization for Korean (`ko`)

### Fixed

- Grouped activities without an account into the unknown bucket of the allocations by account and platform charts on the allocations page

### Special Thanks

- @battdir
- @DavidReque
- @dtslvr
- @Sjohn21
- @x52-dev

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.8.0

## Ghostfolio 3.8.0 Release Notes

### Added

- Added an automatic refresh every 30 seconds to the users table in the admin control panel

### Changed

- Harmonized the sector names across the data providers
- Localized the country names
- Localized the sector names
- Centralized the asset profile override logic for manual adjustments
- Improved the styling in the user detail dialog of the admin control panel’s users section
- Prevented the deletion of asset profiles that are currently in use
- Ensured market data is correctly removed when an asset profile with no remaining activities is deleted
- Refactored the backend logging to use the instance-based `Logger`
- Improved the language localization for German (`de`)
- Improved the language localization for Ukrainian (`uk`)

### Fixed

- Prevented the floating action button from overlapping the paginator on mobile
- Fixed an issue where the asset profile override (asset class and asset sub class) was not applied to the data enhancers when gathering asset profiles
- Fixed a layout issue in the asset profile dialog of the admin control panel by truncating long titles

### Special Thanks

- @dtslvr
- @KenTandrian
- @Punith1117
- @x52-dev

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.7.0

## Ghostfolio 3.7.0 Release Notes

### Added

- Added support for routing selected requests through the _OpenRouter_ `web_fetch` tool in the `FetchService`

### Changed

- Extended the countries mapping in the data enhancer for asset profile data via _Trackinsight_
- Removed the deprecated attributes (`assetClass`, `assetClassLabel`, `assetSubClass`, `assetSubClassLabel`, `countries`, `currency`, `dataSource`, `holdings`, `name`, `sectors`, `symbol` and `url`) from the holdings of the portfolio details endpoint response
- Upgraded `Nx` from version `22.7.2` to `22.7.5`

### Fixed

- Resolved an issue in the impersonation mode where the values did not match the owner’s currency
- Fixed the environment variable expansion in the `.env` file when debugging via _Visual Studio Code_

### Special Thanks

- @dtslvr
- @KenTandrian

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.6.0

## Ghostfolio 3.6.0 Release Notes

### Added

- Added `HTTP_PROXY`, `HTTPS_PROXY`, and `NO_PROXY` environment variable support to outbound HTTP requests
- Added the `FetchService` to centralize outbound HTTP requests

### Changed

- Extracted the floating action buttons (FAB) to a reusable component
- Upgraded `nestjs` from version `11.1.19` to `11.1.21`
- Upgraded `yahoo-finance2` from version `3.14.0` to `3.14.2`

### Special Thanks

- @DavidReque
- @dtslvr
- @gadicc
- @KenTandrian

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.5.0

## Ghostfolio 3.5.0 Release Notes

### Added

- Configured the `min-release-age` in `.npmrc`

### Changed

- Removed the deprecated attributes (`assetClass`, `countries`, `currency`, `dataSource`, `name`, `sectors`, `symbol` and `url`) from the holdings of the public portfolio endpoint response
- Removed the deprecated `api/v1/order` endpoints
- Upgraded `@keyv/redis` from version `4.4.0` to `5.1.6`

### Fixed

- Fixed a layout regression that caused a double scrollbar on pages without tabs
- Resolved an issue with missing cash positions caused by an incorrect data source

### Special Thanks

- @dtslvr
- @KenTandrian
- @Trillianti

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.4.0

## Ghostfolio 3.4.0 Release Notes

### Added

- Added the icon column to the benchmark component
- Added support for the `DIRECT_URL` environment variable to enable direct database connections

### Changed

- Improved the pagination in the activities table of the account detail dialog
- Improved the pagination in the activities table of the holding detail dialog
- Randomized the placeholder in the assistant
- Filtered out sectors with zero weight for ETF and mutual fund assets in the _Yahoo Finance_ data enhancer
- Enabled the _Bull Dashboard_ in the admin control panel without requiring an environment variable (experimental)
- Improved the verification of the _Stripe_ checkout session when creating a subscription
- Relaxed the URL validation in the asset profile DTOs to accept both `HTTP` and `HTTPS` protocols
- Relaxed the URL validation in the platform DTOs to accept both `HTTP` and `HTTPS` protocols
- Extracted the page tabs to a reusable component
- Improved the language localization for German (`de`)
- Improved the language localization for Spanish (`es`)
- Upgraded `bull-board` from version `7.0.0` to `7.1.5`
- Upgraded `Nx` from version `22.7.1` to `22.7.2`

### Fixed

- Resolved an issue with the cash balance calculation of an account for `SELL` activities to ensure fees are correctly subtracted
- Resolved an exception in the portfolio details endpoint when an asset profile is unmatched

### Special Thanks

- @ccfiel
- @dtslvr
- @jhernaezayuso
- @KenTandrian
- @lil-goat

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.3.0

## Ghostfolio 3.3.0 Release Notes

### Added

- Added `nestjs-best-practices` skills

### Changed

- Deactivated asset profiles automatically on delisting in the _Financial Modeling Prep_ service
- Migrated various components from `NgClass` to class bindings
- Refreshed the cryptocurrencies list
- Improved the language localization for Spanish (`es`)
- Cleaned up the _Webpack Bundle Analyzer_ setup
- Upgraded `@internationalized/number` from version `3.6.5` to `3.6.6`
- Upgraded `@ionic/angular` from version `8.8.1` to `8.8.5`
- Upgraded `@openrouter/ai-sdk-provider` from version `0.7.2` to `2.9.0`
- Upgraded `ai` from version `4.3.16` to `6.0.174`
- Upgraded `bull-board` from version `6.20.3` to `7.0.0`
- Upgraded `countries-and-timezones` from version `3.8.0` to `3.9.0`
- Upgraded `fuse.js` from version `7.1.0` to `7.3.0`
- Upgraded `Nx` from version `22.6.5` to `22.7.1`
- Upgraded `papaparse` from version `5.3.1` to `5.5.3`
- Upgraded `prisma` from version `7.7.0` to `7.8.0`

### Fixed

- Synchronized the native browser elements with the theme to improve the dark mode
- Fixed a visual regression in the bottom navigation bar on mobile

### Special Thanks

- @DavidReque
- @dtslvr
- @jhernaezayuso
- @KenTandrian

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.2.0

## Ghostfolio 3.2.0 Release Notes

### Added

- Added `angular-developer` skills

### Changed

- Harmonized the unit styling in the value component
- Upgraded `stripe` from version `20.4.1` to `21.0.1`

### Fixed

- Resolved a validation error with an empty URL in the asset profile details dialog of the admin control panel
- Resolved an issue where charts and components defaulted to _Roboto_ instead of the preconfigured _Inter_ font family

### Special Thanks

- @dtslvr
- @KenTandrian

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.1.0

## Ghostfolio 3.1.0 Release Notes

### Added

- Added the _EuroAlternative_ logo to the logo carousel on the landing page
- Integrated a theme switcher into _Storybook_ to support toggling between the light and dark mode

### Changed

- Modernized the layout of the overview tab in the admin control panel
- Improved the styling of the paginator across various table components
- Improved the language localization for German (`de`)

### Fixed

- Optimized the spacing of the logo in the header
- Fixed the _Storybook_ setup by resolving missing `@angular/material` styles

### Special Thanks

- @DavidReque
- @dtslvr
- @lechtidu56
- @mvanhorn

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 3.0.1

## Ghostfolio 3.0.1 Release Notes

### Changed

- Moved the copy-to-clipboard button for the ISIN number in the holding detail dialog from experimental to general availability
- Moved the copy-to-clipboard button for the symbol in the holding detail dialog from experimental to general availability
- Improved the styling of buttons and input fields across various components
- Upgraded `prettier` from version `3.8.2` to `3.8.3`

### Fixed

- Fixed the cash label in the holdings table of the portfolio holdings page
- Fixed the cash label in the holdings table of the public page

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# v3.0.0.1 - Startup Crash Fix

### Fixed:

Resolved an issue where the add-on would enter a continuous crash loop upon updating to Ghostfolio 3.0.0.

# 3.0.0

## Ghostfolio 3.0.0 Release Notes

### Added

- Added a blog post: _Announcing Ghostfolio 3.0_

### Changed

- Migrated from _Material Design_ 2 to _Material Design_ 3
- Moved the total amount, change and performance with currency effects on the analysis page from experimental to general availability
- Refreshed the cryptocurrencies list
- Upgraded `countup.js` from version `2.9.0` to `2.10.0`
- Upgraded `jsonpath` from version `1.2.1` to `1.3.0`
- Upgraded `nestjs` from version `11.1.14` to `11.1.19`
- Upgraded `ngx-markdown` from version `21.1.0` to `21.2.0`
- Upgraded `Nx` from version `22.6.4` to `22.6.5`
- Upgraded `prisma` from version `6.19.0` to `7.7.0`

### Todo

- **Breaking Change**: The `sslmode=prefer` parameter in `DATABASE_URL` is no longer supported. Please update your environment variables (see `.env`) to use `sslmode=require` if _SSL_ is enabled or remove the `sslmode` parameter entirely if _SSL_ is not used.

### Special Thanks

- @dtslvr
- @KenTandrian

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 2.255.0

## Ghostfolio 2.255.0 Release Notes

### Changed

- Sorted the activity types alphabetically on the activities page (experimental)
- Sorted the asset classes of the assistant alphabetically
- Sorted the tags of the assistant alphabetically
- Upgraded `angular` from version `21.1.1` to `21.2.7`
- Upgraded `Nx` from version `22.5.3` to `22.6.4`
- Upgraded `prettier` from version `3.8.1` to `3.8.2`
- Upgraded `svgmap` from version `2.19.2` to `2.19.3`
- Upgraded `yahoo-finance2` from version `3.13.2` to `3.14.0`

### Fixed

- Fixed the missing value column of the accounts table component on mobile

### Special Thanks

- @DavidReque
- @dtslvr
- @Horvath-Fabian
- @jacobbjelkekachel
- @KenTandrian

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 2.254.0

## Ghostfolio 2.254.0 Release Notes

### Added

- Added loan as an asset sub class

### Changed

- Extended the asset profile details dialog in the admin control panel to support editing countries for all asset types
- Extended the asset profile details dialog in the admin control panel to support editing sectors for all asset types
- Migrated the data collection for the _Open Startup_ (`/open`) page to the queue design pattern
- Improved the language localization for German (`de`)
- Upgraded `lodash` from version `4.17.23` to `4.18.1`

### Fixed

- Improved the style of the activity type component

### Special Thanks

- @dtslvr
- @Erwin-N
- @KenTandrian
- @omkarg01

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 2.253.0

## Ghostfolio 2.253.0 Release Notes

### Added

- Added support for filtering by activity type on the activities page (experimental)
- Extended the admin control panel by adding a copy-to-clipboard button for the application version

### Changed

- Extended the terms of service for the _Ghostfolio_ SaaS (cloud) to include _Paid Plans_ and _Refund Policy_
- Upgraded `prisma` from version `6.19.0` to `6.19.3`

### Fixed

- Fixed the allocations by account chart on the allocations page in the _Presenter View_
- Fixed the allocations by asset class chart on the allocations page in the _Presenter View_
- Fixed the allocations by currency chart on the allocations page in the _Presenter View_
- Fixed the allocations by ETF provider chart on the allocations page in the _Presenter View_
- Fixed the allocations by platform chart on the allocations page in the _Presenter View_

### Special Thanks

- @Airthee
- @DavidReque
- @dtslvr
- @Erwin-N
- @KenTandrian
- @tmchow

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 2.252.0

## Ghostfolio 2.252.0 Release Notes

### Added

- Added support for a copy-to-clipboard functionality in the value component
- Extended the holding detail dialog by adding a copy-to-clipboard button for the ISIN number (experimental)
- Extended the holding detail dialog by adding a copy-to-clipboard button for the symbol (experimental)
- Extended the user detail dialog of the admin control panel’s users section by adding a copy-to-clipboard button for the user id

### Changed

- Refreshed the cryptocurrencies list
- Improved the language localization for German (`de`)
- Improved the language localization for Spanish (`es`)
- Upgraded `countries-list` from version `3.2.2` to `3.3.0`
- Upgraded `ng-extract-i18n-merge` from `3.2.1` to `3.3.0`
- Upgraded `stripe` from version `20.3.0` to `20.4.1`

### Special Thanks

- @AyushMishraa
- @dtslvr
- @Erwin-N
- @jhernaezayuso
- @KenTandrian

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 2.251.0

## Ghostfolio 2.251.0 Release Notes

### Added

- Added the quantity column to the holdings table of the portfolio holdings page

### Changed

- Hardened the endpoint `DELETE /api/v1/auth-device/:id` by improving the user validation
- Improved the allocations by ETF holding on the allocations page by refining the grouping of the same assets with diverging names (experimental)
- Improved the language localization for Polish (`pl`)
- Upgraded `@trivago/prettier-plugin-sort-imports` from version `5.2.2` to `6.0.2`

### Fixed

- Fixed an issue by adding a missing guard in the public access for portfolio sharing

### Special Thanks

- @BoB5231
- @dtslvr
- @Erwin-N
- @KenTandrian
- @mvanhorn
- @NathanDrake2406
- @omkarg01

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 2.250.0

## Ghostfolio 2.250.0 Release Notes

### Added

- Added support for specific calendar year date ranges (`2025`, `2024`, `2023`, etc.) on the portfolio activities page

### Changed

- Consolidated the sign-out logic within the user service to unify cookie, state and token clearance
- Improved the language localization for Polish (`pl`)
- Upgraded `@ionic/angular` from version `8.7.3` to `8.8.1`
- Upgraded `replace-in-file` from version `8.3.0` to `8.4.0`
- Upgraded `svgmap` from version `2.14.0` to `2.19.2`
- Pinned the _Node.js_ version in the _Build code_ _GitHub Action_ to ensure environment consistency for tests

### Fixed

- Fixed an issue with the detection of the thousand separator for the `de-CH` locale
- Fixed an issue in the _Storybook_ stories of the symbol autocomplete component caused by a circular dependency

### Special Thanks

- @Akd11111
- @AyushMishraa
- @dtslvr
- @Erwin-N
- @gilangjavier
- @JiwaniZakir
- @KenTandrian
- @mvanhorn
- @NathanDrake2406
- @WinnCook

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 2.249.0

## Ghostfolio 2.249.0 Release Notes

### Added

- Integrated _Bull Dashboard_ for a detailed jobs queue view in the admin control panel (experimental)
- Added a debounce to the `PortfolioChangedListener` and `AssetProfileChangedListener` to minimize redundant _Redis_ and database operations

### Changed

- Improved the _Storybook_ stories of the value component
- Improved the language localization for Dutch (`nl`)
- Improved the language localization for German (`de`)
- Upgraded `class-validator` from version `0.14.3` to `0.15.1`

### Fixed

- Fixed false _Redis_ health check failures by using unique keys and increasing the timeout to 5s

### Special Thanks

- @dtslvr
- @Erwin-N

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 2.248.0

## Ghostfolio 2.248.0 Release Notes

### Added

- Added support for column sorting to the data providers management of the admin control panel

### Changed

- Included asset profile data in the endpoint `GET api/v1/portfolio/holdings`
- Included asset profile data in the holdings of the public page
- Reused the value component in the platform management of the admin control panel
- Reused the value component in the tag management of the admin control panel
- Deprecated the `api/v1/order` endpoints in favor of the `api/v1/activities` endpoints
- Upgraded `jsonpath` from version `1.1.1` to `1.2.1`

### Fixed

- Fixed an issue in the _FIRE_ calculator to correctly calculate the projected total amount

### Special Thanks

- @DarkwinngDuck
- @DavidReque
- @dtslvr
- @KenTandrian
- @WinnCook

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 2.247.0

## Ghostfolio 2.247.0 Release Notes

### Changed

- Upgraded `yahoo-finance2` from version `3.13.0` to `3.13.2`

### Special Thanks

- @dtslvr
- @gadicc
- @lmaced0

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 2.246.0

## Ghostfolio 2.246.0 Release Notes

### Changed

- Removed the deprecated `committedFunds` from the summary of the portfolio details endpoint
- Upgraded `Nx` from version `22.4.5` to `22.5.3`

### Fixed

- Fixed an issue where the apply and reset filter buttons remained disabled in the assistant

### Special Thanks

- @DarkwinngDuck
- @dtslvr
- @pswitchy
- @slegarraga

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 2.245.0

## Ghostfolio 2.245.0 Release Notes

### Changed

- Excluded the scraper configuration from the import and export functionality
- Excluded the symbol mapping from the import and export functionality
- Improved the language localization for Dutch (`nl`)
- Improved the language localization for Italian (`it`)
- Improved the language localization for Spanish (`es`)

### Fixed

- Resolved the data source transformation in the errors of the performance endpoint
- Resolved the data source transformation in the export functionality

### Special Thanks

- @arielpons
- @dtslvr
- @Erwin-N
- @ratrarity
- @riccobelli

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 2.244.0

## Ghostfolio 2.244.0 Release Notes

### Changed

- Improved the usability of the asset profile details dialog in the admin control panel for currencies
- Removed the deprecated static portfolio analysis rule: _Fees_ (Fee Ratio)
- Refactored queries in the data provider service to use Prisma’s safe query methods

### Fixed

- Fixed an exception by adding a fallback for missing market price values on the _X-ray_ page

### Special Thanks

- @agarg5
- @dtslvr
- @KenTandrian
- Aidan Crinion

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 2.243.0

## Ghostfolio 2.243.0 Release Notes

### Changed

- Improved the language localization for Chinese (`zh`)
- Upgraded `nestjs` from version `11.1.8` to `11.1.14`

### Fixed

- Fixed an issue when creating activities of type `FEE`, `INTEREST` or `LIABILITY`

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 2.243.0

## Ghostfolio 2.243.0 Release Notes

### Changed

- Improved the language localization for Chinese (`zh`)
- Upgraded `nestjs` from version `11.1.8` to `11.1.14`

### Fixed

- Fixed an issue when creating activities of type `FEE`, `INTEREST` or `LIABILITY`

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 2.242.0

## Ghostfolio 2.242.0 Release Notes

### Changed

- Changed the account field to optional in the create or update activity dialog

### Fixed

- Fixed a validation issue for valuables used in the create and import activity logic
- Fixed the page size for presets in the historical market data table of the admin control panel

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 2.241.0

## Ghostfolio 2.241.0 Release Notes

### Changed

- Improved the usability of the portfolio summary tab on the home page in the _Presenter View_
- Refreshed the cryptocurrencies list
- Improved the language localization for German (`de`)
- Improved the language localization for Spanish (`es`)

### Fixed

- Fixed an issue with `balanceInBaseCurrency` of the accounts in the value redaction interceptor for the impersonation mode
- Fixed an issue with `comment` of the accounts in the value redaction interceptor for the impersonation mode
- Fixed an issue with `dividendInBaseCurrency` of the accounts in the value redaction interceptor for the impersonation mode
- Fixed an issue with `interestInBaseCurrency` of the accounts in the value redaction interceptor for the impersonation mode
- Fixed an issue with `value` of the accounts in the value redaction interceptor for the impersonation mode

### Special Thanks

- @dtslvr
- @KenTandrian
- @slegarraga

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 2.240.0

## Ghostfolio 2.240.0 Release Notes

### Added

- Added a _No Activities_ preset to the historical market data table of the admin control panel
- Added support for custom cryptocurrencies defined in the database
- Added support for the cryptocurrency _Sky_

### Changed

- Harmonized the validation for the create activity endpoint with the existing import activity logic
- Upgraded `marked` from version `17.0.1` to `17.0.2`
- Upgraded `ngx-markdown` from version `21.0.1` to `21.1.0`

### Special Thanks

- @DavidReque
- @dtslvr
- @KenTandrian

---
*This release was automatically generated based on the official Ghostfolio update.*

---

# 2.239.0

## Ghostfolio 2.239.0 Release Notes

### Added

- Added a new static portfolio analysis rule based on the total investment volume: _Fees_ (Fee Ratio)
- Extended the content of the _Self-Hosting_ section on the Frequently Asked Questions (FAQ) page with information on derived currencies

### Changed

- Deprecated the existing static portfolio analysis rule: _Fees_ (Fee Ratio)
- Ignored nested ETFs when fetching top holdings for ETF and mutual fund assets from _Yahoo Finance_
- Improved the scraper configuration with more detailed error messages
- Improved the language localization for German (`de`)
- Upgraded `@simplewebauthn/browser` and `@simplewebauthn/server` from version `13.1.0` to `13.2.2`
- Upgraded `cheerio` from version `1.0.0` to `1.2.0`

### Fixed

- Fixed the investment value by including currency effects in the portfolio summary tab on the home page
- Added the missing `valueInBaseCurrency` to the response of the import activities endpoint

### Special Thanks

- @dtslvr
- @KenTandrian
- @veeceey

---
*This release was automatically generated based on the official Ghostfolio update.*

---

CHANGELOG.md
