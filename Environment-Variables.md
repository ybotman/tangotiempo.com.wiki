# Environment Variable Setup

This document explains the environment variable setup for the project across different environments: Development, Test, Integration, and Production. The project uses environment-specific variables to ensure proper configuration for each environment. The stable `NEXT_PUBLIC_` variables are used throughout the application code.

## Environment Variable Mapping

### Overview

Each environment has its own set of variables, which are mapped to stable variable names used in the application. This ensures consistent and reliable access to configuration values across different environments.

### Variable Mapping Grid

#### Development

| Environment-Specific Variable           | Stable Variable Name                   | Description                           | Method   |
|-----------------------------------------|----------------------------------------|---------------------------------------|----------|
| `DEV_API_BASE_URL`                      | `NEXT_PUBLIC_API_BASE_URL`             | API base URL for development          | DOTENV   |
| `DEV_CLOUDINARY_CLOUD_NAME`             | `NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME`    | Cloudinary cloud name for development | DOTENV   |
| `DEV_TangoTiempoBE_URL`                 | `NEXT_PUBLIC_TangoTiempoBE_URL`        | Backend URL for TangoTiempo (dev)     | DOTENV   |

#### Test

| Environment-Specific Variable           | Stable Variable Name                   | Description                           | Method   |
|-----------------------------------------|----------------------------------------|---------------------------------------|----------|
| `TEST_API_BASE_URL`                     | `NEXT_PUBLIC_API_BASE_URL`             | API base URL for testing              | SECRETS  |
| `TEST_CLOUDINARY_CLOUD_NAME`            | `NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME`    | Cloudinary cloud name for testing     | SECRETS  |
| `TEST_TangoTiempoBE_URL`                | `NEXT_PUBLIC_TangoTiempoBE_URL`        | Backend URL for TangoTiempo (test)    | SECRETS  |

#### Integration

| Environment-Specific Variable           | Stable Variable Name                   | Description                           | Method   |
|-----------------------------------------|----------------------------------------|---------------------------------------|----------|
| `INT_API_BASE_URL`                      | `NEXT_PUBLIC_API_BASE_URL`             | API base URL for integration          | SECRETS  |
| `INT_CLOUDINARY_CLOUD_NAME`             | `NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME`    | Cloudinary cloud name for integration | SECRETS  |
| `INT_TangoTiempoBE_URL`                 | `NEXT_PUBLIC_TangoTiempoBE_URL`        | Backend URL for TangoTiempo (int)     | SECRETS  |

#### Production

| Environment-Specific Variable           | Stable Variable Name                   | Description                           | Method   |
|-----------------------------------------|----------------------------------------|---------------------------------------|----------|
| `PROD_API_BASE_URL`                     | `NEXT_PUBLIC_API_BASE_URL`             | API base URL for production           | SECRETS  |
| `PROD_CLOUDINARY_CLOUD_NAME`            | `NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME`    | Cloudinary cloud name for production  | SECRETS  |
| `PROD_TangoTiempoBE_URL`                | `NEXT_PUBLIC_TangoTiempoBE_URL`        | Backend URL for TangoTiempo (prod)    | SECRETS  |

## How It Works

- **Development**: Environment variables are loaded from `.env` files using `DOTENV`.
- **Test, Integration, and Production**: Environment variables are securely managed thro

# Environment Variable Matrix

| **Category**   | **DEVELOPMENT**                                     |
|----------------|---------------------------------------------|
| **Database**   | Method: `DOTENV` <br> Variable: ` ` <br> Value: ` ` |
| **API**   | Method: `DOTENV` <br> Variable: `NEXT_PUBLIC_API_BASE_URL` <br> Value: ` ` |
| **FrontEnd**   | Method: `DOTENV` <br> Variable: ` ` <br> Value: `http://localhost:3000` |
| **BackEnd**    | Method: `DOTENV` <br> Variable: ` ` <br> Value: `http://localhost:3001 ` |
| **FireBase**   | Method: `DOTENV` <br> Variable: ` ` <br> Value: ` ` |
| **Cloudinary** | Method: `DOTENV` <br> Variable: ` ` <br> Value: ` ` |



| **Category**   | **TESTING**                                     |
|----------------|---------------------------------------------|
| **Database**   | Method: `DOTENV` <br> Variable: ` ` <br> Value: ` ` |
| **FrontEnd**   | Method: `DOTENV` <br> Variable: ` ` <br> Value: ` ` |
| **BackEnd**    | Method: `DOTENV` <br> Variable: ` ` <br> Value: ` ` |
| **FireBase**   | Method: `DOTENV` <br> Variable: ` ` <br> Value: ` ` |
| **Cloudinary** | Method: `DOTENV` <br> Variable: ` ` <br> Value: ` ` |



| **Category**   | **INTEGRATION**                                     |
|----------------|---------------------------------------------|
| **Database**   | Method: `DOTENV` <br> Variable: ` ` <br> Value: ` ` |
| **FrontEnd**   | Method: `DOTENV` <br> Variable: ` ` <br> Value: ` ` |
| **BackEnd**    | Method: `DOTENV` <br> Variable: ` ` <br> Value: ` ` |
| **FireBase**   | Method: `DOTENV` <br> Variable: ` ` <br> Value: ` ` |
| **Cloudinary** | Method: `DOTENV` <br> Variable: ` ` <br> Value: ` ` |



| **Category**   | **PRODUCTION**                                     |
|----------------|---------------------------------------------|
| **Database**   | Method: `SECRETS` <br> Variable: ` ` <br> Value: `N/A` |
| **FrontEnd**   | Method: `SECRETS` <br> Variable: ` ` <br> Value: `N/A` |
| **BackEnd**    | Method: `SECRETS` <br> Variable: ` ` <br> Value: `N/A` |
| **FireBase**   | Method: `SECRETS` <br> Variable: ` ` <br> Value: `N/A` |
| **Cloudinary** | Method: `SECRETS` <br> Variable: ` ` <br> Value: `N/A` |
