# OSINT Case Study: LaGuardia Airport Ground Stop

**Author:** Fatima Lira  
**Case ID:** OSINT-001  
**Incident Date:** December 24, 2026  
**Location:** LaGuardia Airport, Queens, NY  
**Focus:** OSINT, Security Intelligence & Operational Risk

## Overview

On Christmas Eve 2026, severe weather disrupted flight operations across LaGuardia, JFK and Newark airports. The FAA issued a Ground Delay Program followed by a ground stop at LaGuardia due to strong winds.

I was working at LaGuardia that day and witnessed the disruption caused by the ground stop firsthand. I wanted to investigate what happened and how publicly available information could help security teams monitor similar incidents.

### Key Findings

- Peak wind reached 52 knots (approximately 60 mph).
- Visibility dropped to 1.25 miles.
- The ground stop was scheduled from 7:52 AM to noon after an extension.
- Secondary sources suggest it ended around 11:47–11:48 AM, approximately 12–13 minutes ahead of schedule.
- Approximately 180 cancellations and over 230 delays were reported at LGA by 2 PM.

![Incident overview](visuals/incident-overview.svg)

## 1. Research & Evidence Collection

I reviewed FAA advisories, historical METAR observations, aviation publications and flight-tracking statistics. I also collected eight supporting screenshots and compared reports to identify inconsistencies.

Official records were prioritized over secondary reporting. All timestamps were standardized to Eastern Standard Time (EST).

## 2. Incident Timeline

| Time (EST) | Development |
|---|---|
| 6:19 AM | Contrail reported a gust of 52 mph (about 45 kt, converted). |
| 7:19 AM | Contrail reported a gust of 53 mph (about 46 kt, converted). |
| 7:32 AM | FAA Advisory 045 issued a Ground Delay Program due to wind. |
| 7:52 AM | Initial LGA ground stop reportedly began. |
| 9:15 AM | Original scheduled ground stop expiration. |
| 9:58 AM | Wind gust of 49 kt (56 mph) recorded. |
| 10:17 AM | Peak wind of 52 kt (60 mph) recorded. |
| 10:25 AM | Contrail reported an extension of the ground stop until noon. |
| 10:44 AM | Visibility dropped to 1.25 miles. |
| 11:47 AM | Contrail reported that the ground stop had been lifted. |
| 11:48 AM | Cockpit Radar reported ground stop termination. |
| 12:00 PM | Revised scheduled ground stop expiration. |
| 12:51 PM | Contrail reported that all active LGA FAA restrictions had cleared. |
| 2:00 PM | 180 cancellations and over 230 delays reported at LGA. |

Using the reported 7:52 AM start, the estimated duration was 3 hours and 55–56 minutes, compared with the scheduled 4 hours and 8 minutes. The official termination time remains unconfirmed.

![Scheduled versus estimated ground stop duration](visuals/ground-stop-duration.svg)

## 3. Intelligence Findings Log

| ID | Finding | Source | Time (EST) | Confidence |
|---|---|---|---|---|
| F01 | Ground Delay Program issued due to wind | FAA 045 | 7:32 AM | High |
| F02 | Average assigned delay of 34 minutes; maximum of 98 minutes | FAA 045 | 7:32 AM | High |
| F03 | Initial programmed arrival rate of 22 aircraft per hour | FAA 045 | 7:32 AM | High |
| F04 | Initial ground stop scheduled from 7:52–9:15 AM | AllSafe FAA 047 mirror / Contrail | 7:52 AM | Medium–High |
| F05 | Estimated average ground stop delay of 62 minutes | AllSafe FAA 047 mirror | Initial advisory | Medium–High |
| F06 | Reported gusts of 52 and 53 mph (about 45 and 46 kt, converted) | Contrail | 6:19 and 7:19 AM | Medium |
| F07 | Ground stop extended until noon | Contrail / AirLive | 10:25 AM update | Medium–High |
| F08 | Wind gust of 49 kt | BadMetar | 9:58 AM | Medium–High |
| F09 | Peak wind of 52 kt | BadMetar / Cockpit Radar | 10:17 AM | Medium–High |
| F10 | Visibility of 1.25 miles | BadMetar | 10:44–11:51 AM observations | Medium–High |
| F11 | Newark ground stop scheduled through 11:30 AM | Contrail / AviationShop | 10:25 AM update | Medium–High |
| F12 | JFK ground stop scheduled through 11:45 AM | Contrail / AviationShop | 10:25 AM update | Medium–High |
| F13 | Alternative ground stop start time of 8:08 AM | Cockpit Radar | 8:08 AM | Low–Medium |
| F14 | Ground stop reportedly lifted | Contrail | 11:47 AM update | Medium |
| F15 | Reported ground stop termination | Cockpit Radar | 11:48 AM | Medium |
| F16 | Ground stop likely ended 12–13 minutes ahead of schedule | Contrail / Cockpit Radar | 11:47–11:48 AM | Medium |
| F17 | All active LGA restrictions reportedly cleared | Contrail | 12:51 PM update | Medium |
| F18 | 180 cancellations and over 230 delays | Daily News / FlightAware | 2:00 PM | Medium |

