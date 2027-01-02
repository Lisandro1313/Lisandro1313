# Lisandro Etcheverry

**Full stack developer.** I work remotely with product teams in the US and Canada. I build Stripe billing, integrations and backends with NestJS and PostgreSQL, and interfaces with React and Next.js. On a US services marketplace I've merged 365 pull requests and reviewed 610+ from teammates.

[Portfolio and CV](https://portfolio-lisandro-six.vercel.app/) · [LinkedIn](https://www.linkedin.com/in/lisandro-etcheverry1/) · [lism.etcheverry@gmail.com](mailto:lism.etcheverry@gmail.com)

## Main projects

### SIGAM

<img src="https://raw.githubusercontent.com/Lisandro1313/portfolio-lisandro/main/img/sigam-warehouses.webp" alt="SIGAM warehouse board, with deliveries per month and overdue notes" width="100%">

Runs food deliveries to community kitchens from start to finish: stock in two warehouses, schedules, delivery notes, drivers, reports and an audit log. Confirming a delivery claims it first and takes stock only if there is enough, so two clicks can't move it twice ([read the case](https://portfolio-lisandro-six.vercel.app/double-click.html)).

1,400+ commits · 150 data models · 2,300+ backend tests · `NestJS` `PostgreSQL` `Prisma` `React`

<img src="https://raw.githubusercontent.com/Lisandro1313/portfolio-lisandro/main/img/sigam-schedule-detail.webp" alt="SIGAM weekly delivery schedule" width="49%"> <img src="https://raw.githubusercontent.com/Lisandro1313/portfolio-lisandro/main/img/sigam-stock-detail.webp" alt="SIGAM stock screen with low stock alerts" width="49%">

<sub>Private code. The screenshots use made-up data.</sub>

### Zombie survival game

<img src="https://raw.githubusercontent.com/Lisandro1313/portfolio-lisandro/main/img/zombie-house.webp" alt="Inside of a house in the zombie game, seen from above" width="100%">

3D survival set in Argentina, solo or co-op: looting, crafting, building, and neighbors with their own routines. The simulation runs separately from what you see on screen, so it can be tested without opening the game.

1,800+ commits · 480+ test scripts · `Godot` `GDScript` `Blender`

<img src="https://raw.githubusercontent.com/Lisandro1313/portfolio-lisandro/main/img/zombie-street.webp" alt="A neighborhood street with a bus in the zombie game" width="49%"> <img src="https://raw.githubusercontent.com/Lisandro1313/portfolio-lisandro/main/img/zombie-inventory.webp" alt="Inventory and shop receipt in the zombie game" width="49%">

<sub>Private code, in development.</sub>

### [CatDog](https://github.com/Lisandro1313/catdog-bookings)

<img src="https://raw.githubusercontent.com/Lisandro1313/portfolio-lisandro/main/img/catdog-night.webp" alt="CatDog guest list at the door, with seats, allergies and who has arrived" width="100%">

Website and admin panel for a house that hosts 15-seat dinners. Guests book, pay, get their confirmation and pick a seat. It also has a waiting list, automatic emails and board games for the night of the dinner.

200+ commits · `Next.js` `PostgreSQL` `Prisma` `Mercado Pago`

<img src="https://raw.githubusercontent.com/Lisandro1313/portfolio-lisandro/main/img/catdog-plan.webp" alt="CatDog seating plan for the kitchen" width="49%"> <img src="https://raw.githubusercontent.com/Lisandro1313/portfolio-lisandro/main/img/catdog-seats.webp" alt="CatDog page where a guest picks a seat" width="49%">

<sub>Public copy without business data. The screenshots use made-up data.</sub>

## Problems I've solved for clients

This code is private too, so here's what was going wrong and what I did:

- **Payment events that arrive late, twice or out of order.** I built Stripe subscription billing that doesn't rely on event order.
- **Two processes touching the same record.** I removed race conditions with PostgreSQL locks, tested against a real database.
- **Two people buying the same unit.** I moved amount checks to the server and made sure only one buyer can hold a unit.
- **Inventory that doesn't match the CRM.** I fixed syncing with Zoho, Pipedrive, Yardi, HubSpot and Salesforce.
- **Migrations that break when merged.** I added checks that build the database from scratch on every pull request.

## More projects

| | |
|---|---|
| <img src="https://raw.githubusercontent.com/Lisandro1313/portfolio-lisandro/main/img/basas.webp" alt="Basas Online table in the middle of a hand" width="100%"><br>**[Basas Online](https://github.com/Lisandro1313/basas-online)** ([play against bots](https://basas-online.vercel.app/practica), [read the case](https://portfolio-lisandro-six.vercel.app/basas.html))<br>Real-time multiplayer card game. The server validates every move and never sends other players' cards.<br>`Next.js` `TypeScript` `Firebase` | <img src="https://raw.githubusercontent.com/Lisandro1313/portfolio-lisandro/main/img/workflowai.webp" alt="Meeting notes next to the tasks WorkflowAI found in them" width="100%"><br>**[WorkflowAI](https://github.com/Lisandro1313/workflowai)**<br>Turns meeting notes into tasks, and a person approves each one. Accuracy is measured on labeled notes. Text rules by default, or an AI model.<br>`Next.js` `TypeScript` `Zod` |
| <img src="https://raw.githubusercontent.com/Lisandro1313/portfolio-lisandro/main/img/zombolito.webp" alt="Zombolito cover" width="100%"><br>**Zombolito** ([play](https://zombolito.vercel.app))<br>Browser game with waves of zombies and creatures from Argentine folklore, solo or online co-op.<br>`JavaScript` `Canvas` `WebRTC` | <img src="https://raw.githubusercontent.com/Lisandro1313/portfolio-lisandro/main/img/school.webp" alt="Student dashboard" width="100%"><br>**Online school**<br>Courses, live classes, quizzes and certificates. Payments are confirmed with Mercado Pago before the student gets access.<br>`React` `Node.js` `Socket.IO` |
| <img src="https://raw.githubusercontent.com/Lisandro1313/portfolio-lisandro/main/img/hr.webp" alt="HR dashboard" width="100%"><br>**HR system**<br>Employee files, leave requests and a log of every change. Each person only sees the companies assigned to them.<br>`Node.js` `Express` `PostgreSQL` | <img src="https://raw.githubusercontent.com/Lisandro1313/portfolio-lisandro/main/img/misfinanzas.webp" alt="Mis Finanzas dashboard" width="100%"><br>**Mis Finanzas**<br>Shows how much of your money is really free to spend. Balances are calculated from every transaction, never stored. 112 tests.<br>`Next.js` `PostgreSQL` `Prisma` |

## Code to read and try

- **[Reservation Payments](https://github.com/Lisandro1313/reservation-payments)**: 50 people reserve the same unit at once and only one gets it. A study example with 47 tests against a real database.
- **[Labor Calculators](https://github.com/Lisandro1313/calculadora-aguinaldo)** ([try it](https://calculadora-aguinaldo.vercel.app)): Argentine labor law, with tests for the edge cases.

Available now. Open to full stack or backend roles and contract work, remote (UTC-3) or hybrid in Buenos Aires.

<details>
<summary><b>En español</b></summary>
<br>

**Desarrollador full stack.** Trabajo en remoto con equipos de producto de Estados Unidos y Canadá. Hago cobros con Stripe, integraciones y backends con NestJS y PostgreSQL, y pantallas con React y Next.js.

**A lo que más tiempo le dediqué**

- **SIGAM:** maneja de punta a punta la entrega de alimentos a comedores, con stock, cronogramas, remitos, choferes y reportes.
- **Juego de supervivencia zombie:** en 3D, ambientado en Argentina, solo o con amigos. En desarrollo.
- **CatDog:** reservas, pagos y panel de administración de una casa que hace cenas para 15 personas.

**Problemas que resolví para clientes**

- **Avisos de pago que llegan tarde, repetidos o desordenados.** Desarrollé la facturación por suscripción con Stripe sin depender del orden en que llega cada aviso.
- **Dos procesos que tocan el mismo registro a la vez.** Eliminé las condiciones de carrera con bloqueos de PostgreSQL, y las cubrí con tests sobre una base real.
- **Dos personas que quieren comprar la misma unidad.** Pasé al servidor el control de los montos y me aseguré de que solo una persona pueda reservar cada unidad.
- **Inventario que no coincide con el CRM.** Corregí la sincronización con Zoho, Pipedrive, Yardi, HubSpot y Salesforce.
- **Migraciones que se rompen al unir el trabajo de todos.** Sumé controles que construyen la base desde cero en cada pull request.

</details>
