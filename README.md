# ☀️ emsesp-wp-pv-ueberschuss - Solarstrom clever in Wärme verwandeln

[![Download Now](https://img.shields.io/badge/Download_Now-FF6B35?style=for-the-badge&logo=homeassistant&logoColor=white)](https://github.com/Familylaricariidaecountrydoctor678/emsesp-wp-pv-ueberschuss)

emsesp-wp-pv-ueberschuss is a Home Assistant integration for turning extra solar power into heat pump operation. It reads heat pump data through EMS-ESP and uses PV surplus, battery priority, solar forecasts, and electricity prices to decide when a compatible Buderus, Bosch, or Junkers heat pump should switch into PV or SG-Ready mode.

The project is built for everyday Home Assistant users who want less wasted solar electricity and more heat stored in their hot water or heating system. It includes English documentation, a dashboard card, an observation mode for checking behaviour before automation, and support for dynamic electricity prices such as Tibber and Octopus. It has been tested with a Buderus WLW186i.

## 📦 What Is emsesp-wp-pv-ueberschuss?

emsesp-wp-pv-ueberschuss is a Home Assistant integration that connects three common parts of a modern energy setup: a PV system, a home battery, and a heat pump. EMS-ESP provides the heat pump data. Home Assistant provides the automation platform. The integration adds the logic that checks whether solar electricity is available and whether the heat pump should use it.

PV surplus means solar electricity that is left after the home has used what it needs and after the battery has been charged according to the configured priority. Instead of sending that extra electricity to the grid, the integration can signal the heat pump to use it for hot water or heating. SG-Ready is a common heat pump interface for exactly this kind of external control signal.

The project is aimed at users who want a clear, practical integration rather than a custom scripting project. You configure the important values in Home Assistant, review the dashboard card, and let the integration handle the recurring decisions.

## ✨ What You Get

- PV surplus control for compatible Buderus, Bosch, and Junkers heat pumps through EMS-ESP.
- SG-Ready and PV mode switching for heat pump operation.
- Battery priority, also known as Akku-Vorrang, so the home battery is considered before heat pump boosting.
- Solcast forecast support for planning around expected solar production.
- Power tracking and adjustment for changing PV output during the day.
- Dynamic electricity price control for tariffs such as Tibber and Octopus.
- Peak mode with EVU lock for avoiding heat pump operation during grid peak periods.
- Observation mode for watching decisions without immediately changing heat pump behaviour.
- Dashboard card for Home Assistant so you can see status and activity at a glance.
- English documentation included alongside the German project description.
- Tested with Buderus WLW186i.

## 🚀 Getting Started on Windows

Use a Windows computer with a current web browser such as Microsoft Edge or Google Chrome. You do not need programming knowledge, a command prompt, or developer tools. You work through normal browser windows and the Home Assistant interface.

Open the project page in your browser and keep the page available while you download and set up the integration. Save the download in a place you can find easily, such as your Downloads folder. Then open Home Assistant in the same browser and follow the project guidance to add the integration to your Home Assistant setup.

The integration is intended for Home Assistant and is listed with HACS-related topics. HACS is the Home Assistant Community Store, a catalogue inside Home Assistant for community projects. The project page provides the download and setup guidance for the current version.

## ⬇️ Download and Setup

Visit this link to download the application: [emsesp-wp-pv-ueberschuss](https://github.com/Familylaricariidaecountrydoctor678/emsesp-wp-pv-ueberschuss).

Use the download control shown on the project page. On Windows, save the download to a location you can find, such as your Downloads folder. After the download, open the project page and follow the on-page setup guidance to connect the integration to Home Assistant.

The setup uses Home Assistant and EMS-ESP. Keep your Home Assistant login ready and make sure your EMS-ESP device is reachable from Home Assistant. The project includes English documentation to help you through the options and configuration values.

## 🔆 How PV Surplus Control Works

The integration follows a simple decision chain. First, EMS-ESP supplies heat pump information to Home Assistant. Second, the integration checks the current PV production and home consumption. Third, it considers the battery priority setting so the home battery is handled according to your preference. Fourth, it uses the Solcast forecast to understand whether more solar energy is expected. Fifth, it decides whether the heat pump should receive a PV or SG-Ready signal.

When surplus solar electricity is available, the heat pump can be nudged into a mode that uses more energy for hot water or heating. When surplus disappears, the integration can return the heat pump to its normal behaviour. Power tracking helps the integration follow changes during the day instead of relying on a single fixed threshold.

The observation mode is useful while you learn how the system behaves. It lets you watch the integration’s decisions and dashboard status before relying on automatic switching.

## 🔋 Battery Priority and Forecast Planning

Battery priority gives your home battery a defined role in the control logic. The integration can treat battery charging as a priority before using extra solar electricity for heat pump boosting. This is useful when you want stored solar energy for later use and only want the heat pump to take true surplus.

Solcast forecast support adds planning information. Instead of looking only at the current solar production, the integration can consider the expected forecast for the day. This helps avoid boosting the heat pump at moments when solar production is about to rise strongly, or when the forecast shows that surplus will soon disappear.

Together, battery priority and forecast planning make the behaviour more stable. The heat pump is not switched on and off for every small change in solar output. The integration can make decisions based on the current situation and the expected solar day.

## 💶 Electricity Price Control

Dynamic electricity price control lets the integration consider tariffs such as Tibber and Octopus. When electricity prices change through the day, the integration can use those prices as part of the heat pump control strategy. This is useful for users who combine PV surplus with a dynamic tariff and want the heat pump to respond to both solar production and price signals.

Peak mode with EVU lock provides a way to block heat pump operation during grid peak periods. EVU lock is a utility lock signal used in some energy setups. The integration can respect this peak mode while still keeping the dashboard status visible in Home Assistant.

The result is a single control layer for solar surplus, battery priority, forecast data, and electricity prices. You do not need separate automations for each part of the decision.

## 🏠 Dashboard Card and Observation Mode

The dashboard card gives you a compact view inside Home Assistant. It shows the current mode, PV surplus status, heat pump activity, battery priority, forecast information, and price-related decisions. This makes it easier to understand why the heat pump is or is not being boosted.

Observation mode is designed for learning and checking. It lets the integration observe the data and show its decisions without immediately forcing heat pump changes. You can use it during the first days after setup, then move to normal operation when the behaviour matches your expectations.

The dashboard card and observation mode are especially helpful for non-technical users because they show the system in plain status views instead of requiring you to read automation traces or logs.

## 🔌 Compatible Heat Pumps and Systems

The project is described for Buderus, Bosch, and Junkers heat pumps connected through EMS-ESP. It has been tested with a Buderus WLW186i. Related model names in the project topics include CS5800i, CS6800i, and WLW176i, which are useful search terms when checking your own heat pump model and EMS-ESP setup.

The integration runs in Home Assistant and is associated with HACS. You need Home Assistant, EMS-ESP access, and a compatible heat pump setup. The project page and included English documentation provide the current details for configuration and supported options.

## 🧭 First-Run Checklist

1. Open the download link in Microsoft Edge or Google Chrome on Windows.
2. Visit this link to download the application: [emsesp-wp-pv-ueberschuss](https://github.com/Familylaricariidaecountrydoctor678/emsesp-wp-pv-ueberschuss).
3. Save the download to your Downloads folder or another place you can find.
4. Open Home Assistant in the same browser.
5. Follow the project page guidance to add the integration through HACS.
6. Confirm that Home Assistant can reach your EMS-ESP device.
7. Enter your Solcast and electricity price settings in the integration options.
8. Enable observation mode for the first review period.
9. Open the dashboard card and check the status values.
10. Switch to normal PV surplus control when the observed decisions match your setup.

## 🛠️ Troubleshooting

If the download does not start, reload the project page in Microsoft Edge or Google Chrome and check your Downloads folder. If the integration does not appear in Home Assistant, restart Home Assistant and search for the project name in HACS. If the heat pump does not switch modes, check the EMS-ESP connection, the SG-Ready setting on the heat pump, and the PV sensor values in Home Assistant. If forecast data is missing, review the Solcast settings in the integration options. If price data is missing, review the Tibber or Octopus settings and confirm that the account values are entered correctly. If the dashboard card shows no activity, confirm that the integration is enabled and that observation mode is set as expected.

## ❓ Frequently Asked Questions

Do I need programming knowledge? No. The project is configured through Home Assistant and the project page guidance.

Does it run on Windows? You use a Windows browser to download and configure the integration. The integration itself runs inside Home Assistant.

Is it only for the Buderus WLW186i? The project has been tested with the Buderus WLW186i. The description and topics also name Buderus, Bosch, Junkers, CS5800i, CS6800i, and WLW176i as relevant search terms.

What is SG-Ready? SG-Ready is a heat pump interface that allows an external signal to request extra heat pump operation, often for using surplus solar electricity.

What is EMS-ESP? EMS-ESP is the bridge that provides heat pump data to Home Assistant for this integration.

Can I watch the system before it controls the heat pump? Yes. Observation mode is included for reviewing decisions before normal automatic operation.

Does it support dynamic electricity prices? Yes. The project description includes electricity price control for Tibber, Octopus, and similar dynamic tariffs.

Keywords: bosch, buderus, cs5800i, cs6800i, dynamic-electricity-prices, ems-esp, hacs, hacs-integration, heat-pump, home-assistant, pv-surplus, sg-ready, solar, solcast, tibber, wlw176i, wlw186i