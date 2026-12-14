# blocklists

Curated DNS blocklist for Technitium DNS Server.

## Install

Add this URL under **Settings → Blocking → Block List URLs**, retaining any other lists you want to use:

https://raw.githubusercontent.com/arthurianresolve/blocklists/main/blocklist.txt

Save and update the block lists using the console controls. This repository change does not install the list on any DNS server.

## Scope and evidence

Reviewed on 25 October 2026 using the signed-in consoles at dns1.macarthur.systems and dns3.macarthur.systems.

- The secondary console's **Last Week / Cluster / Top 1000 Blocked Domains** view returned 676 domains. These are shared cluster statistics, not two independent datasets.
- Reviewed the latest 500 blocked query-log records on each server. These samples showed the same 47 distinct queried domains at review time. They are samples, not an export of all retained logs.
- The list selects 192 observed names associated with advertising, analytics, attribution, or diagnostic reporting. This classification is a curation judgement, not proof that a domain is malicious or unnecessary.
- Normalisation, exact deduplication and removal of seven child entries already covered by observed parent entries produce **185 initial rules**. No unobserved parent domains were introduced.

The list intentionally excludes uncertain domains, general website hosts, shared cloud/CDN infrastructure, authentication, connectivity checks, endpoint-security services, anti-fraud services and consent-management infrastructure. Examples excluded from the observed statistics include api-sdk.datadome.co, ip-info.ff.avast.com, cdn.cookielaw.org, footprintdns.com hosts, and ordinary archive.org/idw.de/photoprintit.com website endpoints. Their appearance in an existing block statistic is not sufficient evidence to include them here. de.nextlgsdp.com was also excluded pending purpose and service-impact verification despite its high count.

## Full-file review, 25 October 2026

Read both complete uploaded daily logs for 24 October, including TSIG-signed query records. Both begin with logging started at 00:00:07 Local and end with logging stopped at 00:00:01 Local on 25 October; neither contains the viewer truncation marker. This covers the two supplied files, not every retained daily file on either server.

| Uploaded file | Query records | Distinct normalised query names |
| --- | ---: | ---: |
| 2026-10-24 (1).log | 40,205 | 386 |
| 2026-10-24 (2).log | 108,925 | 2,075 |
| Combined | 149,130 | 2,076 |

Counts are log records, not distinct end-user actions; overlap across servers and client retries are not deduplicated. File-to-server identity is not assumed from filenames. All QNAME occurrences were accounted for, including TSIG records. Non-query operational lines were read but are not included in query counts. Normalised query-name counts include malformed, wildcard and local names; those are not automatically block candidates.

Eight additions bring the list to **193 rules**:

| Domain | Selection rationale |
| --- | --- |
| acdn.adnxs.com | Advertising scripts and Universal Pixel |
| enhdjn-cdn-settings.appsflyersdk.com | AppsFlyer SDK configuration hostname |
| nqwfg9-cdn-settings.appsflyersdk.com | AppsFlyer SDK configuration hostname |
| reqhfg-cdn-settings.appsflyersdk.com | AppsFlyer SDK configuration hostname |
| api.mixpanel.com | Analytics ingestion |
| api2.amplitude.com | Analytics event ingestion |
| bam.nr-data.net | Browser monitoring collector |
| sessions.bugsnag.com | Diagnostic session reporting |

Selection is a curation judgement. Exact-host purpose for the three AppsFlyer configuration names is inferred from the SDK naming pattern and vendor domain documentation. DNS logs do not reveal URL paths, transmitted payloads, user consent or whether an application tolerates blocking. The monitoring additions can remove diagnostic visibility. No claim of maliciousness or proven lack of service impact is made.

