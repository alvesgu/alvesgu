# Gustavo Alves Mancilla

GIS Developer | PostGIS · PostgreSQL · PHP · JavaScript · GCP

## About

I build and maintain geospatial platforms, spatial databases and cloud infrastructure. 14+ years of experience, mostly in environmental monitoring and irrigated agriculture in Brazil. I work across the full stack in small teams where one person does everything: infrastructure, database, backend, frontend and the modelling of data collection. In recent work I also use AI-assisted development (Claude Code) for frontend, backend and infrastructure tasks.

🌱 I'm currently learning Python for geospatial analysis.

## Main work

Newest first.

- **GeoChapada** (Grupo Semente, 2026): geospatial data portal at [mapa.geochapada.com.br](https://mapa.geochapada.com.br) for a climate and wildfire project in Chapada dos Guimarães, Mato Grosso, supporting the municipal environmental council. GeoNode, GeoServer and PostGIS in Docker, ODK Central for field collection and daily jobs that pull state licensing and water use data.
- **SIHUB** (IMAFIR, 2022 to 2026): the water resources platform at [sihub.imafir.org.br](https://sihub.imafir.org.br/), from a project funded by the Mato Grosso state government. My main parts:
  - **GeoCatálogo:** IMAFIR's GeoNode and GeoServer data catalog, with 60+ datasets and 25 maps, ISO 19115 metadata and WMS and WFS services.
  - **SPIMRH:** IoT platform that receives river level, groundwater level, water extraction, climate and rainfall data from 3 monitored microbasins. I maintained and extended it, and I built its telemetry backend alone: a Mosquitto MQTT broker plus a PHP and PostgreSQL API.
  - **IMAFIR GeoPortal:** a version of the open-source [GeoLibre](https://github.com/opengeos/GeoLibre) web GIS with a self-hosted backend I built (Fastify, PostgreSQL, Docker) for accounts, roles, saved projects and layers, connected to IMAFIR's GeoServer and GeoNode.
- **APROFIR pivot survey platform** (APROFIR and IMAFIR, 2021 to 2026): built from scratch in PHP and PostgreSQL to answer how many center pivots exist in Mato Grosso, who owns them, whether they are licensed and what area they cover. The dataset counts over 1,800 pivots and about 222,000 hectares, and it underpinned the state-funded project that produced SIHUB.
- **Vigente** (2019 to 2020): project manager at a geospatial startup. I turned the founder's vision into requirements, coordinated a small team and delivered the Leaflet map layer of a product built in C# with a senior developer.
- **INCRA RADIS and RAPATRA** (Genesis Engenharia, 2016 to 2019): systems for federal surveys of agrarian reform settlements, built around offline ODK data collection with PHP, PostGIS and Leaflet. For RAPATRA I delivered the whole solution alone: 75 settlements in 34 municipalities, 13,000+ families and 1.4 million hectares mapped.
- **MT Integrado** (Planservi/Sondotécnica consortium, 2013 to 2014): Mato Grosso's state roads program. Offline ODK data collection with 13,000+ submissions, AWS servers, PostgreSQL and MS SQL Server databases and map production in ArcMap.

## Side projects

- **[Maguari](https://github.com/alvesgu/maguari):** self-hosted monitor for Ubuntu instances on Google Compute Engine across several GCP projects, with a daily dashboard, email alerts and automatic recovery. PHP and SQLite, designed with Domain-Driven Design. In development.
- **Health Bars** ([GitHub](https://github.com/alvesgu/Health-Bars) · [Nexus Mods](https://www.nexusmods.com/stardewvalley/mods/48140)): Stardew Valley mod that draws customizable health bars above the player and every visible monster.
- **Polyculture Tracker** ([GitHub](https://github.com/alvesgu/stardew-polyculture-tracker) · [Nexus Mods](https://www.nexusmods.com/stardewvalley/mods/49018)): Stardew Valley mod that marks which of the 28 Polyculture crops you have already shipped 15 times.

Both mods are written in C# on SMAPI, built with AI-assisted development and customizable through an in-game menu.

## Tech

PHP · JavaScript · SQL · PostgreSQL · PostGIS · GeoServer · GeoNode · QGIS · Leaflet · MapLibre GL JS · OpenDataKit · GCP · AWS · Linux · Nginx · Apache · Docker · MQTT · Git

## Contact

- [LinkedIn](https://www.linkedin.com/in/gustavo-alves-mancilla/)
- Open to international remote and local hybrid opportunities
