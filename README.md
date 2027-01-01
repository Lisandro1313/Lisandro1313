# Lisandro Etcheverry

**Full stack developer.** I work remotely with product teams in the US and Canada. I build Stripe billing, integrations and backends with NestJS and PostgreSQL, and interfaces with React and Next.js.

[Portfolio and CV](https://portfolio-lisandro-six.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/lisandro-etcheverry1/) · [lism.etcheverry@gmail.com](mailto:lism.etcheverry@gmail.com)

## Problems I've had to solve

Most of my code is private, so here's what was going wrong and what I did:

- **Payment events that arrive late, twice or out of order.** I built Stripe subscription billing that doesn't rely on event order.
- **Two processes touching the same record.** I removed race conditions with PostgreSQL locks, tested against a real database.
- **Two people buying the same unit.** I moved amount checks to the server and made sure only one buyer can hold a unit.
- **Inventory that doesn't match the CRM.** I fixed syncing with Zoho, Pipedrive, Yardi, HubSpot and Salesforce.
- **Migrations that break when merged.** I added checks that build the database from scratch on every pull request.

## Code to read and try

**[Reservation Payments](https://github.com/Lisandro1313/reservation-payments)**: 50 people reserve the same unit at once and only one gets it, even when payment events repeat or arrive late. A study example with 44 tests against a real database. `NestJS` `PostgreSQL` `Docker`

| | |
|---|---|
| <img src="https://raw.githubusercontent.com/Lisandro1313/portfolio-lisandro/main/img/basas.webp" alt="Basas Online table" width="380"><br>**[Basas Online](https://github.com/Lisandro1313/basas-online)** · [play](https://basas-online.vercel.app/practica)<br>Real-time multiplayer card game. The server validates every move.<br>`Next.js` `TypeScript` `Firebase` | <img src="https://raw.githubusercontent.com/Lisandro1313/portfolio-lisandro/main/img/penales.webp" alt="A match in Penales Mundial 2026" width="380"><br>**[Penales Mundial 2026](https://github.com/Lisandro1313/penales-mundial)** · [play](https://penales-mundial.vercel.app)<br>Penalty shootouts: 32 teams, groups and knockouts, no game engine.<br>`JavaScript` `Canvas` |
| <img src="https://raw.githubusercontent.com/Lisandro1313/portfolio-lisandro/main/img/calculadoras.webp" alt="Labor calculators" width="380"><br>**[Labor Calculators](https://github.com/Lisandro1313/calculadora-aguinaldo)** · [try it](https://calculadora-aguinaldo.vercel.app)<br>Argentine labor law calculators, with tests for the edge cases.<br>`Next.js` `TypeScript` | <img src="https://raw.githubusercontent.com/Lisandro1313/portfolio-lisandro/main/img/marina.webp" alt="Marina store" width="380"><br>**[Marina](https://github.com/Lisandro1313/marina)**<br>Online store. Prices and stock are checked on the server.<br>`Next.js` `MongoDB` |

Also: [Small Business Ledger](https://github.com/Lisandro1313/frontend-finanzas) (sales and expenses, two APIs and a web app), [CrimeGrid](https://github.com/Lisandro1313/CrimeGrid) (logic puzzles, each proven to have a single solution) and [Turnero](https://github.com/Lisandro1313/turneroMunicipal) (real-time visitor queue).

Open to full stack or backend roles and contract work, remote (UTC-3) or hybrid in Buenos Aires.

<details>
<summary><b>En español</b></summary>
<br>

**Desarrollador full stack.** Trabajo en remoto con equipos de producto de Estados Unidos y Canadá. Hago cobros con Stripe, integraciones y backends con NestJS y PostgreSQL, y pantallas con React y Next.js.

Casi todo mi trabajo está en repos privados, así que cuento qué pasaba y qué hice.

- **Avisos de pago que llegan tarde, repetidos o desordenados.** Desarrollé la facturación por suscripción con Stripe sin depender del orden en que llega cada aviso.
- **Dos procesos que tocan el mismo registro a la vez.** Eliminé las condiciones de carrera con bloqueos de PostgreSQL, y las cubrí con tests sobre una base real.
- **Dos personas que quieren comprar la misma unidad.** Pasé al servidor el control de los montos y me aseguré de que solo una persona pueda reservar cada unidad.
- **Inventario que no coincide con el CRM.** Corregí la sincronización con Zoho, Pipedrive, Yardi, HubSpot y Salesforce.
- **Migraciones que se rompen al unir el trabajo de todos.** Sumé controles que construyen la base desde cero en cada pull request.

</details>
