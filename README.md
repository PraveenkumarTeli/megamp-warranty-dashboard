# Battery Warranty Claims Dashboard

A simple, responsive dashboard for viewing and managing battery warranty claims.

## Features

- Displays the total number of claims.
- Shows claim counts by status: New, Inspection, Approved, and Rejected.
- Search claims by claim number or serial number.
- Filter claims by status.
- Move claims from New to Inspection.
- Approve or reject claims after inspection.
- Supports light and dark color schemes.
- Includes sample claim data for demonstration.

## Claim Workflow

The dashboard follows this claim lifecycle:

1. **New** – A warranty claim is registered.
2. **Inspection** – The claim is being inspected.
3. **Approved** – The claim is approved after inspection.
4. **Rejected** – The claim is rejected after inspection.

Claims in the Approved or Rejected state are marked as closed.

## Technologies Used

- HTML
- CSS
- JavaScript

## Running the Project

1. Clone or download this repository.
2. Open the project folder.
3. Open `index.html` in a web browser.

No backend server or database setup is required for the current demo.

## Data Note

The dashboard currently uses sample data stored in JavaScript. Changes to claim status are made in the browser and are not saved permanently or connected to a database.

## Project Purpose

This project demonstrates a basic warranty claim dashboard interface, including status tracking, search, filtering, and simple workflow actions.
