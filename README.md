# Integrating With HubSpot I: Foundations Practicum

A Node.js and Express application for managing **Plants** in a HubSpot custom object. The application retrieves plant records from the HubSpot CRM API and provides a Pug form for creating new records.

**Author:** kirtikumar vasani

**HubSpot custom objects:** https://app.hubspot.com/contacts/52303273/objects/2-75526876/views/all/list

## Features

- Lists plants stored in the HubSpot custom object
- Displays plant name, leaf color, and plant type
- Provides a form for adding plants
- Uses Axios to communicate with the HubSpot CRM API
- Loads credentials securely from environment variables

## Technologies

- Node.js
- Express
- Pug
- Axios
- dotenv

## Custom Object Properties

The HubSpot custom object uses these properties:

| Property | Field Name | Value Type |
|---|---|---|
| Plant Name | `plant_name` | Text |
| Leaf Color | `leaf_color` | Text |
| Plant Type | `type` | Text |

## Prerequisites

- Node.js and npm
- A HubSpot developer test account
- A HubSpot private app with read and write access to the custom object

## Setup

1. Clone the repository and enter the project directory:

   ```bash
   git clone <repository-url>
   cd kirtikumar-vasani-iwh-i-practicum
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Create a `.env` file in the project root:

   ```env
   HUBSPOT_PRIVATE_APP_ACCESS=your_private_app_access_token
   CUSTOM_OBJECT_TYPE_ID=your_custom_object_type_id
   ```

4. Start the application:

   ```bash
   node index.js
   ```

5. Visit http://localhost:3000.

## Routes

| Method | Route | Description |
|---|---|---|
| `GET` | `/` | Retrieves and displays plant records |
| `GET` | `/update-cobj` | Displays the form for adding a plant |
| `POST` | `/update-cobj` | Creates a plant record and redirects to the homepage |

## Security

Never commit `.env` or your HubSpot private app access token to GitHub. The `.env` file is already included in `.gitignore`.
