# CurrentWeather: free weather forecasts and live U.S. radar

[CurrentWeather.info](https://currentweather.info/) is a free, ad-free weather dashboard. It shows current conditions, hourly and seven-day forecasts, and modeled air quality for places around the world. For the United States it adds live radar, National Weather Service alerts and readings from weather stations.

You don't need an account, and the dashboard tells you whether the current temperature was measured at a station or estimated by a model.

**[Open the weather dashboard](https://currentweather.info/)** · **[See live U.S. radar](https://currentweather.info/radar)** · **[Browse forecasts by city](https://currentweather.info/weather)**

This repository is the public documentation for CurrentWeather and its companion site, [RealWeather.org](https://realweather.org/). It covers:

- [Forecasts](#forecasts)
- [U.S. weather radar](#us-weather-radar)
- [Observed and modeled conditions](#observed-and-modeled-conditions)
- [Weather alerts](#weather-alerts)
- [Air quality](#air-quality)
- [Data sources and coverage](#data-sources-and-coverage)
- [How the site works](#how-the-site-works)
- [Common questions](#common-questions)

## Forecasts

Search for a place, use your device's location, or pick a city from the directory. For example, see the forecast for [Birmingham, Alabama](https://currentweather.info/weather/us/birmingham-4049979), [Chicago](https://currentweather.info/weather/us/chicago-4887398), [Seattle](https://currentweather.info/weather/us/seattle-5809844), [London](https://currentweather.info/weather/gb/london-2643743) or [Tokyo](https://currentweather.info/weather/jp/tokyo-1850147).

- **Forecast Studio** puts the hourly timeline and the seven-day outlook together, with views for temperature, precipitation, wind, air quality, UV, humidity and pressure.
- **Day Detail** shows one full local day, hour by hour, with sunrise, sunset and moon information.
- **Metric Detail** explains a single reading, such as wind, pressure or visibility.

Forecast hours follow the time zone of the place you are viewing, not the one your device is in. You can switch between Fahrenheit and Celsius, and your units and recent searches are saved in your browser.

## U.S. weather radar

[CurrentWeather Radar](https://currentweather.info/radar) has two views. National Radar shows where precipitation is across the country. Station Radar shows what one radar site sees, including motion inside storms.

| | National Radar | Station Radar |
| --- | --- | --- |
| **Source** | NOAA [MRMS](https://www.nssl.noaa.gov/projects/mrms/), a mosaic built from many radars | One [NEXRAD](https://www.ncei.noaa.gov/products/radar/next-generation-weather-radar) Doppler radar |
| **Shows** | Reflectivity | Reflectivity, radial velocity and storm-relative velocity |
| **Coverage** | Lower 48 states | Supported stations, including sites in Alaska, Hawaii, Guam and Puerto Rico |
| **Replay** | Up to three hours of available scans | Varies by station and product |

Both views show the scan time and its age. Gaps in National Radar's timeline mark missing scans. A station or product can be unavailable at any given moment.

### Which radar product should I use?

**Reflectivity** measures the strength of the echoes that return to the radar. Use it to see where precipitation is and how intense it may be. National Radar offers three versions:

- **Seamless Hybrid Scan** combines radar scans near the surface. It is the default.
- **Lowest Altitude** shows reflectivity at the lowest altitude available above each point.
- **Composite** shows the strongest echo at any height. It can show precipitation aloft that isn't reaching the ground.

**Radial velocity** shows motion toward or away from the radar. Strong inbound and outbound motion side by side can indicate rotation.

**Storm-relative velocity** removes the average motion of storms, which can make rotation easier to see in fast-moving storms. CurrentWeather displays the National Weather Service's own product rather than calculating one. The storm motion comes from NOAA's algorithm and appears with the scan.

Radar velocity is not surface wind. The beam climbs with distance, so far from the radar it samples air high above the ground, and it can't measure motion across the beam. Radar isn't satellite imagery either: it detects precipitation and other targets, not cloud cover as seen from space.

## Observed and modeled conditions

A **modeled** value is a computer estimate for an area. An **observed** value is a measurement from one weather station. CurrentWeather uses both:

1. Every location starts with modeled current conditions from Open-Meteo.
2. In the United States and supported territories, the browser requests the latest report from a station that the National Weather Service (NWS) lists for that area.
3. If NWS has no usable report or is slow to answer, CurrentWeather looks for a report from the *same station* through NOAA's [Aviation Weather Center](https://aviationweather.gov/) (AWC). It doesn't substitute a different station.
4. A report is used only if it is recent and its temperature is reasonably close to the model's.
5. Readings are then chosen one by one. If the station didn't report visibility, for example, the model fills in that value and the station still supplies the rest.

The source label beside the temperature says `NWS` or `AWC` with a station ID, `Open-Meteo`, or a mix. Select it to see the station and observation time. It describes the main temperature and conditions, so other readings on the page can come from a different source.

### Why did the temperature change after the page loaded?

The page arrives with the modeled temperature. If a station report passes the checks a moment later, the measured temperature replaces it. The weather didn't change, but the source did.

### Which one is more accurate?

It depends on where you are. A station measures real conditions, but it may be miles away and its report may be most of an hour old. A model covers every location, but it smooths over local detail. RealWeather explains [how observed and modeled weather differ](https://realweather.org/guides/observed-vs-modeled-weather/) and [why weather apps disagree about the temperature](https://realweather.org/guides/why-weather-apps-show-different-temperatures/).

## Weather alerts

CurrentWeather shows active National Weather Service watches, warnings and advisories for supported U.S. locations, with affected-area maps where NWS provides the boundaries. The dashboard distinguishes between no active alerts, a failed check and a location outside NWS coverage. The radar map also shows NWS alerts.

Alerts on a website can be delayed or unavailable. For decisions about safety, use [Wireless Emergency Alerts](https://www.weather.gov/wrn/wea), [NOAA Weather Radio](https://www.weather.gov/nwr/), [weather.gov](https://www.weather.gov/) and your local officials.

## Air quality

Air quality comes from the Copernicus Atmosphere Monitoring Service (CAMS), delivered by Open-Meteo. It includes the Air Quality Index, particulates (PM2.5 and PM10), ozone and other gases. Pollen is available in parts of Europe during the season.

These are model forecasts, not readings from a sensor near you. The model's U.S. index for particulates averages the previous 24 hours, so it can lag when smoke arrives quickly. For monitor readings in the United States, check [AirNow](https://www.airnow.gov/). RealWeather compared the two in [why an app's air quality number can lag behind wildfire smoke](https://realweather.org/guides/why-weather-app-aqi-differs-from-airnow/).

Each air quality value is matched to the forecast hour with the same timestamp. Missing hours stay marked as unavailable.

## Data sources and coverage

| Provider | What it supplies | Coverage |
| --- | --- | --- |
| [Open-Meteo](https://open-meteo.com/en/docs) | Forecasts, modeled current conditions, place search | Worldwide |
| [CAMS, through Open-Meteo](https://open-meteo.com/en/docs/air-quality-api) | Modeled air quality and pollen | Worldwide; pollen in Europe only |
| [National Weather Service](https://www.weather.gov/documentation/services-web-api) | Station observations and alerts | United States and supported territories |
| [NOAA Aviation Weather Center](https://aviationweather.gov/data/api/) | Backup reports from the same station | United States and supported territories |
| NOAA MRMS and NEXRAD | Radar | See [U.S. weather radar](#us-weather-radar) |
| [OpenFreeMap](https://openfreemap.org/), OpenMapTiles and OpenStreetMap | Radar base map | Map background only |
| Esri | Alert map background | Map background only |
| [GeoNames](https://www.geonames.org/) and BigDataCloud | City data and place names | Location labels only |

CurrentWeather is an independent project. NOAA, the National Weather Service and the other providers don't operate or endorse it.

## How the site works

- **Forecasts arrive with the page.** The site is built with React and React Router server rendering, so the first response already contains the weather.
- **The browser keeps it current.** Forecasts and station observations normally refresh every ten minutes. For supported U.S. locations, the dashboard checks for National Weather Service alerts every 30 seconds while the page is visible and online. Failed requests may delay subsequent checks.
- **Radar is drawn from scan data.** The browser uses WebGL 2 to draw the scans, so you can select a point and inspect its value.
- **Failures are shown.** If a provider is down, the site can keep a recent forecast and label it as the last one available. Missing values appear as unavailable, not as zero.

The [CurrentWeather methodology](https://currentweather.info/methodology) has more detail on data selection and timing.

## Common questions

**Is CurrentWeather free?** Yes. It has no ads and doesn't require an account.

**Does it work outside the United States?** Yes. Forecasts, modeled conditions and air quality are available worldwide. Radar, NWS alerts and station observations are limited to the U.S. coverage described above.

**Is there a public API?** No. If you are building something, go to the providers directly. The table above links to their documentation.

**What does CurrentWeather know about me?** It saves preferences in your browser, sets no application cookies and uses no advertising trackers. Cloudflare delivers the site, measures traffic and may set security cookies. Page addresses can contain a location, and those addresses can appear in server logs. Some requests go straight from your browser to weather and map providers. The [privacy policy](https://currentweather.info/privacy) has the details.

## RealWeather.org

[RealWeather.org](https://realweather.org/) is where we explain the data itself. Start with the [weather data guides](https://realweather.org/guides/), or read the [station selection rules](https://realweather.org/methodology/).

## Updates and feedback

Product changes are listed in the [CurrentWeather changelog](https://currentweather.info/changelog), and [About CurrentWeather](https://currentweather.info/about) introduces the project.

To correct something in this documentation, [open an issue](https://github.com/bornonline/currentweather-docs/issues). For feedback on the dashboard or radar, email [contact@currentweather.info](mailto:contact@currentweather.info).

This repository contains documentation only. The application source code is private.
