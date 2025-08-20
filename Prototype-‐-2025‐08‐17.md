Create a simple web page that loads downloaded data from Datastream (CSV) calculates and displays simple statistics. 

## Requirements
- Web App
- Open CSV from Datastream
- Parse data into a standardized format
- Select Monitoring Locations via MonitoringLocationId
- Display Summary Statistics of Data of monitoring locations

## Considerations
- Data might get big so use a framework that features a server side, But a full blown back-end is probably not required for simple stats and a visualizations. Consider SvelteKit. 
- Typescript for my own sanity.
- Zod to parse data and enforce type consistency.
- Shadcn for a UI framework might fit, has the features I need, plugin for Svelte and looks pretty
- Hosting. use something that supports Sveltekit with low code (Vercel) at least for a prototype. 
- Use latest Svelte (5)

## Out of scope but fun:
- A map! it's all spatial data
- Persist Data (DB)

## Design
<img width="889" height="562" alt="Datastream Viewer drawio" src="https://github.com/user-attachments/assets/ab843378-064d-4854-a21c-8331cbdcdc58" />

