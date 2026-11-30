<p align="center">
  <img src="A%20%C2%B7%20%EB%A7%88%EC%8A%A4%EC%BD%94%ED%8A%B8%20%EB%A1%9C%EA%B3%A01x.png" alt="알리오Oil리오 team logo" width="260">
</p>

# 알리오Oil리오 · SAR Oil Spill Monitoring Dashboard

**Live demo → https://ahmeelee.github.io/oil-spill-dashboard/**

An interactive prototype that shows how a SAR oil spill segmentation model could be used in practice: a new Sentinel-1 pass comes in, oil slicks appear on a map of the Taean coast, and each detection comes with its area, estimated volume, drift direction and a recommended response.

Built as part of the group project **"Evaluating the Copernicus Foundation Model against a U-Net Baseline for SAR Oil Spill Segmentation"** for the course *AI for Disaster Prediction and Detection* (CUEE354).

> ⚠️ **This is a concept prototype.** The coastline and coordinates are real, but every detection, area, volume and confidence value on the map is **simulated for illustration**. It is not connected to a live model or to live satellite data, and it must not be used for real spill response.

---

## 한눈에 보기 (Korean summary)

- **무엇:** 위성 SAR 영상에서 찾은 유막(oil slick)을 지도 위에 보여 주고, 면적·추정 부피·이동 방향·권장 대응을 한 화면에 정리하는 모니터링 대시보드 프로토타입입니다.
- **왜:** 국내에서는 2021–2025년 연평균 약 267건의 해양오염사고가 발생했습니다. 현장 확인은 여전히 경비함정과 항공기에 크게 의존하고, 날씨가 나쁘면 늦어집니다. 저희 연구의 분할(segmentation) 모델이 실제로 쓰인다면 어떤 모습일지 보여 주기 위해 만들었습니다.
- **어디:** 2007년 허베이 스피리트호 유류 유출 사고가 일어난 태안 앞바다의 실제 해안선 위에 표시했습니다.
- **주의:** 지도와 좌표는 실제이지만, 유막 탐지 결과와 수치는 모두 **예시값**입니다.
- **사용법:** 위 링크를 열고 → `Run on latest pass` 클릭 → 유막이나 알림 클릭 → `Confidence threshold` 슬라이더 조절.

---

## Table of contents

