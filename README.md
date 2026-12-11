# Shell Car Control — Demo

A Bluefy-friendly, mobile-first browser interface prototype for testing Bluetooth Low Energy discovery and connection with a Shell SF90 Spider toy car.

**Important:** The car's Bluetooth command protocol has not been identified. This page can test whether Bluefy can discover and establish a BLE GATT connection, but the headlights and turbo controls and the 0–30 km/h speedometer are screen-only demos. It does not send driving commands or change the toy's actual speed.

## Open in Bluefy

After GitHub Pages deploys, open the Pages URL in Bluefy on an iPhone or iPad, tap **Connect to car**, and select the car in the Bluetooth picker. The car must be powered on and nearby. Bluetooth access requires HTTPS and browser support.

## Publish

The included GitHub Actions workflow deploys this static site on pushes to `main`. In the repository settings, set **Pages → Build and deployment → Source** to **GitHub Actions** if it is not already enabled. The site URL is `https://itsmethejas1-ai.github.io/shell-car-control-demo/` once deployment succeeds.