**Confidence levels**

- **High:** Directly supported by an official primary record.
- **Medium–High:** Consistent supporting evidence with incomplete primary-source verification.
- **Medium:** Secondary reporting with limitations in timing, methodology or source independence.
- **Low:** Insufficient evidence or significant unresolved discrepancies.

Low–Medium indicates some supporting evidence that conflicts with stronger sources.

## 4. Weather Analysis

Historical KLGA weather observations provided additional evidence of the conditions that affected airport operations.

| Time (EST) | Wind (kt) | Gust (kt) | Visibility (mi) |
|---|---:|---:|---:|
| 6:51 AM | 20 | 39 | 4 |
| 7:51 AM | 22 | 41 | 3 |
| 8:44 AM | 22 | 46 | 2 |
| 8:51 AM | 21 | 37 | 2 |
| 9:58 AM | 30 | 49 | 3 |
| 10:44 AM | 22 | 46 | 1.25 |
| 10:51 AM | 20 | 40 | 1.25 |
| 11:51 AM | 24 | 35 | 1.25 |
| 12:51 PM | 15 | 28 | 4 |
| 1:51 PM | 17 | 31 | 3 |

![Wind observations throughout the incident](visuals/wind-observations.svg)

### METAR Evidence

`PK WND 16052/1517`

This remark indicates a peak wind from 160° true at 52 knots, recorded at 15:17 UTC (10:17 AM EST).

The highest gust in the reviewed standard wind fields was 49 knots, while the separate peak-wind remark recorded 52 knots. This explains the difference between the reported wind speeds of approximately 56 and 60 mph.

Contrail also reported that LaGuardia was operating on a single-runway configuration using Runway 13. According to AirNav, the runway has a heading of 122° true (134° magnetic). The reported winds from 140°–160° true were within roughly 20–40 degrees of the runway's true heading, creating a crosswind component.

**Evidence:** BadMetar historical observations, Contrail and AirNav runway reference data.

## 5. Regional Impact & Source Verification

| Airport | Scheduled Ground Stop Expiration | Cancelled | Delayed |
|---|---|---:|---:|
| LaGuardia | Noon | 26% | 12% |
| JFK | 11:45 AM | 3% | 21% |
| Newark | 11:30 AM | 2% | 18% |

*Source: AviationShop / Flighty, also reported by AirLive. Exact statistical snapshot time unavailable. Evidence E05–E07.*

During my research, I identified three areas where the available information needed further verification.

**Ground stop duration:** The AllSafe reproduction of FAA Advisory 047 indicates a 7:52 AM start, while Cockpit Radar reports 8:08 AM. However, Contrail's 11:47 AM update and Cockpit Radar's 11:48 AM termination time suggest the stop ended shortly before noon. Both sources may rely on the same FAA feeds.

**Flight statistics:** AviationShop reported a 3% cancellation rate at JFK using Flighty, while the Daily News later reported over 300 cancellations using FlightAware. Differences in reporting times and flight populations may explain this discrepancy.

**Duplicate coverage:** The New York Post and Yahoo Travel contained matching reporting and were not counted as independent sources. Their accompanying photograph was dated December 23, so it was excluded as direct evidence of the December 24 incident. AviationShop and AirLive also contained closely matching coverage.

## 6. Operational Security Assessment

Although this was a weather-related incident rather than a deliberate security threat, the disruption could create additional concerns for airport-based organizations.

| Potential Risk | Recommended Action |
|---|---|
| Passenger congestion | Monitor crowd conditions and coordinate with airport operations. |
| Employee transportation delays | Communicate relevant travel updates. |
| Staffing disruptions | Review staffing coverage and operational needs. |
| Customer frustration | Monitor developing concerns and escalate credible safety issues. |
| Inconsistent information | Verify reports before distributing updates. |

These are potential operational risks, not confirmed incidents involving CLEAR.

### Proposed Incident Monitoring Procedure

1. Monitor official advisories, weather alerts and public reporting.
2. Verify the source, location, timestamp and supporting evidence.
3. Assess potential impacts on employees, members and operations.
4. Escalate significant developments to the appropriate security or operations team.
5. Document findings and continue monitoring until conditions stabilize.

*Proposed procedure for similar incidents, not an official CLEAR SOP.*

## 7. Sample Intelligence Brief

**Location:** LaGuardia Airport  
**Scenario Time:** December 24, 2026 — 10:30 AM EST  
**Priority:** High operational concern  
**Status:** Developing

