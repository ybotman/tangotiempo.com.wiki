# Environment Variable Setup

This document explains the environment variable setup for the project across different environments: Development, Test, Integration, and Production. The project uses environment-specific variables to ensure proper configuration for each environment. The stable `NEXT_PUBLIC_` variables are used throughout the application code.

## Environment Variable Mapping

### Overview

Each environment has its own set of variables, which are mapped to stable variable names used in the application. This ensures consistent and reliable access to configuration values across different environments.

### Variable Mapping Grid

#### Development

| Variable                               | Environment-Specific Variable           | Method   |
|----------------------------------------|-----------------------------------------|----------|
| `NEXT_PUBLIC_API_BASE_URL`             | `DEV_API_BASE_URL`                      | DOTENV   |
| `NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME`    | `DEV_CLOUDINARY_CLOUD_NAME`             | DOTENV   |
| `NEXT_PUBLIC_TangoTiempoBE_URL`        | `DEV_TangoTiempoBE_URL`                 | DOTENV   |

#### Test

| Variable                               | Environment-Specific Variable           | Method   |
|----------------------------------------|-----------------------------------------|----------|
| `NEXT_PUBLIC_API_BASE_URL`             | `TEST_API_BASE_URL`                     | YAML & SECRETS  |
| `NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME`    | `TEST_CLOUDINARY_CLOUD_NAME`            | YAML & SECRETS  |
| `NEXT_PUBLIC_TangoTiempoBE_URL`        | `TEST_TangoTiempoBE_URL`                | YAML & SECRETS  |

#### Integration

| Variable                               | Environment-Specific Variable           | Method   |
|----------------------------------------|-----------------------------------------|----------|
| `NEXT_PUBLIC_API_BASE_URL`             | `INTEGRATION_API_BASE_URL`              | YAML & SECRETS  |
| `NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME`    | `INTEGRATION_CLOUDINARY_CLOUD_NAME`     | YAML & SECRETS  |
| `NEXT_PUBLIC_TangoTiempoBE_URL`        | `INTEGRATION_TangoTiempoBE_URL`         | YAML & SECRETS  |

#### Production

| Variable                               | Environment-Specific Variable           | Method   |
|----------------------------------------|-----------------------------------------|----------|
| `NEXT_PUBLIC_API_BASE_URL`             | `PROD_API_BASE_URL`                     | YAML & SECRETS  |
| `NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME`    | `PROD_CLOUDINARY_CLOUD_NAME`            | YAML & SECRETS  |
| `NEXT_PUBLIC_TangoTiempoBE_URL`        | `PROD_TangoTiempoBE_URL`                | YAML & SECRETS  |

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
