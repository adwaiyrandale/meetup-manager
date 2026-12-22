# Meetup Manager

A Next.js course project for browsing and submitting meetups. The home page lists meetups, each listing has a detail page, and `/new-meetup` submits a title, address, image URL, and description to `POST /api/new-meetup`.

## Local setup status

The project uses Node.js, npm, and MongoDB. `package.json` defines `npm run dev` for development, `npm run build` for a production build, and `npm start` to serve that build.

This checkout is not ready to run against your own database: the server code hard-codes its MongoDB connection settings and does not read a connection string from the environment. Before running or building the app, configure the code to use a database you control. Both page generation and meetup submission depend on the `meetups` collection.
