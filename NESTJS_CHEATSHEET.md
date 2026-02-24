# NestJS Quick Reference Cheat Sheet

## CLI Commands

```bash
# Generate a full CRUD resource (module + controller + service + DTOs)
npx nest g resource drivers        # select "REST API" when prompted

# Generate individual pieces
npx nest g module drivers
npx nest g controller drivers
npx nest g service drivers

# Prisma commands
npx prisma migrate dev --name <name>   # Create + apply migration
npx prisma generate                     # Regenerate client after schema change
npx prisma studio                       # Visual DB browser (http://localhost:5555)
```

---

## Controller Decorators

```typescript
import {
  Controller, Get, Post, Patch, Delete,
  Param, Body, Query, HttpCode, HttpStatus,
  ParseIntPipe, NotFoundException,
} from '@nestjs/common';

@Controller('drivers')
export class DriversController {
  constructor(private readonly driversService: DriversService) {}

  @Post()
  create(@Body() createDriverDto: CreateDriverDto) {
    return this.driversService.create(createDriverDto);
  }

  @Get()
  findAll(@Query('status') status?: string) {
    return this.driversService.findAll(status);
  }

  @Get(':id')
  findOne(@Param('id', ParseIntPipe) id: number) {
    return this.driversService.findOne(id);
  }

  @Patch(':id')
  update(
    @Param('id', ParseIntPipe) id: number,
    @Body() updateDriverDto: UpdateDriverDto,
  ) {
    return this.driversService.update(id, updateDriverDto);
  }

  @Delete(':id')
  @HttpCode(HttpStatus.NO_CONTENT)
  remove(@Param('id', ParseIntPipe) id: number) {
    return this.driversService.remove(id);
  }
}
```

---

## DTO Validation Decorators (class-validator)

```typescript
import {
  IsString, IsNotEmpty, IsOptional, IsEnum, IsInt,
  IsBoolean, IsNumber, IsPositive, Min, Max,
  MinLength, MaxLength, IsEmail, IsDateString,
} from 'class-validator';

export class CreateDriverDto {
  @IsString()
  @IsNotEmpty()
  firstName: string;

  @IsString()
  @IsNotEmpty()
  lastName: string;

  @IsEmail()
  email: string;

  @IsString()
  @IsOptional()
  phone?: string;

  @IsString()
  @IsNotEmpty()
  licenseNumber: string;

  @IsEnum(DriverStatus)
  @IsOptional()
  status?: DriverStatus;

  @IsNumber()
  @IsPositive()
  @IsOptional()
  weight?: number;

  @IsDateString()
  @IsOptional()
  scheduledDate?: string;
}
```

---

## Update DTO Pattern

```typescript
import { PartialType } from '@nestjs/mapped-types';
import { CreateDriverDto } from './create-driver.dto';

// All fields from CreateDriverDto become optional
export class UpdateDriverDto extends PartialType(CreateDriverDto) {}
```

---

## Service Pattern with Prisma

```typescript
import { Injectable, NotFoundException, ConflictException } from '@nestjs/common';
import { PrismaService } from '../prisma';
import { CreateDriverDto } from './dto/create-driver.dto';
import { UpdateDriverDto } from './dto/update-driver.dto';

@Injectable()
export class DriversService {
  constructor(private prisma: PrismaService) {}

  create(dto: CreateDriverDto) {
    return this.prisma.driver.create({ data: dto });
  }

  findAll(status?: string) {
    const where = status ? { status } : {};
    return this.prisma.driver.findMany({ where });
  }

  async findOne(id: number) {
    const driver = await this.prisma.driver.findUnique({ where: { id } });
    if (!driver) throw new NotFoundException(`Driver #${id} not found`);
    return driver;
  }

  async update(id: number, dto: UpdateDriverDto) {
    await this.findOne(id);
    return this.prisma.driver.update({ where: { id }, data: dto });
  }

  async remove(id: number) {
    await this.findOne(id);
    return this.prisma.driver.delete({ where: { id } });
  }
}
```

---

## Module Registration

```typescript
// src/drivers/drivers.module.ts
import { Module } from '@nestjs/common';
import { DriversController } from './drivers.controller';
import { DriversService } from './drivers.service';

