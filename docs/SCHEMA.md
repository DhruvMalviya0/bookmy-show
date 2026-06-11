# Database Schema Design (`SCHEMA.md`)

Below is the complete production DDL for the ShowTime relational database system, utilizing PostgreSQL.

```sql
-- Enable extension for generation of standard UUID v4 keys
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- =========================================================================
-- 1. VENUES TABLE
-- =========================================================================
CREATE TABLE venues (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    city VARCHAR(100) NOT NULL,
    capacity INT NOT NULL CHECK (capacity > 0),
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);

-- =========================================================================
-- 2. USERS TABLE
-- =========================================================================
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    email VARCHAR(255) UNIQUE NOT NULL,
    phone VARCHAR(20) UNIQUE NOT NULL,
    name VARCHAR(100) NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);

-- =========================================================================
-- 3. EVENTS TABLE
-- =========================================================================
CREATE TYPE event_status AS ENUM ('upcoming', 'on_sale', 'sold_out', 'cancelled');

CREATE TABLE events (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL,
    venue_id INT NOT NULL REFERENCES venues(id) ON DELETE RESTRICT,
    start_time TIMESTAMP WITH TIME ZONE NOT NULL,
    status event_status DEFAULT 'upcoming' NOT NULL,
    total_seat_count INT NOT NULL CHECK (total_seat_count > 0),
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);

-- =========================================================================
-- 4. SEATS TABLE
-- =========================================================================
CREATE TYPE seat_status AS ENUM ('available', 'held', 'booked');

CREATE TABLE seats (
    id SERIAL PRIMARY KEY,
    event_id INT NOT NULL REFERENCES events(id) ON DELETE CASCADE,
    section VARCHAR(50) NOT NULL,
    row_name VARCHAR(10) NOT NULL,
    seat_number INT NOT NULL,
    price DECIMAL(10, 2) NOT NULL CHECK (price > 0.00),
    category VARCHAR(50) NOT NULL, -- e.g., 'VIP', 'Premium', 'General'
    status seat_status DEFAULT 'available' NOT NULL,
    held_until TIMESTAMP WITH TIME ZONE NULL,
    held_by UUID REFERENCES users(id) ON DELETE SET NULL,
    version INT DEFAULT 0 NOT NULL,
    CONSTRAINT unique_event_seat UNIQUE (event_id, section, row_name, seat_number)
);

-- =========================================================================
-- 5. BOOKINGS TABLE
-- =========================================================================
CREATE TYPE booking_status AS ENUM ('pending', 'confirmed', 'failed', 'refunded');

CREATE TABLE bookings (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
    event_id INT NOT NULL REFERENCES events(id) ON DELETE RESTRICT,
    status booking_status DEFAULT 'pending' NOT NULL,
    total_amount DECIMAL(10, 2) NOT NULL CHECK (total_amount >= 0.00),
    payment_reference VARCHAR(255) UNIQUE NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL,
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP NOT NULL
);

-- =========================================================================
-- 6. BOOKING_SEATS JUNCTION TABLE (Normalized Structure)
-- =========================================================================
CREATE TABLE booking_seats (
    booking_id UUID NOT NULL REFERENCES bookings(id) ON DELETE CASCADE,
    seat_id INT NOT NULL REFERENCES seats(id) ON DELETE RESTRICT,
    PRIMARY KEY (booking_id, seat_id)
);

-- =========================================================================
-- PERFORMANCE ENHANCEMENT INDEXES
-- =========================================================================
-- Critical index for checking seat states under high concurrency
CREATE INDEX idx_seats_event_status ON seats(event_id, status);

-- Index for retrieving user purchase historical records
CREATE INDEX idx_bookings_user ON bookings(user_id, created_at DESC);

-- Partial index optimizing background cron cleanup execution for active records
CREATE UNIQUE INDEX idx_bookings_pending_partial ON bookings(id) WHERE status IN ('pending', 'failed');