Wind-related air traffic restrictions are affecting LaGuardia, JFK and Newark. LGA's ground stop is currently scheduled through noon, with recorded wind gusts reaching 49 knots.

Potential impacts include passenger congestion, employee transportation delays and staffing disruptions.

Recommend notifying operations leadership, reviewing staffing coverage and monitoring FAA advisories for further developments.

**Next update:** Within 30 minutes or following a significant change.

*Retrospective reporting exercise limited to information available by the scenario time. This notification was not distributed.*

## 8. Supporting Evidence

| Evidence ID | Source | Description |
|---|---|---|
| E01 | Contrail | Ground Delay Program and FAA 045 reference |
| E02 | Contrail | Initial ground stop and FAA 047 reference |
| E03 | New York Post | Airport restrictions and departure delays |
| E04 | Yahoo Travel | Duplicate reporting and photograph comparison |
| E05 | AviationShop | Flighty cancellation and delay percentages |
| E06 | AviationShop | Regional ground stop timeline |
| E07 | AirLive | Scheduled ground stop expiration times |
| E08 | New York Daily News | FlightAware statistics as of 2 PM |

Original screenshots were collected on December 30, 2026. They are retained privately and available on request. Full publisher screenshots are not reproduced in this public report.

## 9. Conclusion

Based on the FAA advisory and supporting weather observations, I assessed with high confidence that strong winds caused the restrictions at LaGuardia.

Contrail and Cockpit Radar suggest the ground stop ended around 11:47–11:48 AM. Assuming the reported 7:52 AM start is accurate, the estimated duration was 3 hours and 55–56 minutes. Official confirmation remains outstanding.

The scale of the disruption was assessed with medium confidence due to differences in flight-tracking statistics.

What stood out to me during this investigation was that a source could be accurate about weather conditions while reporting a different incident timeline. This reinforced the importance of comparing evidence before communicating findings to a security or operations team.

## Sources & References

### Official Record & Data Mirrors

| Source | Publication / Record Date | Accessed |
|---|---|---|
| [FAA Advisory 045](https://www.fly.faa.gov/adv/adv_otherdis?adv_date=12242026&advn=45) | Dec. 24, 12:32Z (7:32 AM EST) | Dec. 30 |
| [AllSafe — FAA 047 reproduction](https://www.allsafe.app/usa_faa_advisory.php?id=20261224_047) | Dec. 24; exact publication time unconfirmed | Dec. 30 |
| [BadMetar — KLGA](https://www.badmetar.com/airport/KLGA) | Dec. 24 weather observations | Dec. 30 |
| [AirNav — KLGA](https://www.airnav.com/airport/LGA) | Airport reference data; publication time unspecified | Dec. 31 |

### Secondary Sources

| Source | Publication / Update | Accessed |
|---|---|---|
| [Contrail](https://www.thecontrail.org/nyc-christmas-eve-storm-jfk-laguardia-newark-flights-dec-2026/) | Dec. 23; relevant Dec. 24 updates at 10:25 AM, 11:47 AM and 12:51 PM EST | Dec. 30–31 |
| [AviationShop](https://www.aviationshop.com/blogs/news/faa-halts-flights-to-jfk-laguardia-and-newark-as-christmas-eve-storm-hits) | Dec. 25; time unspecified | Dec. 30–31 |
| [AirLive](https://airlive.net/news/2026/12/24/faa-halts-flights-at-all-three-new-york-airports-as-christmas-eve-storm-brings-60-mph-gusts/) | Dec. 24, 12:38 PM EST | Dec. 30–31 |
| [Cockpit Radar](https://cockpitradar.com/disruptions/new-york-lga-2026-12-24) | Data as of Dec. 25 | Dec. 31 |
| [New York Post](https://nypost.com/2026/12/24/us-news/ground-stops-at-jfk-laguardia-newark-airports-ground-stops-spark-nyc-travel-chaos/) | Dec. 24; time unverified | Dec. 30 — screenshot on file |
| [New York Daily News](https://www.nydailynews.com/2026/12/24/christmas-eve-storm-nyc-flights-travel/) | Dec. 24; statistics as of 2 PM EST | Dec. 30 — screenshot on file |
| [Yahoo Travel](https://travel.yahoo.com/news/articles/jfk-laguardia-newark-airports-hit-153411918.html) | Publication time unverified | Dec. 30 — screenshot on file |

All dates refer to 2026. Subsequent retrieval attempts for the New York Post, Daily News and Yahoo Travel were blocked on December 31.

### Limitations

The original FAA Advisory 047, official cancellation notice and independent government METAR records could not be verified. Wayback Machine archive submissions were unsuccessful, so permanent archive captures remain outstanding.