@Module({
  controllers: [DriversController],
  providers: [DriversService],
})
export class DriversModule {}
```

Then add to AppModule:
```typescript
// src/app.module.ts
@Module({
  imports: [PrismaModule, DriversModule],  // <-- add here
  controllers: [AppController],
  providers: [AppService],
})
export class AppModule {}
```

---

## Common HTTP Exceptions

```typescript
import {
  NotFoundException,           // 404 — resource not found
  BadRequestException,        // 400 — invalid input
  ConflictException,          // 409 — duplicate unique field
  ForbiddenException,         // 403 — not allowed
  UnauthorizedException,      // 401 — not authenticated
} from '@nestjs/common';

throw new NotFoundException('Driver not found');
throw new BadRequestException('Invalid status value');
throw new ConflictException('A driver with this license already exists');
```

---

## Prisma Schema Quick Reference

```prisma
model Driver {
  id            Int      @id @default(autoincrement())
  firstName     String
  lastName      String
  email         String   @unique
  phone         String?                          // nullable
  licenseNumber String   @unique
  status        String   @default("AVAILABLE")
  createdAt     DateTime @default(now())
  updatedAt     DateTime @updatedAt

  // One-to-many: a driver has many shipments
  shipments     Shipment[]
}

model Shipment {
  id        Int      @id @default(autoincrement())
  origin    String
  dest      String
  status    String   @default("REQUESTED")

  driver    Driver?  @relation(fields: [driverId], references: [id])
  driverId  Int?

  @@index([status])
  @@index([driverId])
}
```

---

## Prisma Query Patterns

```typescript
// Find with relations
this.prisma.driver.findMany({
  include: { shipments: true },
});

// Filter + sort + paginate
this.prisma.shipment.findMany({
  where: {
    status: 'IN_TRANSIT',
    driverId: 5,
  },
  orderBy: { createdAt: 'desc' },
  skip: 0,
  take: 10,
});

// Count
this.prisma.driver.count({ where: { status: 'AVAILABLE' } });

// Handle unique constraint errors
try {
  return await this.prisma.driver.create({ data: dto });
} catch (error) {
  if (error.code === 'P2002') {
    throw new ConflictException(
      `A driver with this ${error.meta.target[0]} already exists`,
    );
  }
  throw error;
}
```

---

## Enum Pattern (SQLite doesn't support native enums)

```typescript
// src/drivers/enums/driver-status.enum.ts
export enum DriverStatus {
  AVAILABLE = 'AVAILABLE',
  ON_ROUTE = 'ON_ROUTE',
  OFF_DUTY = 'OFF_DUTY',
  ON_LEAVE = 'ON_LEAVE',
}
```

In Prisma schema: use `String @default("AVAILABLE")`
In DTOs: use `@IsEnum(DriverStatus)`

---

## Testing with curl

```bash
# Create
curl -X POST http://localhost:3000/drivers \
  -H "Content-Type: application/json" \
  -d '{"firstName":"John","lastName":"Doe","email":"john@example.com","licenseNumber":"CDL-12345"}'

# List all
curl http://localhost:3000/drivers

# Filter by status
curl "http://localhost:3000/drivers?status=AVAILABLE"

# Get one
curl http://localhost:3000/drivers/1

# Update
curl -X PATCH http://localhost:3000/drivers/1 \
  -H "Content-Type: application/json" \
  -d '{"status":"ON_ROUTE"}'

# Delete
curl -X DELETE http://localhost:3000/drivers/1
```

---

## Quick Setup for Each Exercise

```bash
# 1. Edit prisma/schema.prisma with your models
# 2. Create + apply migration
npx prisma migrate dev --name init

# 3. Generate the resource scaffold
npx nest g resource <name>
# Select: REST API, Generate CRUD: Yes

# 4. Start the dev server
npm run start:dev
```
