# Awesome Badges

[![Awesome](https://awesome.re/badge.svg)](https://github.com/sindresorhus/awesome#readme)

A curated collection of awesome things related to status badges.

_While this list is maintained by members of the Shields core team, it
includes Shields-related and non-Shields-related resources._

New projects must have been publicly available for at least three months
and be in use in at least three independent public repositories.
See the [inclusion guidelines](CONTRIBUTING.md#guidelines-for-inclusion)
before submitting a project.

### Dynamic badge services

- [Shields.io](https://shields.io/) &ndash; Original home of the badges,
  launched in 2014.
- [Badgen.net](https://badgen.net/) &ndash; Fast badge generating service launched
  in 2018.
- [NodeICO](https://nodei.co/) &ndash; Large-format status badges for Node.js
  projects &ndash; which were once very popular!
- [PlayBadges](https://playbadges.pavi2410.me) &ndash; Show off your Play Store™ app's downloads and ratings in your repo
- [AwesomeTime](https://awesometime.vercel.app) &ndash; Zero-dependency SVG
  generator for year-progress bars and date countdowns, with a live-ticking
  seconds digit.
- [badge.fury.io](https://badge.fury.io) &ndash; Service for version badges of packages like PyPI, npm, RubyGems, etc.
- [dependents.info](https://dependents.info) &ndash; Showcase GitHub repository's network dependents with a badge and image.
- [BadgeSize.com](https://badgesize.com) &ndash; Display the size of any file accessible on GitHub, npm, a CDN service, or hosted elsewhere.
- [shieldcn](https://shieldcn.dev) &ndash; Shields.io alternative that
  renders badges as shadcn/ui Button components via Satori.
- [PolicyChecks](https://github.com/reponomics/PolicyChecks) &ndash; Badges for
  GitHub repository settings that public APIs can't see, such as whether
  signed commits, SHA pinning, or pull requests are required on the default
  branch.
- [github-contrib-globe-badge](https://github.com/turbolego/github-contrib-globe-badge) – 3D WebGL globe badge visualizing GitHub contributions by location using cobe, free on GitHub Pages.
- [b59.link view counter](https://b59.link/tools/view-counter) &ndash; Page-view count badge for a website, blog
  post or docs page, fed by a small tag on the site.
- [Devtoolwatch badges](https://index.devtoolwatch.com/badges/) &ndash; Weekly rank badges for the AI
  developer tools Devtoolwatch tracks, showing each tool's place in its category by new GitHub stars
  and npm/PyPI download growth.
- [shell-pet](https://shell-pet.vercel.app) &ndash; Animated hermit crab badge
  that grows with a repo's stars and changes mood with its GitHub activity.
- [LogPulse changelog badge](https://release-ripple-roadmap.lovable.app/tools/changelog-badge) &ndash;
  Badge that checks a public GitHub repo's CHANGELOG.md against Keep a
  Changelog and links to a report with a fix for each issue.
- [disdex Discord badges](https://disdex.io/tools/badge) &ndash; Member count,
  online count and 30-day growth chart badges for public Discord servers.
- [terminal-shields](https://terminal-shields.vercel.app) &ndash; Shields.io-compatible
  badge service that renders badges as terminal prompt lines.
- [x402 check](https://solpulsedata.duckdns.org/badge/report?url=https%3A%2F%2Fsolpulsedata.duckdns.org%2Fv1%2Fprice) &ndash; Live
  pass, warn or fail badge for x402 paid API endpoints.
- [buymeatokens](https://buymeatokens.com) &ndash; Live SVG badge showing how much support a project has received for its AI tool costs.

### Badge tools

- [Badgetizr](https://github.com/aiKrice/homebrew-badgetizr) &ndash; Automatically adds customizable badges to your GitHub and GitLab pull/merge requests.
- [Badgie](https://badgie.me/) &ndash; Scans the contents of your repository and
  adds badges based on what it finds.
- [Badges](https://github.com/bevry/badges) &ndash; Node.js/Deno/Browser npm package for rendering the HTML of various badges
- [Projectz](https://github.com/bevry/projectz) &ndash; Render Badges into your README based on your package.json configuration
- [shields.io Raycast extension](https://www.raycast.com/litomore/badges) &ndash; A more convenient UI for creating shields.io badges
- [shields-badge](https://github.com/galtzo-floss/shields-badge) &ndash; RubyGem for generating shields.io badge URLs and Markdown
- [Badge3D](https://3d.shields.io) &ndash; Turn a Shields.io badge into a model you can print
- [Badge Beadgrid](https://beads.shields.io) &ndash; Turn a Shields.io badge into a bead grid pattern you can craft

### Raster badges

> SVG badges are encouraged because they render better on Retina displays and
> scale up beautifully. However in a few environments, such as Slack and HTML
> email, SVG images won't render, so PNG badges are preferred. Shields offers
> raster badges through its raster server, `raster.shields.io`.

- [svg-to-image-proxy](https://github.com/badges/svg-to-image-proxy) &ndash;
  Rasterizing proxy based on Node and Puppeteer which can be hosted on Vercel.
- [squint](https://github.com/badges/squint/) &ndash; Rasterizing proxy based on
  Rust and [libcairo](https://www.cairographics.org/).

### Static badges

- [For The Badge](https://forthebadge.com/) &ndash; Provides static badges
  using a flat and boxy badge design which has become a classic. (This badge
  format is available as `?style=for-the-badge` on Shields.io.)

### Static badge collections

- [Badges 4 README.md Profile](https://github.com/alexandresanlim/Badges4-README.md-Profile) &ndash; Catalog of Shields.io Badges for readme profiles
- [Project Types](https://project-types.github.io/) &ndash; Static badges for
  four types of open-source project, as classified in Nadia Eghbal's
  _Working in Public_.
- [Simple Badges](https://github.com/developStorm/simple-badges) &ndash; Catalog of Shields.io Badges with Simple Icons
- [Absurd badges](https://github.com/sebmestrallet/absurd-badges) &ndash; Collection of absurd, humorous, static badges
- [Made by Human](https://madebyhuman.iamjarl.com) &ndash; SVG badges for transparency about human-AI collaboration: Made by Human, Co-created with AI, Crafted by Human, and Human in the Loop
- [Markdown Badges](https://markdown-badges.vercel.app) &ndash; Awesome site to copy markdown badges for your readmes and other markdown files

### Dynamic data providers

> Dynamic data providers are third parties who publish data APIs which can be
> used to back one of the dynamic badge services:
>
> - [Shields' Endpoint badge](https://shields.io/badges/endpoint-badge)
> - [Badgen's https badge](https://badgen.net/https)
> - [Badgen's RunKit endpoint badge](https://badgen.net/runkit)

- [Cell Shield](https://cellshield.info) &ndash; a service that allows backing a shields.io badge with a cell from a public Google Spreadsheet.
- [TYPO3 Badges](https://typo3-badges.dev) &ndash; API that provides
  JSON endpoints to render badges of [TYPO3 CMS extensions](https://extensions.typo3.org/)
  via Shields or Badgen.
- [Dynamic Badge Formatter](https://github.com/DenverCoder1/dynamic-badge-formatter) &ndash; Allows users to apply formatters for metrics, versions, dates, and more to dynamic shields.io badges to make them look consistent.

### Badge-rendering software

- [badge-maker](https://github.com/badges/shields/tree/master/badge-maker)
  &ndash; JavaScript; supports plastic, flat, flat-square, for-the-badge, and
  social styles. Powers Shields.io.
- [badgen](https://github.com/badgen/badgen) &ndash; TypeScript; supports classic
  and flat. Powers Badgen.
- [gradient-badge](https://github.com/bokub/gradient-badge) &ndash; JavaScript;
  generates gradient badges in classic and flat.
- [poser](https://github.com/badges/poser) &ndash; PHP.
- [pybadges](https://github.com/google/pybadges) &ndash; Python.
- [browser-support-badge](https://github.com/hustcc/browser-support-badge) &ndash;
  JavaScript; generates browser version compatibility badges.
- [badge4j](https://github.com/silentsoft/badge4j) &ndash; Java.
- [luabadges](https://github.com/smit4k/luabadges) &ndash; Lua.

### Icons

- [Simple Icons](https://simpleicons.org/) &ndash; Home of the bulk of the
  icons used by both Shields and Badgen.
- [Custom Icon Badges](https://github.com/DenverCoder1/custom-icon-badges) &ndash; Allows users to more easily use Octicons and their own icons and logos on shields.io badges.
- [Simple Badges](https://badges.pages.dev/) &ndash; Website for finding and previewing Simple Icons on shields.io badges.

### Academic articles

- [Badges on npm packages](https://cmustrudel.github.io/projects/badges/)
  &ndash; Data-driven assessment based on signaling theory applied to how
  badges are used in npm.
  [Published in ICSE 2018](https://cmustrudel.github.io/papers/icse18badges.pdf).
- [On the Usage of Badges in Open Source Packages on GitHub](https://ceur-ws.org/Vol-2605/9.pdf)
  &ndash; Data-driven study of how status badges are used in Cargo and Packagist
  projects.

### Historical articles

- [An Open Source Rage Diamond](https://olivierlacan.com/posts/an-open-source-rage-diamond/)
  _(Jun. 5, 2014)_ &ndash; An article about the motivation for the Shields
  project by one of its creators.
- [Shields badge specification](https://github.com/badges/shields/blob/master/spec/SPECIFICATION.md)
  &ndash; Visual design specification for Shields.
- [1.6B Requests a Month on $18K Ever Raised: Inside GitHub's Badge Duo](https://x.com/opendeernet/status/2135547331785498652)
  _(Dec. 23, 2026)_ &ndash; OpenDeer traces how Shields.io and Simple Icons
  came to power README badges across GitHub and how volunteers keep both
  projects running.

### Talks

- [Shields.io by Nicco Kunzmann](https://www.youtube.com/watch?v=abBdk8bSPKU) &ndash;
  A talk given by Nicco Kunzmann for I Love Free Software Day in Berlin,
  Feb. 14, 2019.
- [Cool badges for your project by Marcin Mielnicki](https://raw.githubusercontent.com/hacktoberfest-poznan/presentations/master/2018/Cool-badges-for-your-project.pdf)
  ([photos](https://www.facebook.com/media/set/?vanity=hacktoberfest&set=a.258422348195183))
  &ndash; A talk given by Shields core team member Marcin Mielnicki for
  Hacktoberfest Poznań 2018.

### Hosting your own badge service

- [Shields self-hosting](https://github.com/badges/shields/blob/master/doc/self-hosting.md)
  &ndash; Host your own copy of Shields to Heroku, Vercel, using Docker, or on a Node server.
- [Badgen self-hosting](https://github.com/badgen/badgen.net/#environments) &ndash;
  Host your own copy of Badgen on Vercel.
- [ChostPulse](https://github.com/newlandpe/chost-pulse-worker) &ndash;
  Self-hosted Cloudflare Worker to generate real-time status badges for game servers.

### Achievement badges

- [Parchment Award Digital Badges](https://community.instructure.com/en/instructure/categories/parchment-digital-badges) &ndash; A service for creating verifiable
  achievement badges, based on the Open Badges specification.
