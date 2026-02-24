# Interview Practice Exercises — Trucking Company Domain

These exercises simulate the interview format: you receive high-level requirements,
break them down, ask clarifying questions, and implement a working REST API.

**Time target:** 45-60 minutes per exercise.

---

## How to Use

### Round 1 — Warm-up (Learning Mode)
- Use the cheat sheet freely
- Ask Claude for help when stuck
- Focus on learning the NestJS patterns
- Feedback will be detailed and educational

### Round 2 — Practice (Building Confidence)
- Try to reference the cheat sheet less
- Claude gives hints only when you're stuck for 2+ minutes
- Graded, but the goal is improvement

### Round 3 — Trial Run (Interview Simulation)
- No cheat sheet, no hints
- Claude only answers "interviewer" clarifying questions
- Full grading rubric applied
- This simulates the real interview

---

## Grading Rubric (Applied After Each Round)

| Category | Weight | What's Evaluated |
|---|---|---|
| **Requirements Breakdown** | 20% | Did you ask good clarifying questions? Did you scope appropriately for the time? |
| **Data Modeling** | 20% | Prisma schema design — relationships, types, defaults, constraints |
| **API Design** | 20% | RESTful conventions, HTTP methods, status codes, endpoint naming |
| **Implementation Quality** | 20% | Validation, error handling, service logic, TypeScript usage |
| **Working Product** | 20% | Does it run? Can you demo CRUD with curl? |

**Grade Scale:** A (90-100), B (80-89), C (70-79), D (60-69), F (<60)

---

## Exercise 1: Driver Management API (Round 1 — Warm-up)

**The Prompt (as the interviewer would say it):**

> "We're a regional trucking company and we need to keep track of our drivers
> and their current status. Can you build a REST API for that?"

That's it. Break it down.

<details>
<summary>Clarifying questions you should practice asking</summary>