1. [Why we built this](#1-why-we-built-this)
2. [What it does](#2-what-it-does)
3. [How to use the demo](#3-how-to-use-the-demo)
4. [How it was built](#4-how-it-was-built)
5. [Link to our research](#5-link-to-our-research)
6. [Potential impact](#6-potential-impact)
7. [Limitations](#7-limitations)
8. [Roadmap](#8-roadmap)
9. [Running and editing it yourself](#9-running-and-editing-it-yourself)
10. [Team](#10-team)
11. [Sources and attribution](#11-sources-and-attribution)

---

## 1. Why we built this

Our research asks whether an Earth-observation foundation model (Copernicus-FM) segments oil spills in SAR images better than a standard U-Net. A pixel-level oil map is only useful if it reaches the people who respond to spills, so we wanted to show what that last step could look like.

**The problem in Korea**

- **Spills are frequent.** Korea recorded 1,333 marine pollution incidents from 2021 to 2025, about **267 per year**. By volume, the **West Sea (Yellow Sea)** had the largest share (about 32%). *(e-Narajipyo, marine pollution incident statistics)*
- **Getting to the spill is slow in bad weather.** In the 2007 *Hebei Spirit* accident off Taean, more than 10,000 tons of crude oil leaked. High waves and strong wind made it take a long time for patrol ships to reach the site, which showed how important a fast, remote picture of the situation is. *(Choi et al., Korea Coast Guard Academy)*
- **Others already do this at scale.** In Europe, EMSA's **CleanSeaNet** service analyses mainly Sentinel-1 SAR images and alerts coastal states **within about 20 minutes** of image acquisition, with the location and size of possible spills. *(EMSA)*
- **Korea is building the platform now.** In July 2026 the Korea Coast Guard announced a maritime domain awareness (MDA) platform that combines satellite images, ship positions and weather/ocean data in one system. An automatic oil map is the kind of layer such a platform can use. *(Seoul Shinmun, 2026-07-17)*
- **Researchers have called for automation.** KIOST has noted that automatic production and sharing of marine pollution information is needed to detect and combat spills. *(Yang, KIOST, 2022)*

**Why SAR?** Synthetic Aperture Radar works day and night and through clouds. Oil damps small waves on the sea surface, so slicks appear as **dark patches** in SAR images. The hard part is that many other things also look dark (low wind areas, biogenic films, rain cells). These are called **look-alikes**, and separating them from real oil is the main challenge our model addresses.

**So the dashboard answers one question:** *if our model ran on every new satellite pass, what would a responder actually see?*

---

## 2. What it does

| Area of the screen | What it shows |
|---|---|
| **Header** | Last satellite pass time, monitored area, a **Run on latest pass** button and the number of active spills |
| **Map** | Real Taean coastline (sea in blue, land in beige), the Sentinel-1 swath, and each detected slick outlined by severity tier |
| **Confidence threshold** | A slider that hides detections below the chosen model confidence |
| **Summary stats** | Total oiled area (km²), estimated oil volume (m³), distance from the nearest slick to the coast (km) |
| **Selected spill panel** | SAR image chip with the predicted mask, location (lat/lon), area, thickness class, estimated volume, confidence, 24-hour drift, and a recommended response |
| **Alerts list** | All current detections, clickable, each with a short action (full response, booms + skimmers, monitor, verify by aircraft) |
| **Response guide** | What Tier 1, 2 and 3 spills typically require |

**Severity tiers** follow the common three-tier idea used in spill response planning:

| Tier | Typical situation | Typical response |
|---|---|---|
| **Tier 1** | Small, thin sheen | Monitor, let it disperse naturally, local team |
| **Tier 2** | Larger, thicker oil | Booms and skimmers, regional resources |
| **Tier 3** | Major spill | Skimmers, dispersants or in-situ burning, national or international help |
| **Look-alike** | Dark area that may not be oil (e.g. low wind) | Verify by aircraft or next pass before acting |

**Simulated scene used in the demo**

| ID | Location | Tier | Area | Confidence | Note |
|---|---|---|---|---|---|
| A | 36.85°N, 126.02°E | 3 | 48.6 km² | 0.94 | Near the 2007 *Hebei Spirit* site, drifting NE toward the coast |
| B | 36.74°N, 125.91°E | 2 | 12.4 km² | 0.81 | Offshore |
| C | 36.95°N, 125.97°E | 1 | 1.8 km² | 0.66 | Thin sheen |
| D | 36.90°N, 125.74°E | look-alike | 9.6 km² | 0.42 | Low wind (2 m/s) dark area |

---

## 3. How to use the demo

1. Open **https://ahmeelee.github.io/oil-spill-dashboard/** in Chrome, Edge, Safari or Firefox.
2. Click **Run on latest pass**. A scan line sweeps across the scene, as if the model were segmenting a new Sentinel-1 image, and slicks appear one by one.
3. **Click a slick on the map** or **a row in the Alerts list** to see its details and recommended response.
4. Drag the **Confidence threshold** slider to the right. The look-alike (D, 0.42) disappears first, then the thin sheen (C, 0.66). The header count and the summary numbers update immediately.

Suggested 30-second presentation script:
> "When a new pass arrives, the model maps every slick. Clicking one shows its size, volume, drift and what to do. And if we only want confident detections, raising the threshold removes look-alikes, which is exactly where pretraining helped in our experiments."

---

## 4. How it was built

### Tech stack

- **One self-contained HTML file** (`index.html`): HTML, CSS and plain JavaScript. No framework, no build step, no server, no external requests.
- The basemap image and the team logo are **embedded inside the file** (base64), so the page also works **offline**: you can double-click the file from a USB stick.
- Hosted for free with **GitHub Pages**.

### Map

1. **Area of interest:** 36.60–37.10°N, 125.49–126.61°E (about 100 km × 55 km), centred on the Taean coast.
2. **Tiles:** 32 tiles of the *Esri World Light Gray Canvas* basemap (base + reference layers) at zoom level 11 were stitched into a single 1480 × 812 px image.
3. **Recolouring:** the grey basemap was recoloured pixel by pixel based on brightness, so the **sea is blue and land is beige**, with roads kept lighter and labels kept dark. This was done after team feedback that the grey version made it hard to tell sea from land.
4. **Projection:** slick positions are defined in latitude/longitude and placed with the **Web Mercator** projection, the same projection the tiles use, so locations on the map match real coordinates.
5. **Scale:** at this latitude 1 km ≈ 14.75 px, which sets the 20 km scale bar and the size of each slick so that its drawn area matches the stated km².

### Slicks

- Each slick outline is a smooth closed curve (Catmull–Rom spline converted to Bézier curves) generated around a centre point, with an elongation and rotation chosen to look like a wind-stretched slick.
- The **SAR chip** in the detail panel is a zoomed view of the same shape with the predicted mask overlaid.

### Interaction logic

- All state (selected spill, threshold, scan progress, pass index) lives in one small JavaScript object, and the page re-renders from it.
- **Run on latest pass** animates a scan line for about 2.6 s; a slick only appears once the line has passed it.
- Totals (area, volume, nearest coast, active count) are recalculated from the visible detections every time the threshold or scan changes. Look-alikes are shown but **not** counted in the oil totals.

### Design

- Colours follow our presentation: navy header, and red / orange / olive for Tier 3 / 2 / 1. Look-alikes use a dashed grey outline and a "?" marker so they are never confused with confirmed oil.
- Real buttons are used for every clickable alert, so the page also works with a keyboard.

### Tools

The prototype was designed and coded with the help of Claude (Anthropic) as an AI assistant. The team chose the scenario, location and features, reviewed the result, and requested changes such as the sea/land colours.

---

## 5. Link to our research

The dashboard is the "what if it were deployed" view of our study. Key results from our experiments (Sentinel-1 oil spill dataset, test set):

| Model | Oil IoU | F1 | Precision | Recall | Tile AUC (oil vs look-alike) |
|---|---|---|---|---|---|
| **Copernicus-FM, full fine-tuning** | **0.65** | **0.79** | **0.90** | **0.71** | **0.97** |
| Copernicus-FM, trained from scratch | 0.33 | 0.49 | 0.82 | 0.35 | 0.88 |
| U-Net (baseline) | 0.40 | 0.57 | 0.89 | 0.42 | 0.95 |

Takeaways that matter for a dashboard:

- **Fewer false alarms on look-alikes.** Explainability analysis (Integrated Gradients) showed the pretrained model gives net *negative* evidence on look-alike tiles, so it does not mark them as oil, while the model trained from scratch does. Every false alarm avoided is a patrol ship or aircraft that does not have to go out for nothing.
- **Works with fewer labels.** With only 10% of the training labels, the fine-tuned model already beat the scratch model trained on 100%.
- **Holds up in a new region.** When the Gulf of Mexico was held out of training, the fine-tuned model kept its performance (oil IoU 0.75 → 0.72), while the model without pretraining dropped (0.62 → 0.39). This matters because a deployed system would be used on seas it was not trained on, such as the Yellow Sea.

---

## 6. Potential impact

**For responders**
- **Faster first picture.** A map available minutes after a satellite pass, instead of waiting for a ship or plane to reach the site, especially in bad weather.
- **Better priorities.** Area, volume and drift toward the coast help decide where to send booms and skimmers first.
- **Fewer wasted trips.** Showing look-alikes separately, with a confidence score, lets operators verify before committing resources.

**For the environment and coastal communities**
- The West Sea has extensive tidal flats, fisheries and aquaculture. Catching a slick before it reaches the coast can reduce damage to ecosystems and livelihoods.

**For enforcement**
- Satellite detections matched with ship positions (AIS) can point to vessels that discharge oil illegally. Satellite images have already been used as evidence in court in Europe.

**For the bigger system**
- A dashboard like this could be one **layer** in the Korea Coast Guard's satellite + AIS surveillance platform, or a public-facing view for coastal municipalities.

**Possible risks to keep in mind**
- **False negatives:** a missed slick can give false reassurance, so a dashboard should support, not replace, human patrols.
- **Over-trust in numbers:** volume and drift are estimates with large uncertainty and should be shown as such.
- **Misreading a prototype:** this is why every screen is labelled as using simulated detections.

---

## 7. Limitations

- **Simulated data.** No model output or real satellite image is used. All detections and numbers are illustrative.
- **Static basemap.** One recoloured image of one area; no zooming or panning.
- **Simplified estimates.** Volume, thickness class and 24-hour drift are placeholders. A real system would need thickness estimation and a drift model driven by wind and current data.
- **Single time step.** There is no time series of passes, so the spread of a slick over time is not shown.
- **No AIS or weather layers** yet, which real operators would rely on to judge look-alikes and find the source.
- **Not validated** with Coast Guard or response experts.

---

## 8. Roadmap

1. **Real model outputs:** run our fine-tuned Copernicus-FM on real Sentinel-1 scenes and load its masks and confidence maps into the dashboard.
2. **Real map:** switch to an interactive web map (e.g. Leaflet) with zoom, pan and a SAR image layer.
3. **Context layers:** wind (to flag look-alikes), currents for drift forecasts, and AIS ship tracks for source identification.
4. **Time slider:** compare passes to see how a slick spreads.
5. **Alerting:** send a notification when a Tier 2–3 slick is detected near the coast.
6. **Evaluation with users:** get feedback from people who work in spill response.

---

## 9. Running and editing it yourself

- **Open locally:** download `index.html` and double-click it. It runs in any modern browser, with no internet needed.
- **Edit the scenario:** the detections are defined near the top of the `<script>` block in the `SPILLS` array (id, lat/lon, tier, confidence, area, volume, distance to coast, text for drift and response). Change a value, save, and refresh the browser.
- **Update the live site:** in this repository, choose **Add file → Upload files**, drop the new `index.html`, and click **Commit changes**. GitHub Pages republishes it at the same address within one or two minutes.

---

## 10. Team

**알리오Oil리오** · CUEE354 Group Project
Seohyun Yoon · Ahmee Lee · Sun Jegal

---

## 11. Sources and attribution

**Basemap:** Esri World Light Gray Canvas. Sources: Esri, HERE, Garmin, © OpenStreetMap contributors. Recoloured for this prototype.

**Background and statistics**
- e-Narajipyo (Korean national indicators), *Marine pollution incident statistics*, 2021–2025. https://www.index.go.kr/unify/idx-info.do?idxCd=1626
- Choi H.-K., Ko S.-D., Choe S.-R. (Korea Coast Guard Academy), study on marine pollution response using KOMPSAT-5 SAR and UAVs, referencing the 2007 *Hebei Spirit* spill. https://www.earticle.net/Article/A215476
- EMSA, *CleanSeaNet* satellite oil spill monitoring service.
- Seoul Shinmun, "Korea Coast Guard to build MDA wide-area surveillance system", 17 July 2026. https://m.go.seoul.co.kr/news/2026/07/17/20260717019002
- Yang C.-S. (KIOST), *Design on Marine Pollution Monitoring System Using Multiple Remote Sensing Data*, 2022. https://sciwatch.kiost.ac.kr/handle/2020.kiost/43559
- NOAA Office of Response and Restoration, use of satellite data during oil spills.
- ESA, Envisat images of the 2007 South Korea crude oil spill.

**Model**
- Wang et al. (2025), *Towards a Unified Copernicus Foundation Model for Earth Vision*.
