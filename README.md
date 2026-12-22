# Moneyplant

[![Moneyplant demo](media/demo.gif)](media/demo.mp4)

[Watch the 24-second demo](media/demo.mp4)

A robo-advisor built at TAMUhack X (2024), where it took third place in the PIMCO Challenge.

You answer a short risk questionnaire and Moneyplant turns it into a sector portfolio. LSTM forecasts of each sector supply the views for a Black-Litterman model, which sets the final weights.

## What's here

- `backend/` and `MPAPI/`: the API and the forecasting and portfolio models
- `frontend/`: the web app

[Live demo](https://www.veermickey.com/demos/moneyplant/) · [Devpost](https://devpost.com/software/moneyplant-vjar92) · [Write-up](https://www.veermickey.com/projects/moneyplant/)