- What information do we need to store about each driver? (name, license number, phone, email?)
- What are the possible driver statuses? (available, on-route, off-duty, on-leave?)
- Do we need to track CDL (Commercial Driver's License) type or expiration?
- Should we support filtering drivers by status?
- Do drivers belong to a specific terminal/location?
- Is there any soft-delete requirement or do we hard-delete?
</details>

<details>
<summary>Suggested scope for 45 minutes</summary>

**Data model:**
- Driver: id, firstName, lastName, email (unique), phone, licenseNumber (unique), licenseExpiry, status (AVAILABLE/ON_ROUTE/OFF_DUTY/ON_LEAVE), createdAt, updatedAt

**Endpoints:**
- `POST /drivers` — Create a new driver
- `GET /drivers` — List all drivers (with optional `?status=` filter)
- `GET /drivers/:id` — Get a single driver
- `PATCH /drivers/:id` — Update a driver
- `DELETE /drivers/:id` — Remove a driver

**Validation:**
- Email is valid and unique
- License number is required and unique
- Status must be a valid enum value
- Name fields are required
</details>

### Workflow
```
1. Ask clarifying questions
2. Edit prisma/schema.prisma — add your Driver model
3. npx prisma migrate dev --name add-drivers
4. npx nest g resource drivers (select REST API)
5. Implement DTOs with validation decorators
6. Implement service with Prisma CRUD
7. Test with curl
```

---

## Exercise 2: Fleet / Vehicle Management API (Round 2 — Practice)

**The Prompt:**

> "We need a system to manage our truck fleet. We want to track our vehicles
> and their maintenance schedules. Trucks break down and we need to stay on
> top of when things need servicing."

Break it down.

<details>
<summary>Clarifying questions you should practice asking</summary>

- What vehicle information do we track? (VIN, make, model, year, plate number?)
- What does the maintenance schedule look like? (mileage-based? time-based? both?)
- Do we need to track maintenance history (completed services) or just upcoming?
- What are the vehicle statuses? (active, in-maintenance, retired?)
- Is there a relationship between vehicles and drivers?
- Do we need alerts for overdue maintenance?
</details>

<details>
<summary>Suggested scope for 45 minutes</summary>

**Data models:**
- Vehicle: id, vin (unique), make, model, year, plateNumber, mileage, status (ACTIVE/IN_MAINTENANCE/RETIRED), createdAt, updatedAt
- MaintenanceRecord: id, vehicleId (FK), type (OIL_CHANGE/TIRE_ROTATION/BRAKE_SERVICE/INSPECTION/OTHER), description, scheduledDate, completedDate (nullable), mileageAtService, cost (nullable), createdAt

**Endpoints:**
- Full CRUD for vehicles
- `GET /vehicles?status=ACTIVE` — filter by status
- `POST /vehicles/:id/maintenance` — add maintenance record
- `GET /vehicles/:id/maintenance` — list maintenance for a vehicle
- `PATCH /maintenance/:id` — update a maintenance record (e.g., mark completed)
- `GET /maintenance/upcoming` — list upcoming/overdue maintenance

**Key challenges:**
- One-to-many relationship (Vehicle → MaintenanceRecords)
- Nested resource routing
- Date handling and filtering
</details>

### Workflow
```
1. Ask clarifying questions
2. Edit prisma/schema.prisma — add Vehicle and MaintenanceRecord models
3. npx prisma migrate dev --name add-fleet
4. npx nest g resource vehicles
5. Implement both resources with relationship handling
6. Test the full flow with curl
```

---

## Exercise 3: Shipment / Load Management API (Round 3 — Trial Run)

**The Prompt:**

> "We need to manage loads. Customers request shipments, we assign them to
> drivers and trucks, and need to track delivery status. Build the API."

That's all you get. This is the full interview simulation.

<details>
<summary>DO NOT PEEK — Save for the trial run</summary>

**Clarifying questions:**
- What info does a shipment have? (origin, destination, weight, customer info?)
- What are the shipment statuses? (requested, assigned, in-transit, delivered, cancelled?)
- Can a shipment be reassigned to a different driver/truck?
- Do we need pickup and delivery windows (dates/times)?
- What customer information do we store?
- Should we track the assignment history?

**Suggested scope:**
- Customer: id, name, email, phone
- Shipment: id, customerId (FK), driverId (FK, nullable), vehicleId (FK, nullable), origin, destination, weight, status (REQUESTED/ASSIGNED/PICKED_UP/IN_TRANSIT/DELIVERED/CANCELLED), pickupDate, deliveryDate (nullable), notes, createdAt, updatedAt

**Endpoints:**
- Customer CRUD
- Shipment CRUD
- `POST /shipments/:id/assign` — assign driver + vehicle
- `PATCH /shipments/:id/status` — update status with validation (e.g., can't go from DELIVERED back to REQUESTED)
- `GET /shipments?status=IN_TRANSIT` — filter by status
- `GET /shipments?customerId=1` — filter by customer
- `GET /drivers/:id/shipments` — get shipments for a driver

**Key challenges:**
- Multiple relationships (Customer, Driver, Vehicle all related to Shipment)
- Status transition validation
- Query filtering across multiple dimensions
- This is the hardest exercise — tests architectural thinking
</details>

---

## Between Rounds: Reset

After each exercise, reset to the clean scaffold:
```bash
git checkout -- .
git clean -fd
npm install
npx prisma generate
```

This gives you a fresh start for the next round.

---

## Tips for the Real Interview

1. **Talk out loud** — explain your thinking as you code
2. **Ask questions first** — don't jump straight to coding. 2-3 good clarifying questions show senior-level thinking
3. **Start with the data model** — get agreement on the schema before writing code
4. **Get something working fast** — a basic CRUD that runs > a perfect API that doesn't compile
5. **Add polish after it works** — validation, error handling, filtering come after the happy path works
6. **Use the NestJS CLI** — `nest g resource` saves significant time
7. **Don't memorize** — it's fine to look things up. Knowing what to look for matters more than memorizing decorators
