##  Purpose and scope
an enterprise grade Typescriptt+Playwright end-to-end test automation frameork for cocounsel drafting product family. It's notable that it validates the same product across 3 surfaces

surface      |  Runtime context | Automation tech| 
web          | Standard browser (chrome/Edge,firefox,safari)| Playwright(Page)
Word Online  | React app embedded in office <iframe>| Playwright(Framelocator)
Desktop      | React app inside word webview 2 addin pane+native windows UI | Webdriver IO+Appium native and playwright over cdp webview

a single abstraction (currentPAgeframe) lets the same page object drive all three contexts -- this is the frameorks defining architectural idea.


## Technology stack
Test runner : @playwright/test v1.57
Language : Typescript
testdata generation : faker.js
Localization:i18next
Reporting: report portal
Accessibility:@axe-core/watcher
Secreats: Azure Key Vault
Linting: ESLint9
cI/Cd : github runners

Key challenges

## High-level-architecture
Layered design 
