# Laundry Advisor

[![Home Assistant Marketplace](https://img.shields.io/badge/Home%20Assistant-Marketplace-41BDF5.svg)](https://github.com/hacs/default)
[![Release](https://img.shields.io/github/v/release/Lean724/Laundry-Advisor?color=green)](https://github.com/Lean724/Laundry-Advisor/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Know the **best time to wash and dry your clothes outdoors**—at a glance. Laundry Advisor analyzes your local weather forecast and optional outdoor sensors to give you a clear 0–100 drying score, the longest dry window of the day, and an estimated drying time tailored to your laundry load.

![Laundry Advisor Dashboard Preview](images/preview.png)

---

## What You Get

- **Instant Laundry Score (0–100%):** Combines rain risk, humidity, temperature, wind, sunlight, and dew point into one easy-to-read number.
- **Clear Status & Recommendation:** Turns raw weather data into actionable advice (*Poor*, *Fair*, *Good*, or *Excellent*) in your language.
- **Optimal Drying Window:** Pinpoints the longest continuous outdoor drying window (e.g. `09:00–17:00`) so you know exactly when to hang clothes out.
- **Load-Aware Drying Time:** Estimates how long your laundry will take to dry based on load type—**Light / Synthetics**, **Standard / Cotton**, or **Heavy / Towels & Jeans**.
- **Works with Any Weather Provider:** Uses your existing Home Assistant `weather.*` entity and optionally blends in your real-time outdoor temperature, humidity, and wind sensors for even higher accuracy.
- **Tomorrow Preview:** Helps you decide whether to wash today or wait until tomorrow.

### Created Entities

| Entity | What It Shows | Example |
|---|---|---|
| `sensor.laundry_index` | Overall drying score (`0–100%`) plus hourly breakdown attributes | `84 %` |
| `sensor.laundry_status` | Drying quality rating | `Excellent` |
| `sensor.laundry_recommendation` | Short localized advice message | `Good drying conditions expected.` |
| `sensor.laundry_drying_window` | Best continuous outdoor drying window | `09:00-17:00` |
| `sensor.laundry_estimated_drying_time` | Estimated hours to dry for your load type | `2.8 h` |
| `binary_sensor.laundry_good_day` | `on` when conditions are good for outdoor drying | `on` |

<!-- ha-marketplace:exclude-start -->
---

## Installation

### Home Assistant Marketplace (Recommended)

[![Open your Home Assistant instance and open a repository in the Marketplace.](https://my.home-assistant.io/badges/marketplace_repository.svg)](https://my.home-assistant.io/redirect/marketplace_repository/?owner=Lean724&repository=Laundry-Advisor&category=integration)

1. In Home Assistant, open **Settings → Marketplace** *(or **HACS** on older versions)*.
2. Search for **Laundry Advisor** and click **Install** *(or **Download**)*.
3. Restart Home Assistant if prompted.
4. Go to **Settings → Devices & Services → Add Integration → Laundry Advisor** and follow the setup wizard.

<details>
<summary>Manual Installation</summary>

1. Copy `custom_components/laundry_advisor` into your Home Assistant `config/custom_components/` folder.
2. Restart Home Assistant.
3. Add **Laundry Advisor** from **Settings → Devices & Services → Add Integration**.

</details>
<!-- ha-marketplace:exclude-end -->

---

## Automation & Dashboard Ideas

- **Morning laundry alert:** Get a push notification at 08:30 whenever it's a great day to wash, including the best drying window and estimated drying time.
- **Heavy-load reminder:** Trigger a notification for towels or bedding only when `sensor.laundry_index` is above `80`.
- **Smart washer integration:** Announce on your smart speaker when a wash cycle finishes whether it's better to hang clothes outside or use the dryer.

<details>
<summary>Example Automation: Morning Good-Day Notification</summary>

```yaml
alias: Laundry Advisor - Morning Reminder
trigger:
  - platform: time
    at: "08:30:00"
condition:
  - condition: state
    entity_id: binary_sensor.laundry_good_day
    state: "on"
action:
  - action: notify.mobile_app_your_phone
    data:
      title: "Great day for laundry!"
      message: >-
        {{ states('sensor.laundry_recommendation') }}
        Best window: {{ states('sensor.laundry_drying_window') }}
        (est. {{ states('sensor.laundry_estimated_drying_time') }} h).
```

</details>

<details>
<summary>How the Laundry Score Is Calculated</summary>

| Factor | Weight | Ideal Conditions |
|---|---|---|
| Rain probability | 40% | 0% rain risk |
| Humidity | 25% | ≤ 50% relative humidity |
| Temperature | 20% | 22–32 °C |
| Wind | 15% | 8–20 km/h gentle breeze |
| Sunlight & Condensation | Adjustment | Accounts for UV, cloud cover, nighttime, and dew point |

An hour counts toward the drying window when temperature is ≥ 15 °C, humidity ≤ 75%, rain probability ≤ 20%, wind ≥ 5 km/h, dew point margin ≥ 2 °C, and no precipitation is forecast.

</details>

---

## Supported Languages

Automatically adapts to your Home Assistant language across **10 languages**:
English (`en`), Español (`es`), 简体中文 (`zh-Hans`), Deutsch (`de`), Italiano (`it`), Français (`fr`), Português (`pt` / `pt-BR`), Русский (`ru`), Polski (`pl`), and Nederlands (`nl`).

## License

MIT License — see [LICENSE](LICENSE).