Primary references:
- [Microsoft Universal Pixel](https://learn.microsoft.com/en-us/xandr/monetize/set-up-consent-mode-in-universal-pixel)
- [AppsFlyer SDK endpoint documentation](https://dev.appsflyer.com/hc/docs/troubleshooting-android)
- [AppsFlyer SDK configuration request discussion](https://github.com/AppsFlyerSDK/appsflyer-android-sdk/issues/62)
- [Mixpanel tracking proxy](https://github.com/mixpanel/tracking-proxy)
- [Amplitude event ingestion](https://www.amplitude.com/docs/apis/analytics/http-v2)
- [New Relic browser collector](https://docs.newrelic.com/docs/browser/new-relic-browser/performance-quality/security-browser-monitoring/)
- [BugSnag diagnostic endpoints](https://docs.bugsnag.com/on-premise/notifiers-configuration/)

Retained the original exclusions. In particular, high request counts and NXDOMAIN responses alone did not justify adding de.nextlgsdp.com or Microsoft security endpoints. Datadog NTP pool names are time services, not analytics collectors, and were excluded. No broad vendor-parent rules were added.

Validated all 193 rules for DNS label syntax/length, lowercase spelling, sorted order, uniqueness and absence of parent/child redundancy; confirmed all eight additions occur in the uploaded logs. Existing rules remain supported by the earlier weekly statistics even if absent on this particular day. No runtime deployment, application regression test or performance benchmark was performed.

## Current-console review, 16 November 2026

The initial current-console update contained **212 rules**, sorted alphabetically by base domain and then full hostname. This review adds 19 exact observed hostnames to the previous 193 rules.

Evidence collected from each console with **Last Day** selected and its own node selected:

| View | dns1 primary | dns3 secondary |
| --- | ---: | ---: |
| Top 1000 Blocked Domains: returned domains | 289 | 290 |
| Top 1000 Domains: returned domains | 910 | 542 |
| Recent Query Logs: returned records | 140 | 122 |

The combined blocked-domain views contain 290 distinct names. Per-node observations overlap; they are not independent user actions. The recent query-log results span approximately 09:55–10:16 Local on 16 November. They cover only the records available at the time, not a complete day. Today's text-log views were also inspected: dns1 displayed a truncated prefix through approximately 02:06 Local and dns3 through approximately 02:59 Local. The UI caps each text view at 2 MB. No complete export of the current daily files was available for this review. The current views must not be described as a full-log audit.

| Added hosts | Curation rationale |
| --- | --- |
| bid.g.doubleclick.net; cm.g.doubleclick.net | Existing advertising-domain category |
| cm.adform.net | Existing advertising-domain category |
| dsum-sec.casalemedia.com | Existing advertising-domain category |
| ft74xq.cdn-settings.appsflyersdk.com; ft74xq.inapps.appsflyersdk.com | Existing attribution SDK category |
| image8.pubmatic.com; simage2.pubmatic.com | Existing advertising-domain category |
| mboxedge37.tt.omtrdc.net; rewedigital.sc.omtrdc.net | Existing analytics-domain category |
| ms4.applovin.com | Existing advertising SDK category |
| pixel.rubiconproject.com; token.rubiconproject.com | Existing advertising-domain category |
| ssp-sync.criteo.com | Existing advertising-domain category |
| sync.inmobi.com | Existing advertising SDK category |
| sync.taboola.com | Existing advertising-domain category |
| j.clarity.ms | Clarity endpoint, documented single-letter host pattern |
| cdn-settings.segment.com | Segment analytics SDK configuration |
| in.appcenter.ms | App Center log ingestion |

All additions appear in the collected current per-node statistics. Curation suitability is a judgement, not a maliciousness verdict or proof that blocking has no application impact. Host-specific purpose for names in existing vendor categories is inferred from the domain and endpoint naming, except where supported directly by vendor documentation. No new broad parent-domain rules were introduced. Kept existing exclusions for security, authentication, connectivity, consent-management, general service endpoints and uncertain names. High volume, NXDOMAIN or existing upstream blocking alone does not qualify a name for inclusion.

Additional primary references:
- [Clarity endpoint patterns](https://learn.microsoft.com/en-us/clarity/setup-and-installation/clarity-csp)
- [Segment SDK endpoint change](https://github.com/segmentio/analytics-android/blob/master/CHANGELOG.md)
- [App Center ingestion implementation](https://github.com/microsoft/appcenter-sdk-apple/blob/develop/AppCenter/AppCenter/Internals/Ingestion/MSACAppCenterIngestion.m)
- [App Center ingestion-host discussion](https://github.com/microsoft/appcenter-sdk-apple/issues/2518)

Validated 212 rules for syntax, lowercase spelling, uniqueness, base-domain ordering and absence of parent/child redundancy. Confirmed all 19 additions occur in the collected current statistics. No live installation, application regression test or performance benchmark was performed.

### Viewer cap for future reviews

Upstream's [logs.js](https://github.com/TechnitiumSoftware/DnsServer/blob/master/DnsServerCore/www/js/logs.js) hard-codes `limit=2` for the log viewer. [WebServiceLogsApi.cs](https://github.com/TechnitiumSoftware/DnsServer/blob/master/DnsServerCore/WebServiceLogsApi.cs) interprets the limit in units of 1024 × 1024 bytes; the Download action omits the viewer limit. Raising the viewer cap is a web-console source change, not a blocklist change.

Applied a 64 MB viewer cap on 16 November 2026 to CT100 and CT103 in `/opt/technitium/dns/www/js/logs.js`, changing only the viewer request from `limit=2` to `limit=64`. Original files were backed up under `/var/backups/technitium/` in each container. Both public consoles were verified to serve the updated script; after reloading, today's log views displayed 5,256,370 and 5,111,892 characters respectively without the truncation marker. Both Technitium services remained active; no service restart was performed.

The 64 MB choice is based on displayed retained-file sizes, not a measured browser-performance recommendation. Technitium upgrades may overwrite this local web-console change. Full downloads remain preferable for reproducible complete-file analysis. This changes the viewer limit, not log retention, and does not create a recurring optimisation task.

## Expanded-view follow-up, 16 November 2026

That update brought the list to **213 rules** after adding `nym2-ib.adnxs.com`.

With the viewer cap raised, reviewed the complete currently displayed daily logs from midnight through approximately 10:25 Local on 16 November: 30,410 QNAME records and 845 distinct normalised names on dns1, and 29,681 records and 677 distinct names on dns3. Combined: 60,091 records and 1,057 distinct names, without deduplicating records across servers. Neither displayed daily log contained the truncation marker. These are complete views of the files at capture time, not the rest of the unfinished day or every retained daily file.

`nym2-ib.adnxs.com` appeared in dns3's log at 07:56:28 Local. It was also present in the earlier domain statistics, so this corrects a curation omission rather than a hostname discoverable only after increasing the cap. Its advertising role is inferred from the existing `adnxs.com` category and Microsoft's documented `{DATACENTER}-ib.adnxs.com` endpoint pattern: [Xandr integration FAQ](https://learn.microsoft.com/en-us/xandr/supply-partners/faq-integration-process). Blocking suitability remains a curation judgement; no application regression test was performed.

Validated the single-rule addition, unchanged existing entries, 213 unique rules, base-domain ordering, and absence of parent/child redundancy. No broader vendor-parent rule was added.

## LG webOS privacy additions, 22 November 2026

The list reached **216 rules** after adding three exact LG webOS hostnames. Community research associates `de.ad.lgsmartad.com` with advertising, `prov-lg.alphonso.tv` with viewing recognition setup, and `eic.cdpbeacon.lgtvcommon.com` with a regional tracking beacon. [webOS 22 blocklist notes](https://github.com/TheBlockList/Blocklist/blob/master/LG-SmartTV) · [ACR provisioning research](https://github.com/rorygallagher2024/glasshouse/blob/main/docs/ACR.md) · [LG DNS capture methodology](https://github.com/furkan-bayrak/lg-tv-blocklist/blob/main/docs/methodology.md)

These additions came from an endpoint review. Device-level compatibility is unverified. Check streaming, the LG app store and firmware updates on the TV after enabling the rules.

## DNS log review, 28 November 2026

Added 13 observed hostnames, bringing the list from 216 to **229 rules**. The review covered the closed 27 November log and the available 28 November log through approximately 02:29 server local time on each node.

| Query records | dns1 | dns3 |
| --- | ---: | ---: |
| 27 November | 81,114 | 28,474 |
| 28 November, partial | 11,531 | 1,311 |

The counts include retries and overlap between nodes. The rules below use the exact names found in the logs.

| Observed hostnames | Basis for selection |
| --- | --- |
| `ads.adthrive.com`, `ads.revjet.com` | Raptive ad loader and RevJet click tracking. [Raptive installation guide](https://help.raptive.com/hc/en-us/articles/44700192266651-Self-Install-Overview-Non-WordPress-sites) · [Google certified click trackers](https://support.google.com/google-ads/answer/13707634?hl=en) |
| `api.eu.amplitude.com`, `api.segment.io`, `pixel.wp.com` | Analytics event ingestion and WordPress.com site statistics. [Amplitude HTTP API](https://amplitude.com/docs/apis/analytics/http-v2) · [Segment Tracking API](https://www.twilio.com/docs/segment/connections/sources/catalog/libraries/server/http-api) · [WordPress.com staff explanation](https://wordpress.com/forums/topic/pixel-wp-com/) |
| `e.clarity.ms`, `p.clarity.ms` | Both match Microsoft's documented single-letter Clarity endpoint pattern. [Clarity endpoint policy](https://learn.microsoft.com/en-us/clarity/setup-and-installation/clarity-csp) |
| `9323659.fls.doubleclick.net`, `zne2-ib.adnxs-simple.com` | The first matches Google's Floodlight tag format. Microsoft documents the second host's base domain for cookie-free advertising placements. [Floodlight tags](https://support.google.com/campaignmanager/answer/2823450?hl=en) · [Xandr placement tags](https://learn.microsoft.com/en-us/xandr/monetize/export-placement-tags) |
| `enhdjn.cdn-settings.appsflyersdk.com`, `fmrqkz-cdn-settings.appsflyersdk.com`, `nqwfg9-inapps.appsflyersdk.com`, `pi6zts-launches.appsflyersdk.com` | [Inference] These names match the AppsFlyer SDK configuration, in-app event and launch patterns already curated in this list. DNS logs establish the hostname lookup only. [AppsFlyer SDK troubleshooting](https://dev.appsflyer.com/hc/docs/troubleshooting-android-7) |

## DNS log review, 14 December 2026

Added **23 observed hostnames** for a total of **252 rules**. The two nodes recorded 178,267 queries across the closed logs for 11–13 December and the partial logs through approximately 11:19 local time on 14 December. This count includes retries and overlap between nodes.

| Observed hosts | Selection evidence |
| --- | --- |
| `lgelectronics.122.2o7.net`, `logs1412.xiti.com` | [Adobe SiteCatalyst collection pattern](https://blog.adobe.com/en/publish/2009/07/22/measuring-mobile-user-actions-in-sitecatalyst) and [XiTi analytics pixel](https://whogetsmydata.com/website/hachette-vins.com) |
| `ad.360yield.com`, `hb.adscale.de`, `insight.adsrvr.org` | [Improve Digital bidding adapter](https://github.com/prebid/Prebid.js/blob/master/modules/improvedigitalBidAdapter.js), [Adscale bidding traffic](https://whogetsmydata.com/scan/156939) and [The Trade Desk universal pixel](https://open.thetradedesk.com/provider/docsApp/GuidesProvider/data/doc/TrackingTagsUniversalPixel) |
| `fmrqkz-launches.appsflyersdk.com`, `pi6zts-cdn-settings.appsflyersdk.com` | [Inference] The prefixes and labels match previously reviewed [AppsFlyer SDK](https://dev.appsflyer.com/hc/docs/troubleshooting-android) launch and configuration patterns. |
| `g.clarity.ms`, `js-eu1.hs-analytics.net` | [Microsoft Clarity endpoint pattern](https://learn.microsoft.com/en-us/clarity/setup-and-installation/clarity-csp) and [HubSpot analytics scripts](https://knowledge.hubspot.com/domains-and-urls/ssl-and-domain-security-in-hubspot) |
| `de.info.lgsmartad.com`, `eic.ads.lgtvcommon.com` | [Inference] Community projects associate these names with webOS advertising. Device compatibility is unverified. [CleanYourTV](https://lasharor.github.io/cleanyourtv-WebOS/debloat/) · [LG TV list](https://github.com/furkan-bayrak/lg-tv-blocklist/blob/main/lists/safe-domains.txt) |
| `bam.eu01.nr-data.net` | [New Relic browser monitoring](https://docs.newrelic.com/docs/browser/new-relic-browser/getting-started/compatibility-requirements-browser-monitoring/) |
| `o137163.ingest.sentry.io`, `o167200.ingest.sentry.io`, `o23229.ingest.sentry.io`, `o33249.ingest.sentry.io`, `o33249.ingest.us.sentry.io`, `o49196.ingest.us.sentry.io`, `o74102.ingest.sentry.io` | These hosts match [Sentry ingestion endpoints](https://sentry.io/changelog/ingestion-ip-addresses-are-changing/). Blocking them can reduce diagnostic reporting. |
| `ads.smartstream.tv`, `ads.stickyadstv.com`, `at.teads.tv`, `sync.teads.tv` | Independent browser captures show [video ad requests](https://whogetsmydata.com/website/phonostar.de), [user matching](https://whogetsmydata.com/scan/127643), [Teads analytics](https://whogetsmydata.com/scan/137747) and [synchronisation pixels](https://whogetsmydata.com/scan/129349). |

## Technitium format and optimisation

blocklist.txt uses ASCII lowercase domain names, one per line, LF line endings and hash comments. No IP-address prefixes, regular expressions or browser-specific filter options are required.

Technitium's native block-list parser accepts this format. Its lookup checks the requested domain and its parent domains, so an entry also covers descendants. Child rules are removed only when the parent is itself an observed, selected entry.

Implementation reference:
https://github.com/TechnitiumSoftware/DnsServer/blob/master/DnsServerCore/Dns/ZoneManagers/BlockListZoneManager.cs

Optimisation here means a small, deduplicated, non-redundant observed-domain list. No RAM, latency, throughput or DNS-query reduction has been measured. DNS blocking may cause client retries.

## Limitations and maintenance

This list combines observed traffic with reviewed endpoints. It overlaps existing subscriptions, so adding it alongside those lists may add little effective coverage.

Some analytics and diagnostic endpoints support optional application features. Ad links, attribution, embedded widgets, reporting or crash diagnostics may stop working. No application regression test or live installation was performed.

Local Allowed entries take precedence in Technitium and remain under the administrator's control. This list does not remove false positives in other subscriptions. Review affected applications and query logs after installation, and use narrowly scoped local exceptions where needed.

Reassess against newer traffic periodically. Do not automatically classify high-frequency, NXDOMAIN or already-blocked names as unwanted. Raw logs, client addresses, timestamps, query answers and per-domain hit counts are not published here.

## Validation

Before publication: checked all 185 initial rules for valid DNS label syntax and length, lowercase spelling, sorted order, uniqueness, and absence of parent/child redundancy. Confirmed every rule occurs in the reviewed weekly blocked-domain statistics. Parser compatibility was checked against upstream source; no runtime import test was performed.
