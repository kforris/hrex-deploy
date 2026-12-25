# HREX dashboard deployment

The Procfile starts `gunicorn app:server`. The server loads both datasets while importing [app.py](app.py), so a missing CSV or unreachable route feed can stop the web process before it serves a page.

## About the app

[Dash](https://dash.plot.ly/) serves the page. The [deck.gl](https://deck.gl/) arcs show routes from a remote CSV. The [Plotly](https://plot.ly/python/) timeline uses example dates in the source. Changing the orders file does not change that timeline.

## Getting Started

Review the inputs before starting the server. Use synthetic orders and a route feed you control for local tests. Keep real order details and private tokens out of screenshots and public deployments.

- The table reads `data/orderhrex.csv` relative to the working directory. Its header takes the last row’s `Order Date` as the update date. Use a nonempty file.
- The map reads `DATA_URL` on startup. It needs `lng_s`, `lat_s`, `lng_d`, `lat_d` and `S000`. Check the Mapbox style and browser token separately if the base map stays blank.
- The current `DATA_PATH` contains a Windows path separator. On macOS or Linux, use `pd.read_csv(PATH / "data" / "orderhrex.csv")` for the table in `app.py` before starting the app.

### Running the app locally

Use a separate Python 3.9 environment for this legacy demo. Start in the repository root and install the packages in [requirements.txt](requirements.txt). The file pins pandas 1.3.4 and Gunicorn 19.9.0. It omits the web and map dependencies. Also install Dash 2.3.1, dash-bootstrap-components 1.1.0, dash-deck 0.0.1, Plotly 5.7.0 and pydeck 0.7.1. The old dependency set has not been verified for a fresh deployment.

```sh
python app.py
```

Open the local URL printed by Dash. The script starts the debug server, so keep it on your own machine.
