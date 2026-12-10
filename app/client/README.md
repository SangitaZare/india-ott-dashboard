# Family plan picker: Angular client

The Angular 21 front end of the v2 family plan picker. It sends a family's needs (screens, budget, ads, TV, live cricket, languages) to the ASP.NET Core API in [`../server`](../server) and shows the cheapest combination of plans.

![The picker with a result](../../docs/screenshots/v2-picker.png)

## Run it

Start the API first (from the repository root, because it reads `dashboard/data/*.json`):

```bash
dotnet run --project app/server/OttPicker.Api.csproj --launch-profile http
```

Then, in a second terminal:

```bash
cd app/client
npm ci
npm start              # http://localhost:4200
```

The client calls the API at `http://localhost:5235` (the `apiUrl` in `src/app/app.ts`) and the API allows requests from `http://localhost:4200`.

## Test and build

```bash
npm test -- --watch=false
npm run build
```

Both run in CI (the "Angular build and tests" job).

## What it is, and is not

A small working client: one page, one form, one result. It is not deployed, and it shows platform ids as they appear in the data. The polished version of the picker is the static dashboard in [`../../dashboard`](../../dashboard).

More about the whole project: [main README](../../README.md).
